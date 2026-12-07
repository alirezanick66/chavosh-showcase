[English](ENGINEERING_DECISIONS.md) · [فارسی](fa/ENGINEERING_DECISIONS.md) · [Back to README](../README.md)

# Key Engineering Decisions (Sanitized ADR Highlights)

This document summarizes six real architectural trade-offs documented in Chavosh's internal Architecture Decision Records (`ADR-001` through `ADR-006`).

---

## ADR-1: Deterministic Product Selection Over LLM Generation
- **Context:** In early benchmarks, running a second LLM call to write Persian product recommendations added **~2 seconds** to end-to-end latency, consumed **~2,100 tokens/request**, and introduced occasional hallucinations in numeric specs (RAM, battery, prices).
- **Decision:** Removed the `Generate` LLM call entirely and introduced a deterministic `ProductSelector` + `ComparisonBuilder` that selects up to 2 candidates from retrieved results and constructs grounded Persian explanations directly from verified product attributes.
- **Measured Impact:**
  - Saved **~2s latency** and **~2,100 tokens** per query.
  - Structurally eliminated out-of-catalog and fabricated spec hallucinations (`100%` product constraint compliance in evaluation).

---

## ADR-2: Pure-ASGI Middleware Stack Instead of `BaseHTTPMiddleware`
- **Context:** Starlette's `BaseHTTPMiddleware` introduces response buffering and subtle task-context isolation issues that conflict with `SSE` streaming and `ContextVar`-based request tracing.
- **Decision:** Implemented `RequestIDMiddleware`, `ApiKeyMiddleware`, and `RateLimitMiddleware` directly against the raw ASGI specification (`scope`, `receive`, `send`), with explicit `try/finally` `ContextVar` cleanup and zero-buffer header injection on `http.response.start`.
- **Measured Impact:** Full compatibility with live `SSE` streams under `20`-way concurrency (`0%` error rate) and end-to-end `X-Request-ID` correlation across logs and error payloads.

---

## ADR-3: Hybrid Search (Dense + Sparse + RRF) with Startup Model Warmup
- **Context:** Early retrieval tests showed that dense embeddings struggled with exact SKU codes and discrete numeric specs, whereas purely lexical sparse search struggled with colloquial/qualitative Persian queries. Additionally, lazy loading of the `ONNX` model caused a ~3-second cold-start `p95` spike.
- **Decision:** Standardized on `Qdrant` Hybrid Search (`Dense E5 ONNX INT8` + `Sparse` + `RRF`) combined with enriched `search_text` and mandatory model `warmup()` during FastAPI `lifespan` startup.
- **Measured Impact:** Qdrant hybrid retrieval `p50 = 30 ms` and `p95 = 169 ms` across the 52-scenario evaluation suite.

---

## ADR-4: Push-Based Atomic Catalog Sync Instead of Live Query-Time Fetching
- **Context:** Fetching live prices and stock availability from external merchant APIs on every shopper query would couple search latency and uptime to third-party storefronts and break `Qdrant` price filtering. Conversely, full vector re-indexing on every price change is unnecessarily expensive.
- **Decision:** Replaced query-time fetching with a batch push endpoint (`CatalogSyncService`) that atomically updates `PostgreSQL` and synchronizes only dynamic payload fields (`price`, `is_available`, `price_range`) in `Qdrant` via `SetPayloadOperation` — paired with a non-relaxable `is_available=True` filter guard.
- **Rejected Alternatives:** Query-time HTTP fetching (latency/reliability risk); full `ONNX` re-embedding on stock updates (unnecessary compute cost).

---

## ADR-5: Dual-Layer Instant Kill Switch & Resilient Quota Metering
- **Context:** Disabling a store in `PostgreSQL` alone would allow already-issued 30-minute widget tokens and active dashboard JWTs to continue operating until expiry.
- **Decision:**
  - Implemented a dual-layer Kill Switch (`PostgreSQL` + `Redis`) checked in the API gateway so store deactivation revokes API keys, widget tokens, and dashboard JWTs **within the same second**.
  - Implemented monthly query quotas via atomic Redis `INCR` with automatic DB rehydration (`SET ... NX`) after cache restarts, using a **`Fail-Open`** policy during transient Redis outages so a cache hiccup never takes paying storefronts offline.

---

## ADR-6: Zero-Dependency `scrypt` + `PyJWT` Dashboard Auth with `jti` Revocation
- **Context:** Exposing server-to-server `X-API-Key` credentials inside browser storage for the B2B analytics dashboard posed an unacceptable security risk and prevented multi-user management or real logouts.
- **Decision:**
  - Built dedicated B2B user authentication using Python 3.13's standard-library `hashlib.scrypt` (random 16-byte salt, constant-time `secrets.compare_digest`, executed off the event loop via `asyncio.to_thread`) with dummy hash verification for nonexistent emails to prevent timing-based user enumeration.
  - Enforced dual-key login rate limiting (`IP` and `(IP, email_hash)`), strict route scoping (JWT tokens are rejected on `/search` and `/catalog/sync`), and `Fail-Closed` Redis `jti` revocation upon logout.
