[English](ARCHITECTURE.md) · [فارسی](fa/ARCHITECTURE.md) · [Back to README](../README.md)

# Chavosh — System Architecture Overview

> Sanitized high-level technical overview of the Chavosh B2B AI Shopping Assistant platform. Proprietary prompts, domain rules, and commercial internals are intentionally omitted.

---

## 1. Architectural Layers

Chavosh follows a strict layered architecture with clear boundaries between transport (`API`), orchestration (`Services`), core infrastructure (`Core`), and persistence (`Data`).

### Layer 1: Pure-ASGI API Gateway
Custom middlewares are implemented directly on the raw ASGI interface (`__call__(scope, receive, send)`) instead of Starlette's `BaseHTTPMiddleware`:

```text
Incoming HTTP/SSE Request
   │
   ▼
1. RequestIDMiddleware  ──► Validates or mints X-Request-ID; binds ContextVar for structured tracing
   │
   ▼
2. CORSMiddleware       ──► Strict origin reflection for storefront widget (allow_credentials=False)
   │
   ▼
3. Auth & License Guard ──► Enforces X-API-Key / Bearer JWT / X-Widget-Token + Redis Kill Switch + Quota
   │
   ▼
4. RateLimitMiddleware  ──► Atomic Redis INCR + EXPIRE NX keyed by tenant store_id (with Retry-After)
   │
   ▼
5. Thin FastAPI Router  ──► Delegates directly to protocol-agnostic Application Services
```

- **Deterministic Execution Order:** `RequestID` sits outermost so every response (including `401`/`403`/`429` gateway rejections) carries a traceable `X-Request-ID`. `CORS` sits outside `Auth` so browser clients can cleanly inspect auth errors.
- **Unified Error Contract:** All HTTP and middleware errors pass through a single builder returning a typed `APIError(code, message, detail, fields, request_id)` schema with zero internal stack-trace leakage.

### Layer 2: Application Services
| Service | Responsibility |
| --- | --- |
| `SearchService` | Protocol-agnostic orchestration (shared by JSON `POST /search` and live `SSE /search/stream`) |
| `QueryLogService` | Non-blocking telemetry via bounded `asyncio.Queue` so DB writes never add latency to search responses |
| `LicenseService` | Dual-layer (`PostgreSQL + Redis`) instant Kill Switch, subscription expiration, and monthly query quota |
| `WidgetTokenService` | Issues and verifies short-lived browser tokens with strict `Origin` validation and per-origin rate limiting |
| `DashboardAuthService` | B2B manager authentication (`scrypt` + `PyJWT` + anti-brute-force + Redis `jti` logout revocation) |
| `CatalogSyncService` | Atomic push-based sync of price and stock status across `PostgreSQL` and `Qdrant` payloads |
| `AnalyticsService` | Tenant-isolated KPIs, daily query trends, intent distribution, and paginated query logs |

### Layer 3: AI & Retrieval Core
- **LLM Orchestrator (`Extract-Only`):** Runs exact-match zero-token Fast-Path for greetings, checks session-aware versioned `Redis` extraction cache, invokes multi-provider structured extraction (`LiteLLM + Instructor`), and applies deterministic post-processing rules (currency normalization, canonical brand aliases, spec bounds, smart price ceilings).
- **Local Embedding Service:** Quantized multilingual **E5 (`ONNX INT8`)** executed on a dedicated worker pool with startup `warmup()` in FastAPI `lifespan` to avoid cold-start latency spikes.
- **Hybrid Retriever (`Qdrant`):** Combines dense semantic vectors and sparse lexical vectors using **Reciprocal Rank Fusion (RRF)**, metadata filtering, non-relaxable stock guards (`is_available=True`), and progressive `Smart Fallback` filter relaxation when zero items match.
- **Deterministic Selector & Comparator:** Selects at most 2 optimal products from retrieved candidates and generates grounded explanations and cross-platform comparison matrices (`0..100` normalized criteria scores) without invoking an LLM.

---

## 2. Request Flow (Search & Compare)

```mermaid
sequenceDiagram
    participant C as Client / Widget
    participant GW as Pure-ASGI Gateway
    participant SS as SearchService
    participant LLM as LLMOrchestrator
    participant QD as Qdrant Hybrid + ONNX
    participant PG as PostgreSQL
    participant QL as Async QueryLog Queue

    C->>GW: Query + Session ID
    GW->>GW: RequestID + Auth + Kill Switch + Quota + RateLimit
    GW->>SS: Authenticated Request (store_id, allowed_domains)
    SS->>SS: Load Per-Store Session Context (for Refine / Compare)
    SS->>LLM: extract(query, history, session_context)
    Note over LLM: Fast-Path (0 tokens) → Redis Cache → LiteLLM/Instructor → Deterministic Rules
    LLM-->>SS: Typed Intent + Validated Filters
    alt Search / Refine / Compare
        Note over SS,QD: Compare intent with 2 targets runs parallel asyncio.TaskGroup queries
        SS->>QD: Hybrid Search (Dense + Sparse + RRF) + Metadata Filters
        QD-->>SS: Ranked Available Candidates
        SS->>SS: Deterministic ProductSelector (≤2 items) + ComparisonBuilder
        SS->>PG: Fetch image_url & product_url for ≤2 selected items
        PG-->>SS: Display Metadata
    end
    SS--)QL: Enqueue QueryLogEntry (non-blocking)
    SS-->>C: Typed SearchResponse / SSE Stream
```

---

## 3. Data Separation Strategy

| Data Class | Fields | Storage & Update Path |
| --- | --- | --- |
| **Static / Semantic** | Product specs, normalized titles, qualitative enrichments, use-case tags | `Qdrant` Dense/Sparse Vectors + Payload (offline ingestion pipeline) |
| **Dynamic / Commercial** | Price, stock availability (`is_available`), price tier | `PostgreSQL` + `Qdrant Payload` via push-based `CatalogSyncService` (no re-embedding) |
| **Display-Only** | `image_url`, `product_url` | `PostgreSQL` fetched only for the final `≤2` recommended products |

---

## 4. Multi-Layer Security & Redis Isolation

Chavosh separates concerns across **6 dedicated Redis key namespaces** (`FLUSHDB` is strictly forbidden; all cleanup is pattern-scoped):

| Namespace Pattern | Purpose | Resilience Policy |
| --- | --- | --- |
| `*:extract:v{N}:{hash}` | Versioned, session-aware LLM extraction cache | Re-validated on read; auto-discarded if corrupted |
| `*:ratelimit:*` | Atomic fixed-window rate limits (API, widget token, login brute-force) | `Fail-Open` on transient Redis outage |
| `*:wtoken:*` | Short-lived storefront widget tokens (30-min TTL, origin-bound) | `Fail-Closed` (`503` if Redis unavailable) |
| `*:killswitch:*` | Instant store suspension flag (invalidates active widget & JWT sessions) | Checked prior to every authenticated request |
| `*:quota:{store}:{YYYY-MM}` | Monthly query quota counter (auto-rehydrated from DB via `SET NX`) | `Fail-Open` on transient Redis outage |
| `*:jwt_revoked:{jti}` | Revoked B2B dashboard JWT IDs stored until token expiration | `Fail-Closed` on logout & verification |
