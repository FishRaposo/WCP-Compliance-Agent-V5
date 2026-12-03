# WCP Compliance Agent V5

**WH-347 payroll compliance where deterministic checks decide and the model only explains.**

Certified payroll is a legal filing with a weekly deadline, and an LLM that "looks right" is not a defence. Five services extract the payroll, run deterministic rule checks, synthesise a verdict, score trust and persist an audited record — with wage coverage no check can verify routed to a human instead of an approval.

[**Live demo**](https://fishraposo.github.io/wcp-demo/)

## What you get

- Deterministic rule checks decide; the LLM explains the audit record
- Five services with request and trace IDs carried across boundaries
- Trust scoring and human review for what the checks cannot verify
- Audited persistence of every verdict
- Static demo build runs with no backend, no keys and no network

---
**Five-service WH-347 payroll compliance platform: deterministic validation decides, the LLM explains.**

**At a glance.** Payroll data moves through extraction, deterministic rule checks, verdict synthesis, trust scoring and audited persistence, with request and trace IDs carried across service boundaries. The model never writes the decision: wage coverage no check can verify goes to a human review instead of an approval. Open it in a browser: **[fishraposo.github.io/wcp-demo](https://fishraposo.github.io/wcp-demo/)** — the mock layer is in-process, so the whole dashboard ships as static files. No backend, no keys, no network. To run it locally: `pnpm install --frozen-lockfile && pnpm demo:ui`. Evidence and limits: [portfolio-verification.md](docs/portfolio-verification.md). Open-source build: the demo runs entirely in the browser, no backend or keys.

The offline portfolio path runs without credentials, Docker, Redis, PostgreSQL or network access; the Python 3.12/Poetry and optional-infrastructure gates run in CI. Dated suite, eval and verification records live beside the evidence links above; the table below is the current verification state.

## Portfolio demo

**Thesis:** deterministic compliance checks decide the verdict; the LLM only explains the audit record.

**Hosted, no backend:** <https://fishraposo.github.io/wcp-demo/> — static build of this app in mock mode.
Review queue, audit drawer and the five-step pipeline all run in the page.

```bash
pnpm install --frozen-lockfile
pnpm demo:ui
```

Open [http://localhost:5173](http://localhost:5173) — mock mode auto-authenticates and loads sample data with a quiet **Sample data** badge in the sidebar.

Three captures from that run, without installing anything: [dashboard](docs/images/portfolio/wcp-01-cover.png) · [a rejected payroll with its citations](docs/images/portfolio/wcp-02-verdict.png) · [the review drawer](docs/images/portfolio/wcp-03-review.png). How they were shot: [docs/images/portfolio](docs/images/portfolio/README.md).

**Click path:**

1. **Review Queue** — one pending case for `job-wh347-demo-2026` (42% trust, rejected).
2. **Inspect Audit** — three deterministic violations, regulatory citations, and the LLM explanation paragraph; compliance checks decided the verdict.
3. **Analyze Payroll** (optional) — paste any WH-347 text and run the five-step pipeline (Extract → Validate → Explain → Trust → Persist) to the same rejected outcome.
4. **Contracts**, **Payrolls**, **Ingestion**, or **Analytics** — the same demo IDs appear across routes.

---

## Architecture

```text
Web (React 19) -> Gateway (Hono) -> Agent (Mastra)
                      |                |
                      |                -> Compliance Core (FastAPI) for extraction/validation
                      |
                      -> Data Platform (FastAPI + SQLAlchemy) for persistence/querying
```

| Service | Language | Port | Responsibility | Why It Exists |
|---|---|---:|---|---|
| **Web** | TypeScript/React 19 | 5173 | Upload flow, decision display, analytics, review queue | UI state management |
| **Gateway** | TypeScript/Hono | 3000 | Auth, CORS, rate limiting, routing, SSE streaming | Single entry point, security boundary |
| **Agent** | TypeScript/Mastra | 3001 | LLM orchestration, verdict synthesis, trust scoring, persistence handoff | LLM integration isolated from database writes |
| **Compliance Core** | Python/FastAPI | 8000 | Deterministic extraction, wage validation, DBWD lookup | Source of compliance truth |
| **Data Platform** | Python/FastAPI + SQLAlchemy | 8001 | Decision persistence, audit events, contracts, payrolls, analytics | Single source of truth for stored data |

**Critical boundary rule:** The Agent never writes to the database directly. Its Mastra workflow submits `TrustScoredDecision` objects to the Data Platform via `/internal/decisions`, and the Data Platform is the only service that persists official decision records and audit events. Compliance Core never persists; it returns structured extraction and validation results.

## Quick Start

### Prerequisites and install

- Node.js 24.15+ and pnpm 9.15.0 (the exact pnpm version is declared in `package.json`).
  Install via `npm i -g pnpm@9.15.0` — do not rely on the corepack shim.
- Python 3.12 and Poetry 2.5+ for the two Python services.
- Nothing else: no Docker, database, Redis, LLM key, or `make` for the
  credential-free paths below. Docker/PostgreSQL/Redis/provider keys are
  optional expansions for the full-workflow and real modes at the bottom.

```bash
pnpm install --frozen-lockfile

cd apps/compliance-core
poetry config virtualenvs.in-project true
poetry install --no-interaction

cd ../data-platform
poetry config virtualenvs.in-project true
poetry install --no-interaction
```

Poetry’s default cache-based virtualenv does not create `apps/*/.venv`, which the
credential-free evidence script uses to invoke Compliance Core and Data Platform.
The in-project setting matches the CI TypeScript/evidence job.

### Credential-free portfolio proof

```bash
pnpm evidence
pnpm test:e2e
```

`pnpm evidence` executes the fixed five-service scenario through local adapters,
writes a normalized bundle under `artifacts/portfolio/`, verifies its checksums, and
compares it with the tracked golden fixture. `pnpm test:e2e` runs desktop and mobile
browser smoke tests with `VITE_MOCK_API=true`. See
[Portfolio Evidence](docs/portfolio-evidence.md) for the bundle and replay contract.

### UI Mock Mode

```bash
git clone <repo-url> && cd wcp-compliance-agent-v5
pnpm install --frozen-lockfile

VITE_MOCK_API=true WCP_MOCK_AUTH=true pnpm dev
```

Open `http://localhost:5173`.

### Full Local Workflow Mock Mode

*Optional expansion — needs Docker.* `LLM_MODE=mock` avoids LLM API keys, but the Agent workflow still calls Compliance Core and Data Platform.

```bash
cd infra
docker compose up -d postgres redis

cd ../apps/compliance-core
poetry install --no-interaction
poetry run uvicorn wcp_compliance.main:app --port 8000

cd ../data-platform
poetry install --no-interaction
poetry run alembic upgrade head
poetry run uvicorn wcp_data.main:app --port 8001

cd ../..
LLM_MODE=mock WCP_MOCK_AUTH=true pnpm dev
```

### Real Mode

*Optional expansion — needs Docker and a provider API key.*

```bash
cd infra
docker compose up -d postgres redis

cd ../apps/data-platform
poetry run alembic upgrade head

cd ../..
LLM_MODE=real OPENAI_API_KEY=sk-... pnpm dev
```

## Pipeline

```text
Upload WH-347 (PDF or text)
  |
  |- 1. EXTRACT  Compliance Core parses into ExtractedWCP
  |- 2. VALIDATE Rule engine checks wages, overtime, fringe, signature, totals, classification
  |- 3. VERDICT  Mastra Agent synthesizes verdict with RAG context and citations
  |- 4. TRUST    Four-component weighted score (35/25/20/20)
  `- 5. PERSIST  Data Platform creates DecisionRecord + AuditEvent atomically
```

## Current Verification State

| Layer | Current count | Runner | Status |
|---|---:|---|---|
| Compliance Core unit tests | 93 | pytest | Passed locally in the project virtual environment |
| Compliance Core eval tests | 101 | pytest | 100 examples plus one baseline regression passed |
| Data Platform unit/integration | 103 (+5 skipped) | pytest | Python 3.12/Poetry CI job; PostgreSQL and Redis are service fixtures for integration |
| Agent tests | 71 | vitest | Passed in the finalization gate |
| Gateway tests | 50 | vitest | Passed in the finalization gate |
| Web tests | 33 | vitest | Passed in the finalization gate |
| Contracts tests | 42 | vitest | Passed in the finalization gate |
| Tooling contract tests | 4 | node:test | Passed in the finalization gate |
| Browser smoke | 2 | Playwright | Desktop Chromium-compatible Chrome and 390x844 mobile passed |
| Portfolio evidence | 1 bundle | SHA-256 verifier | Passed with reproducibility hash pinned in the fixture |

```bash
pnpm test                               # TypeScript and tooling tests via Turborepo
pnpm test:golden                        # Compliance Core golden-set regression gate
pnpm evidence                           # Generate and verify the offline evidence bundle
pnpm test:e2e                           # Desktop and mobile browser smoke tests in UI mock mode
cd apps/compliance-core && poetry run pytest tests/unit tests/eval -v
cd apps/data-platform && poetry run pytest tests/unit tests/integration -v
```

## Key Design Decisions

- **Deterministic validation is the source of compliance truth**: the LLM adds explanation and citations, not correctness.
- **Agent never writes to the database directly**: its Mastra workflow submits `TrustScoredDecision`; Data Platform creates official records.
- **Every decision is traceable**: `x-request-id` and `x-trace-id` propagate through the pipeline and persistence layer.
- **Mock modes are scoped**: `VITE_MOCK_API=true` runs the UI without backend services; `LLM_MODE=mock` runs Agent workflows without LLM API keys.
- **Offline composition is a proof adapter, not a new source of truth**: it invokes
  the canonical Compliance Core engine, then exercises Agent, Data Platform, cache,
  SSE, audit, and UI-fixture contracts in one deterministic scenario.
- **Safe verdict override**: LLM approval is overridden to `rejected` when deterministic violations exist.

## Project Structure

```text
apps/
  web/              React 19 + Vite + Shadcn/ui
  gateway/          Hono + Zod + jose
  agent/            Mastra + AI SDK v6 + Langfuse
  compliance-core/  FastAPI + Pydantic v2 + pdfplumber
  data-platform/    FastAPI + SQLAlchemy + Alembic
packages/
  contracts/        JSON schemas -> codegen (TS + Python)
  observability/    Trace context types
  typescript-client/ ServiceClient with GET/POST/DELETE + timeout
  test-fixtures/    Sample WH-347 files
docs/
  architecture/     Request flow, data ownership, data model, evolution, case study
  adrs/             Architecture decision records
  planning/         Plans, porting audit, known gaps
  operations/       Deployment guide
```

## Documentation

- [Request Flow](docs/architecture/v5-request-flow.md)
- [Service Boundaries](docs/architecture/v5-service-boundaries.md)
- [Data Ownership](docs/architecture/v5-data-ownership.md)
- [Data Model](docs/architecture/v5-data-model.md)
- [V2 to V5 Evolution](docs/architecture/v2-to-v5-evolution.md)
- [Case Study](docs/architecture/case-study.md)
- [ADR Index](docs/adrs/README.md)
- [Setup and Entry Points](docs/operations/setup-and-entrypoints.md)
- [Security](docs/operations/security.md)
- [Failure Modes](docs/operations/failure-modes.md)
- [Testing](docs/testing.md)
- [Portfolio Evidence](docs/portfolio-evidence.md)
- [Known Gaps](docs/planning/v5-known-gaps.md)
- [Deployment Guide](docs/operations/deployment.md)

The documents under `docs/planning/` that describe the V3/V4 port are historical
execution records. Current capability and deferred-boundary claims live in this
README, `docs/planning/v5-known-gaps.md`, and the operational documents above.

## Part of the stack

[evalforge](https://github.com/FishRaposo/evalforge) · [llm-gateway](https://github.com/FishRaposo/llm-gateway) · [aria-agent](https://github.com/FishRaposo/aria-agent) · [agenttrace](https://github.com/FishRaposo/agenttrace)

## License

MIT
---

Built by [Vinícius Raposo](https://fishraposo.github.io) — more work, and contact for fixed-price engagements.
