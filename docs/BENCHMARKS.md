[English](BENCHMARKS.md) · [فارسی](fa/BENCHMARKS.md) · [Back to README](../README.md)

# Verified Engineering Benchmarks & QA Report

All benchmarks below were executed against live local containers (`PostgreSQL 16`, `Redis 7`, `Qdrant Hybrid gRPC`, `ONNX INT8 CPU`) as part of Phase 4 verification.

---

## 1. Automated Test Suite & Static Quality Gates

Executed locally and continuously enforced via **GitHub Actions CI**:

| Check | Tool | Result |
| --- | --- | --- |
| Unit & Security Tests | `Pytest` + `pytest-asyncio` | **245 passing** |
| Live Integration Tests | `Pytest` (PG + Redis + Qdrant + ONNX) | **12 passing** |
| **Total Automated Suite** | **Pytest** | **257 passing · 85% coverage** |
| Linting & Security Static Analysis | `Ruff` (`E`, `F`, `UP`, `B`, `ASYNC`, `S`) | **0 issues** |
| Static Type Checking | `BasedPyright` (Python 3.13) | **0 errors** |
| Frontend JS Syntax Check | `node --check` (Widget, Demo, Dashboard) | **Passing** |

### Automated Security Test Coverage
- Rejection of forged `JWT` tokens including `alg: none` downgrade attempts
- Strict `Origin` allowlist enforcement against widget token spoofing
- Cross-tenant data isolation (`store_id` scoping across sessions, analytics, and logs)
- Header injection & XSS sanitization checks
- Login brute-force rate limiting (`IP` + `(IP, email_hash)`) and `Fail-Closed` admin authentication

---

## 2. Live Concurrency & Load Test Report

- **Infrastructure:** Live `PostgreSQL 16` + `Redis 7` + `Qdrant Hybrid (gRPC)` + `ONNX INT8 (CPU)`
- **LLM Mode:** Deterministic stub (isolates pure backend, gateway, vector retrieval, SSE, and DB capacity from external LLM free-tier rate limits)
- **Dropped Async Log Entries (`QueryLogService.dropped_count`):** `0`
- **Process Memory (`RSS`):** `900.7 MB` (post-ONNX load) → `912.2 MB` (post-load test) — **+11.6 MB delta**, zero leak indicators

| Scenario | Concurrency | Total Req | Success / Fail | Error Rate | `RPS` | `p50 (ms)` | `p95 (ms)` | `p99 (ms)` |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Fast-Path Greeting (`POST /search`) | 20 | 100 | 100 / 0 | **0.0%** | 49.0 | 267.7 | 861.2 | 893.9 |
| Hybrid Search (`POST /search`, ONNX+Qdrant+PG) | 10 | 60 | 60 / 0 | **0.0%** | 19.9 | 414.4 | 746.8 | 993.3 |
| Widget SSE Stream (`GET /search/stream`) | 20 | 60 | 60 / 0 | **0.0%** | 22.0 | 687.0 | 1621.6 | 1810.9 |
| B2B Dashboard Analytics (`GET /analytics/stats` + JWT) | 15 | 60 | 60 / 0 | **0.0%** | 38.2 | 335.0 | 523.9 | 639.2 |

### Infrastructure Bottleneck Discovered During Load Testing
Initial Windows load runs showed artificial `~2s` connection-pool latency (`p95 ~4.4s`) caused by `localhost` resolving IPv6 `::1` before Docker's IPv4 `127.0.0.1` binding. Binding explicitly to `127.0.0.1` eliminated the penalty and cut `p95` by over `80%`.

---

## 3. Golden Dataset Evaluation (`52` Real-World Persian Scenarios)

Evaluated end-to-end against live LLM providers (`Gemini` primary + `Groq` fallback), `ONNX INT8`, `Qdrant`, and `PostgreSQL`:

### Summary KPIs
| KPI | Score |
| --- | :---: |
| **Overall Pass Rate** (Intent + Filters + Product Compliance) | **50/52 (96.2%)** |
| **Intent Routing Accuracy** | **50/52 (96.2%)** |
| **Filter & Flag Extraction Accuracy** | **51/52 (98.1%)** |
| **Product Constraint Compliance** (`is_available=True` + hard filters) | **52/52 (100.0%)** |
| **Qdrant Hybrid Retrieval Latency (`p50` / `p95`)** | **30 ms / 169 ms** |
| **End-to-End Latency incl. Live LLM (`p50` / `p95`)** | **1,295 ms / 3,395 ms** |

### Category Breakdown
| Category | Scenarios | Pass Rate | Intent | Filters | Product Compliance | `p50` Total (ms) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `basic_search` | 10 | **100%** | 10/10 | 10/10 | 10/10 | 1,124 |
| `use_case` | 8 | **100%** | 8/8 | 8/8 | 8/8 | 1,569 |
| `edge_cases` | 6 | **100%** | 6/6 | 6/6 | 6/6 | 1,839 |
| `sorting` | 4 | **100%** | 4/4 | 4/4 | 4/4 | 931 |
| `refine` (multi-turn context) | 6 | **100%** | 6/6 | 6/6 | 6/6 | 1,123 |
| `clarification_and_conflict` | 6 | **100%** | 6/6 | 6/6 | 6/6 | 1,134 |
| `compare` (parallel `TaskGroup`) | 6 | **83%** | 5/6 | 6/6 | 6/6 | 1,260 |
| `greeting_and_chat` | 6 | **83%** | 5/6 | 6/6 | 6/6 | 1,294 |
