<p align="center"><img src="docs/readme/banner.svg" alt="Sentinel" width="100%"></p>

[![CI](https://github.com/div0rce/sentinel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/div0rce/sentinel/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Document question answering and structured extraction that cites its sources or refuses, routes uncertain results to a human reviewer, and records every decision in an append-only audit log.

**The hard problem:** getting an LLM to answer from documents or fill a JSON schema is easy. Knowing which outputs are grounded, sending the doubtful ones to a person, and proving afterward who decided what is the hard part. Sentinel puts those rules in deterministic code around the model and tests them.

## How it works

<p align="center"><img src="docs/readme/how-it-works.svg" alt="Animated diagram, step by step: 1. A question comes in. Personal data is redacted. 2. Retrieval looks for passages that support it. 3. Nothing supports it? Refuse before calling the model. 4. Supported: the model answers and must cite. 5. A citation that wasn&#x27;t retrieved gets rejected. 6. Every step is a row in an append-only audit log." width="720"></p>

## Highlights

- **Citation-or-refuse.** If retrieval finds no support, the service refuses before calling the LLM. Answers that cite a chunk id outside the retrieved set are rejected. The same rule applies per field in extraction.
- **Append-only audit with replay.** Each model suggestion and human decision writes one `audit_events` row. The repository layer has no update or delete path, and rebuilding an item's state by replaying its events is a tested property.
- **PII redacted before storage and before the LLM.** 5 regex kinds (email, SSN, credit card, phone, IPv4) are replaced at ingest and in prompts.
- **CI on every PR.** ruff, strict mypy, and pytest against a Postgres 16 + pgvector container (217 backend test functions), 7 frontend Vitest tests, and `terraform validate` for an AWS ECS Fargate + RDS stack. Tests use fake LLM and embedding providers, so CI needs no API keys.

```mermaid
flowchart LR
    ui["React SPA<br/>Query, Review, Dashboard"] --> api["FastAPI backend"]
    api --> retr["Retrieval<br/>pgvector cosine top-k"]
    api --> rag["RAG<br/>citation-or-refuse"]
    api --> ext["Extraction<br/>schema-constrained"]
    rag --> guard["Guardrails<br/>PII redaction, confidence gate"]
    ext --> guard
    ext --> wf["Workflow FSM<br/>auto_approved, needs_review, rejected"]
    wf --> audit["Audit<br/>append-only events"]
    retr --> db[("Postgres 16 + pgvector")]
    wf --> db
    audit --> db
    rag --> llm["LLM and embedding providers<br/>Anthropic, OpenAI, Gemini, or fakes"]
    ext --> llm
```

## Quick start

Needs Docker, `uv`, and Node 20. `/query` and `/extract` need a real provider key (Anthropic + OpenAI, or one Google AI Studio key). The test suite needs none.

```bash
git clone https://github.com/div0rce/sentinel.git && cd sentinel
cp .env.example .env    # add API keys, see "Quickstart" below
make dev                # starts Postgres + pgvector, then uvicorn on :8000
make migrate && make seed   # second terminal: schema + synthetic corpus
make check              # ruff, mypy, pytest, frontend lint/test/build
```

## Status

Feature-complete portfolio project (milestones M0 to M11). All data is synthetic. **No accuracy numbers exist yet:** the eval harness is built, but [`eval/RESULTS.md`](eval/RESULTS.md) is pending a run against a real provider. The Terraform is validated in CI only: no apply is recorded and the CD workflow has never run, so there is no hosted deployment. Not intended for production use as-is. See [Limitations](#limitations--synthetic-data-disclaimer).

---

## Table of contents

- [Design invariants](#design-invariants)
- [Architecture](#architecture)
- [Features](#features)
- [Quickstart](#quickstart)
- [Evaluation](#evaluation)
- [Governance & guardrails](#governance--guardrails)
- [Infrastructure](#infrastructure)
- [Limitations & synthetic-data disclaimer](#limitations--synthetic-data-disclaimer)
- [Roadmap](#roadmap)
- [Project map](#project-map)
- [License](#license)

---

## Design invariants

Sentinel turns a document corpus into two outputs: source-cited answers, and
schema-structured records with per-field confidence and provenance. Both run
through a human-in-the-loop workflow. The architecture is built around a small
set of deterministic invariants that are tested in code:

- **Citation-or-refuse.** Every answer is supported by a retrieved chunk; if
  not, the system refuses *before* calling the LLM. The same rule applies
  field-by-field to extraction.
- **Append-only audit.** Every model suggestion and every human decision
  writes one row to `audit_events`. The repository layer has no update or
  delete path. Reconstructing any workflow item's state by replay is a
  tested property.
- **Idempotent, deterministic workflow.** Routing or re-routing the same
  extraction never creates a second `workflow_items` row. Same input, same
  state.
- **PII redaction is pre-LLM and pre-storage.** Text matching the email,
  phone, SSN, credit card, and IPv4 patterns is redacted before it reaches the
  LLM prompt or the stored chunk text. Detection is regex-based, so it only
  catches what those patterns match.
- **No fabricated metrics.** The eval harness emits `n/a (...)` instead of a
  number when a fake provider is in use. `eval/RESULTS.md` stays in a
  methodology-only state until a real-provider run produces real numbers.

## Architecture

**Frontend (Vite + React + TypeScript)** behind nginx, **backend (FastAPI on
Python 3.12)** with a small set of pipeline modules (`retrieval`, `rag`,
`extract`, `workflow`) and cross-cutting governance (`guardrails`, `audit`),
**Postgres 16 + pgvector**, and **external LLM and embedding providers**
(Anthropic Claude, OpenAI embeddings, or Gemini for both, all behind narrow
interfaces and replaced by fakes in tests).

The full architectural cross-reference, including end-to-end sequence
diagrams for `/query`, `/extract`, and human review, an ER diagram, and the
M10 infrastructure topology, is in [`docs/architecture.md`](docs/architecture.md).
The detailed diagram source is [`docs/architecture.mmd`](docs/architecture.mmd).

## Features

| Capability | Where it lives | Tested by |
| --- | --- | --- |
| Idempotent ingestion + chunking + embedding | `backend/app/ingest.py`, `backend/app/embeddings/` | `test_ingest.py`, `test_chunking.py` |
| pgvector cosine top-k retrieval | `backend/app/retrieval.py` | `test_retrieval.py` |
| Citation-grounded RAG (`POST /query`) | `backend/app/rag.py`, `backend/app/routers/query.py` | `test_rag.py`, `test_query_router.py` |
| Schema-constrained structured extraction (`POST /extract`) | `backend/app/extract.py`, `backend/app/extraction_schemas/` | `test_extract.py`, `test_extract_router.py` |
| PII redaction + confidence gating | `backend/app/guardrails.py` | `test_guardrails.py` |
| Deterministic, idempotent workflow FSM | `backend/app/workflow.py` | `test_workflow.py` |
| Append-only audit log + replay | `backend/app/audit.py` | `test_audit_events_append_only.py` |
| Human-in-the-loop review API + UI | `backend/app/routers/review.py`, `frontend/src/views/Review.tsx` | `test_audit_and_review.py`, `Review.test.tsx` |
| KPI dashboard (volume, categories, confidence, SLA) | `backend/app/routers/dashboard.py`, `frontend/src/views/Dashboard.tsx` | `test_dashboard.py` |
| Structured logging + request-id correlation | `backend/app/observability.py` | `test_request_id.py` |
| Eval harness (extraction / retrieval / RAG) | `eval/` | `test_eval_harness.py` |
| Dockerfiles + Terraform for AWS ECS Fargate + RDS (validated in CI, not deployed) | `backend/Dockerfile`, `frontend/Dockerfile`, `infra/` | `terraform fmt` + `validate` in CI |
| Manual-dispatch CD workflow via GitHub OIDC | `.github/workflows/cd.yml`, `infra/modules/ci_oidc/` | reviewed, not exercised |


## Quickstart

The full step-by-step is in [`docs/demo.md`](docs/demo.md). Short version
(developer laptop, ~15 minutes):

```bash
# 1. clone
git clone https://github.com/div0rce/sentinel.git
cd sentinel
cp .env.example .env   # set ANTHROPIC_API_KEY + OPENAI_API_KEY (or use the Google-only path below)

# 2. start Postgres + the API
docker compose up -d db
make dev                       # uvicorn on :8000

# 3. start the frontend (second terminal)
cd frontend && npm ci && npm run dev   # Vite on :5173

# 4. migrate + seed the synthetic corpus
make migrate
make seed

# 5. ask a question against the synthetic corpus
curl -s http://localhost:8000/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"What is the total amount due on the Initech Components invoice issued on 2026-01-22?"}' | jq
```

Open <http://localhost:5173> for the SPA: **Query**, **Review**, and
**Dashboard** views.

### Google-only quickstart (one free Google AI Studio key)

Sentinel speaks Gemini for both the LLM and embeddings, so you can run the whole
stack on a single free [Google AI Studio](https://aistudio.google.com/apikey) key
with no Anthropic or OpenAI key required. After `cp .env.example .env`, set:

```bash
GEMINI_API_KEY=...                  # GOOGLE_API_KEY also works
LLM_PROVIDER=gemini
GEMINI_MODEL=gemini-3.5-flash       # fallback: gemini-2.5-flash if 3.5 isn't available to your account
EMBEDDINGS_PROVIDER=gemini
GEMINI_EMBEDDING_MODEL=gemini-embedding-2
EMBEDDING_DIM=1536
```

Then continue with `docker compose up -d db && make dev && make migrate && make seed`.

> **Switching embedding providers?** Embeddings from different providers/models are
> **not comparable**. Never mix them in one seeded DB. After changing
> `EMBEDDINGS_PROVIDER`/`GEMINI_EMBEDDING_MODEL`/`EMBEDDING_DIM`, reset and reseed:
> `docker compose down -v && docker compose up -d db && make migrate && make seed`.

### Run the test suite

```bash
make check        # ruff + mypy + backend pytest + frontend lint, Vitest, build
```

CI runs the same checks plus `terraform fmt -check` and `terraform validate`
on every PR. None of these steps require API keys; the `fake` LLM and
embedder run offline by default.

## Evaluation

The evaluation harness lives in `eval/`. Three evaluators against a
hand-labeled synthetic benchmark:

| Evaluator | Metric | Where |
| --- | --- | --- |
| Extraction | per-field exact-match after typed normalization (trim+casefold for strings, ISO canonical for dates, ±0.01 for numbers); reports micro / macro / per-field accuracy + per-field precision/recall | `eval/labels/extraction_labels.json` |
| Retrieval | precision@k, recall@k, MRR (k=5) | `eval/labels/retrieval_labels.json` |
| RAG | citation-validity rate, answer-cites-relevant rate, expected-substring-match rate, refusal rate | `eval/labels/rag_labels.json` |

**No fabricated numbers.** Under either fake provider, the harness emits
`n/a (...)` and refuses to write a numerical result for the affected metric;
this n/a gate enforces the project rule "never fabricate evaluation
numbers" in code. `eval/RESULTS.md` therefore ships in a
**PENDING / methodology-only** state until a real-provider run produces real
numbers. See [issue #13](https://github.com/div0rce/sentinel/issues/13).

The full methodology defense (every metric choice, normalization rule, and
honesty caveat) is in [`docs/evaluation.md`](docs/evaluation.md).

No numbers are committed yet. To produce them locally:

```bash
export ANTHROPIC_API_KEY=...
export OPENAI_API_KEY=...
export LLM_PROVIDER=anthropic
export EMBEDDINGS_PROVIDER=openai
make migrate && make seed && make eval
```

…or on a single free Google AI Studio key (re-seed first, since Gemini embeddings
are not comparable to OpenAI's):

```bash
export GEMINI_API_KEY=...
export LLM_PROVIDER=gemini
export EMBEDDINGS_PROVIDER=gemini
export GEMINI_MODEL=gemini-3.5-flash
export GEMINI_EMBEDDING_MODEL=gemini-embedding-2
export EMBEDDING_DIM=1536
make migrate && make seed && make eval
```

## Governance & guardrails

Three pillars, all deterministic and tested:

1. **Citation-or-refuse.** `rag.answer_query` requires the LLM to emit
   `[chunk:N]` markers and refuses if any cited id wasn't in the retrieval
   set. The same rule applies field-by-field in extraction. Source:
   `backend/app/rag.py`, `backend/app/extract.py`.

2. **PII redaction.** A registry of named regex patterns
   (`EMAIL`, `SSN`, `CREDIT_CARD`, `PHONE`, `IPV4`) replaces matches with
   `[REDACTED:KIND]`. Idempotent: a second pass over redacted output is a
   no-op. Runs **pre-storage** (chunks at ingest) and **pre-LLM** (the
   prompt sent to the LLM). Toggle via `PII_REDACTION_ENABLED` (default
   `true`). Source: `backend/app/guardrails.py`. Specification:
   [`docs/guardrails.md`](docs/guardrails.md).

3. **Confidence gating + HITL routing.** Per-field confidence below
   `CONFIDENCE_REVIEW_THRESHOLD` (default `0.75`) sets `requires_review=true`
   on the extraction. The deterministic FSM in `backend/app/workflow.py`
   routes to one of three states (`auto_approved`, `needs_review`,
   `rejected`) and is idempotent: re-routing the same extraction never
   creates a second `workflow_items` row. Specification:
   [`docs/workflow.md`](docs/workflow.md).

Every model suggestion and every human decision writes exactly one
`audit_events` row in the same transaction as the state change. The
repository layer has no `update` or `delete` path; replaying an item's
events reproduces its current state. Specification:
[`docs/audit-and-review.md`](docs/audit-and-review.md).

## Infrastructure

Terraform for AWS ECS Fargate + RDS, validated in CI (`terraform fmt -check`,
`terraform validate`). **It is not deployed:** this repo records no
`terraform apply`, no hosted demo, and no deployment screenshots. The M10 stack
defines an ephemeral demo environment in `us-east-1`:

- VPC with two public subnets, no NAT Gateway (cost posture; the avoided
  NAT Gateway is the largest avoidable line item, ~$32/month idle).
- ECS Fargate behind an ALB. Frontend (nginx serving the Vite SPA) is the
  default target. Backend (FastAPI) receives `/health` directly from the
  ALB; everything else under `/api/*` is reverse-proxied by nginx and the
  `/api` prefix is stripped before reaching FastAPI.
- RDS Postgres 16 (`db.t4g.micro`, single-AZ). Hard invariant:
  `publicly_accessible = false`; the security group only permits ingress
  from the backend task SG.
- ECR for the two images, SSM Parameter Store for runtime secrets (API keys
  and `DATABASE_URL`), and a tightly scoped GitHub Actions OIDC role for CI.

Estimated idle cost if applied: **~$45/month** (an estimate, not a measured
bill), dominated by the ALB + Fargate + RDS.

CD is **manual-dispatch only** via `.github/workflows/cd.yml`. There is no
`push:` or `pull_request:` trigger; the trigger gate is the cost-control
mechanism. The CD job assumes the OIDC role, builds and pushes images to
ECR, and force-redeploys the ECS services. The workflow has zero recorded runs.

The full operator runbook (apply / write secrets / deploy / destroy) and
the cost-and-security posture rationale live in
[`infra/README.md`](infra/README.md). The documented contract for any demo
apply is **`terraform destroy` immediately after capturing screenshots**.

## Limitations & synthetic-data disclaimer

This is a portfolio project. The honest limitations:

- **All data is synthetic.** The corpus under `data/sample/` is generated
  deterministically by `scripts/gen_synthetic_corpus.py` with a fixed seed.
  No real customer documents have ever been ingested. Performance on real,
  noisy production documents will differ.
- **The eval set is small.** Five invoices for extraction, six retrieval
  queries, five RAG questions. Numbers from this set should be treated as
  **smoke-level signal**, not statistically significant accuracy claims.
  Expanding the labeled set is on the post-M11 backlog; the current
  pending/methodology-only state of `eval/RESULTS.md` is documented in
  [`docs/evaluation.md`](docs/evaluation.md).
- **No real-provider numbers committed yet.** `eval/RESULTS.md` ships in
  PENDING state. Real-provider numbers depend on a one-time `make eval` run
  with paid API keys, tracked in
  [issue #13](https://github.com/div0rce/sentinel/issues/13).
- **Demo-only infrastructure posture, not deployed.** Single-AZ RDS, no Multi-AZ, no
  auto-scaling, no remote Terraform state, no TLS certificate by default
  (the ALB SG already permits 443; attach an ACM cert and add a 443
  listener to enable). See `infra/README.md` for the full list of
  production-readiness gaps.
- **Self-reported confidence is a routing signal, not a calibrated
  probability.** The M4 extraction schema collects per-field confidence
  from the LLM itself; it's used to route low-confidence fields to a human
  reviewer (M5/M6) but is **not** reported as calibrated probability in
  the evaluation harness. Calibrating model self-assessment is its own
  research surface.
- **Citation-validity is an in-context check.** It verifies that a cited
  chunk id is in the retrieval set, not that the cited chunk *actually
  contains* the supporting fact. The `cites-relevant` evaluator is the
  closest the harness gets to "the cited chunk is the right one"; an
  LLM-judge faithfulness check is the natural next step and is out of M9
  scope.

## Roadmap

Built to date (PRs in the GitHub history):

- M0: Scaffolding, tooling, CI
- M1: Data model + migrations (pgvector)
- M2: Ingestion + embeddings
- M3: Retrieval + citation-grounded RAG
- M4: Schema-constrained structured extraction
- M5: Guardrails (PII redaction, confidence gating)
- M6: Deterministic, idempotent workflow engine
- M7: Append-only audit log + HITL approval
- M8: Frontend (Query, Review, Dashboard)
- M9: Evaluation harness + methodology defense
- M10: Containerization + Terraform for AWS (validated, not deployed) + manual CD workflow
- M11: Docs, architecture diagram, demo script

Post-M11 backlog (tracked in `MILESTONES.md`):

- Multi-tenant separation; role-based access on the review queue.
- Eval expansion (larger labeled set, per-category breakdown,
  LLM-judge faithfulness).
- Observability: OpenTelemetry traces, dashboards.
- Production-readiness for the AWS stack: Multi-AZ RDS, private subnets +
  NAT or VPC endpoints, ACM/ALB TLS, S3 + DynamoDB Terraform backend.

## Project map

```
sentinel/
├── README.md MILESTONES.md PROGRESS.md CLAUDE.md HANDOFF.md
├── Makefile pyproject.toml uv.lock .pre-commit-config.yaml .env.example
├── docker-compose.yml .dockerignore
├── .github/workflows/{ci.yml, cd.yml}
├── backend/
│   ├── app/
│   │   ├── main.py config.py db.py models.py observability.py
│   │   ├── embeddings/  # interface + OpenAI + Gemini + Fake
│   │   ├── llm/         # interface + Claude + Gemini + Fake
│   │   ├── ingest.py retrieval.py rag.py extract.py
│   │   ├── guardrails.py workflow.py audit.py
│   │   ├── extraction_schemas/  # Pydantic schemas registered with the extractor
│   │   ├── repositories/        # documents, chunks, extractions, workflow_items, audit_events
│   │   └── routers/             # query, extract, review, dashboard, health
│   ├── alembic/  # migrations
│   ├── tests/    # pytest, runs against the CI Postgres+pgvector service
│   └── Dockerfile
├── frontend/
│   ├── src/{App.tsx, api.ts, views/{Query,Review,Dashboard}.tsx, ...}
│   ├── nginx.conf.template Dockerfile
│   └── tests via Vitest under src/__tests__/ and src/views/__tests__/
├── eval/                       # labels, harness, normalize, results, RESULTS.md
├── data/sample/                # SYNTHETIC corpus + README marking it synthetic
├── infra/                      # Terraform (network, ecr, rds, ecs, secrets, ci_oidc)
├── docs/
│   ├── architecture.md architecture.mmd
│   ├── demo.md
│   ├── guardrails.md workflow.md audit-and-review.md evaluation.md
│   └── adr/
└── scripts/                    # gen_synthetic_corpus.py and friends
```

## License

[MIT](LICENSE).

---

Built as a portfolio project. See [`MILESTONES.md`](MILESTONES.md) for the
milestone-driven workflow that produced the codebase.

Built by Moustafa Nasr · [github.com/div0rce](https://github.com/div0rce) · [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
