<div align="center">

# Chavosh — B2B AI Shopping Assistant Platform

**Architecture & Engineering Showcase (Private Commercial Product)**

[English](README.md) · [فارسی](README.fa.md)

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-0f766e?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Pure%20ASGI-0f766e?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Hybrid%20Search%20%2B%20RRF-115e59?style=flat-square)](https://qdrant.tech/)
[![Tests](https://img.shields.io/badge/Tests-257%20Passing-059669?style=flat-square)](#verified-engineering-benchmarks)
[![Coverage](https://img.shields.io/badge/Coverage-85%25-059669?style=flat-square)](#verified-engineering-benchmarks)
[![Load Test](https://img.shields.io/badge/Load%20Test-280%20Req%20%7C%200%25%20Errors-0284c7?style=flat-square)](#verified-engineering-benchmarks)
[![Evaluation](https://img.shields.io/badge/Eval%20Accuracy-96.2%25-7c3aed?style=flat-square)](#verified-engineering-benchmarks)

### [▶ Watch Product Video Demo](https://drive.google.com/file/d/1APuAmQokNREq_II0zU1Azf5mV0I0N0Vb/view?usp=drivesdk)

</div>

---

> **Note on Source Availability:** Chavosh is an active proprietary B2B SaaS product; its source code and domain prompts are maintained in a private repository. This showcase documents the **system architecture**, **key engineering decisions (ADRs)**, **security design**, and **verified performance/evaluation benchmarks**.  
> For a public codebase sample demonstrating the earlier open-source research prototype, see [**Nira**](https://github.com/alirezanick66/Nira).

---

## Overview

**Chavosh** is a multi-tenant **B2B AI Shopping Assistant** focused on **Pre-Search Decision Making** for e-commerce storefronts. Instead of forcing shoppers through rigid catalog filters — or exposing stores to slow, hallucination-prone generic chatbots — Chavosh turns natural conversational Persian queries into strict structured filters, runs hybrid vector search, and returns up to **2 targeted product recommendations** with transparent, grounded explanations.

### Core Capabilities
- **Conversational Intent & Filter Extraction:** Natural Persian query understanding with strict `Pydantic` validation, deterministic post-processing rules, and session-aware `refine` / `compare` flows.
- **Hybrid Search + Local Embeddings:** `Qdrant` Dense + Sparse (`RRF`) retrieval powered by quantized local **E5 ONNX (INT8)** embeddings with non-relaxable stock availability guards (`is_available=True`).
- **Deterministic Product Selection (Zero Hallucination):** Eliminated the second LLM generation stage in favor of deterministic selection and grounded explanations — cutting latency by **~2 seconds** and saving **~2,100 tokens/request**.
- **Embeddable No-Code Widget + Live SSE Streaming:** Isolated `Shadow DOM` storefront widget with real-time stage streaming (`SSE`) and origin-validated short-lived tokens.
- **Commercial Multi-Tenant SaaS Controls:** Multi-layer authentication (`API Key`, `JWT + Redis Revocation`, `Widget Token`), instant Redis-backed store Kill Switch, monthly query quotas, B2B Analytics Dashboard, and atomic push-based price/inventory sync without vector re-indexing.

---

## High-Level Architecture

```mermaid
flowchart TD
    U["Shopper / Storefront"] -->|"Query / SSE Stream"| GW

    subgraph GW ["API Gateway — Pure-ASGI Middleware Stack"]
        MW["RequestID → CORS → Multi-Layer Auth & License → Atomic Rate Limiter"]
    end

    GW --> SE

    subgraph SVC ["Application Services"]
        SE["SearchService — Protocol-Agnostic Pipeline"]
        CS["CatalogSyncService — Atomic Price/Stock Push"]
        AN["AnalyticsService & B2B Dashboard Auth"]
        QL["QueryLogService — Bounded Async Queue"]
    end

    SE --> OR["LLMOrchestrator — Extract Only + Fast-Path + Cache"]
    SE --> QR["QdrantHybridRetriever — Dense + Sparse + RRF + Smart Fallback"]
    SE --> SL["ProductSelector & ComparisonBuilder — Deterministic"]
    SE -.->|"Non-blocking"| QL

    OR --> LT["LiteLLM + Instructor — Multi-Provider Fallback"]
    OR --> RD[("Redis — 6 Isolated Namespaces")]
    QR --> E5["Local E5 Embedding — ONNX INT8"]
    QR --> QD[("Qdrant Vector DB")]
    SE -->|"Media/Links ≤2 rows"| PG[("PostgreSQL + Async SQLAlchemy")]
    QL --> PG
    CS --> PG
    CS -->|"Payload-only batch update"| QD
```

> Full layered breakdown, request lifecycle, and security model: [**`docs/ARCHITECTURE.md`**](docs/ARCHITECTURE.md)

---

## Verified Engineering Benchmarks

All numbers below come directly from automated test runs against live local infrastructure (`PostgreSQL 16`, `Redis 7`, `Qdrant gRPC`, `ONNX INT8 CPU`).

### 1. Test Coverage, Security & CI Quality
| Dimension | Result | Details |
| --- | --- | --- |
| **Automated Test Suite** | **257 Passing** | 245 unit & security tests + 12 live integration tests (PostgreSQL, Redis, Qdrant, ONNX) |
| **Code Coverage** | **85%** | Enforced across API gateway, auth, services, retrieval, and LLM orchestration |
| **Security Test Suite** | **Automated** | `JWT alg:none` rejection, `Origin` spoofing, XSS/header injection, cross-tenant isolation, anti-brute-force |
| **CI Pipeline** | **GitHub Actions** | `Ruff` (lint + security rules), `BasedPyright` (static type checking), `Pytest`, JS syntax validation |

### 2. Live Concurrency & Load Test (`280` Concurrent Requests)
| Scenario | Concurrency | Requests | Error Rate | Throughput (`RPS`) | `p50` | `p95` |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Fast-Path Greeting (`POST /search`) | 20 | 100 | **0.0%** | 49.0 | 268 ms | 861 ms |
| Full Hybrid Search (ONNX + Qdrant + PG) | 10 | 60 | **0.0%** | 19.9 | 414 ms | 747 ms |
| Widget SSE Stream (`GET /search/stream`) | 20 | 60 | **0.0%** | 22.0 | 687 ms | 1,622 ms |
| B2B Dashboard Analytics (`JWT`) | 15 | 60 | **0.0%** | 38.2 | 335 ms | 524 ms |

- **Dropped Async Log Records (`QueryLogService`):** `0`
- **Memory Stability (`RSS` delta across 280 requests):** `+11.6 MB` (no memory leak observed)

### 3. Golden Dataset Evaluation (`52` Real-World Persian Scenarios)
| Metric | Score | Scope |
| --- | :---: | --- |
| **Overall End-to-End Pass Rate** | **96.2% (50/52)** | Simultaneous intent, filter, and product match |
| **Filter & Constraint Extraction Accuracy** | **98.1% (51/52)** | Brand, price, specs, sorting, ambiguity & conflict flags |
| **Recommended Product Compliance** | **100.0% (52/52)** | `is_available=True` + non-relaxed hard constraints |
| **Qdrant Hybrid Retrieval Latency (`p50` / `p95`)** | **30 ms / 169 ms** | Vector + Sparse + RRF + Metadata Filtering |

> Detailed test methodology and findings: [**`docs/BENCHMARKS.md`**](docs/BENCHMARKS.md)

---

## Key Engineering Decisions (ADR Highlights)

1. **Deterministic Selection Over LLM Generation:** Replaced the LLM response-generation step with a deterministic `ProductSelector` + `ComparisonBuilder`, eliminating hallucinated product specs while saving **~2s latency** and **~2,100 tokens/request**.
2. **Pure-ASGI Middleware Stack:** Built `RequestID`, `Auth/License`, and `RateLimit` middlewares directly on raw ASGI rather than Starlette's `BaseHTTPMiddleware` to guarantee zero-buffer `SSE` streaming and reliable `ContextVar` trace propagation.
3. **Dual-Layer Instant Kill Switch & Quota Resilience:** Store deactivation writes to both `PostgreSQL` and `Redis`, revoking active short-lived widget tokens and dashboard JWTs immediately — while monthly quota enforcement gracefully degrades (`Fail-Open`) on transient Redis outages.
4. **Push-Based Atomic Catalog Sync (No Re-Embedding):** Price and stock changes update `PostgreSQL` and `Qdrant` payloads via `SetPayloadOperation` in milliseconds without invoking the `ONNX` encoder.
5. **Timing-Safe B2B Dashboard Auth (`scrypt` + `PyJWT` + Redis `jti` Revocation):** Zero-dependency `hashlib.scrypt` password hashing offloaded via `asyncio.to_thread`, constant-time dummy verification against user enumeration, IP+email brute-force limiting, and strict `Fail-Closed` logout revocation.

> Deep-dive trade-offs and rejected alternatives: [**`docs/ENGINEERING_DECISIONS.md`**](docs/ENGINEERING_DECISIONS.md)

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend & Streaming** | Python 3.13, FastAPI, Uvicorn, Pure-ASGI, SSE, AsyncIO |
| **AI & Search** | Qdrant (Hybrid Dense + Sparse + RRF), ONNX Runtime (INT8 E5), LiteLLM, Instructor, Pydantic |
| **Data & Caching** | PostgreSQL 16, SQLAlchemy (Async), AsyncPG, Alembic, Redis 7 |
| **Widget & Frontend** | Vanilla JS (`Shadow DOM` + `ReadableStream SSE`), HTML5/CSS3 |
| **Quality, Security & Infra** | Pytest, Ruff, BasedPyright, PyJWT, Docker & Docker Compose, GitHub Actions, uv, Loguru |

---

## Documentation Index

| Document | Contents |
| --- | --- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Layered architecture, request/data pipelines, Redis namespaces & multi-layer auth model |
| [`docs/ENGINEERING_DECISIONS.md`](docs/ENGINEERING_DECISIONS.md) | Sanitized Architecture Decision Records (ADRs), trade-offs & rejected options |
| [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) | Load testing, Golden Evaluation KPIs, latency breakdown & security verification |
| [`README.fa.md`](README.fa.md) | نسخه کامل فارسی مستندات ویترین چاوش |

---

## Contact

Built by **Ali Nick** — Python Backend Developer & AI Engineer  
- Email: `alirezanick66@gmail.com`  
- GitHub: [@alirezanick66](https://github.com/alirezanick66)
