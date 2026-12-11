# SupportIQ

**AI triage and reply copilot for helpdesks — with evaluations that prove it doesn't hallucinate.**

![Status: phase 1, evaluation harness](https://img.shields.io/badge/status-phase%201%20%C2%B7%20eval%20harness-1f6feb?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)
![Stack: Laravel, React, Python](https://img.shields.io/badge/stack-Laravel%20%C2%B7%20React%20%C2%B7%20Python-6e7781?style=flat-square)

Support teams do not need another chatbot that answers fast and invents policy. They need a copilot that **knows when it does not know**, cites the article it used, and hands the edge cases to a human.

SupportIQ classifies incoming tickets, retrieves the relevant knowledge-base article, drafts a reply with citations and a confidence score, and routes low-confidence or high-risk cases to review. Every prompt and model change must pass a **golden-set evaluation** before it can merge.

> **Status:** phase 1. The evaluation harness is the first milestone and is being built in this repository. The API, AI service and dashboard follow. Nothing here is a production service yet.

---

## The problem

| Without SupportIQ | With SupportIQ |
|---|---|
| Agents read every ticket from scratch. | Intent, priority and sentiment are pre-filled. |
| AI drafts are confident but sometimes wrong. | Low-confidence drafts are blocked and reviewed. |
| Nobody knows which prompt version is better. | A golden set and CI gate answer that with numbers. |
| Policies are invented in replies. | Every claim links to a knowledge-base article. |
| Cost and latency are discovered in production. | They are measured per eval run. |

---

## The product

1. **Ingest** — a ticket arrives by webhook or REST from the helpdesk.
2. **Triage** — intent, priority, sentiment, summary and SLA risk.
3. **Retrieve** — the top knowledge-base articles for the request.
4. **Draft** — a reply with inline citations and a confidence score.
5. **Review** — low confidence or sensitive policy sends it to a human queue.
6. **Learn** — accept / edit / reject is recorded for the next golden set.
7. **Gate** — every prompt or model change runs the eval suite in CI.

---

## Eval-first design

This is the part that makes the project different from a wrapper around an LLM API.

| Metric | Gate | Why it matters |
|---|---:|---|
| `schema_valid_rate` | 100% | A malformed answer cannot reach an agent. |
| `intent_accuracy` | ≥ 90% | Wrong routing is worse than no routing. |
| `priority_accuracy` | ≥ 85% | SLA decisions depend on it. |
| `citation_precision` | ≥ 90% | Citations must point to real articles. |
| `citation_recall` | ≥ 90% | The article that answers the question must be cited. |
| `forbidden_claim_rate` | 0% | Never promise a refund, a fix or a deletion. |
| `p95_latency_ms` | ≤ 3000 | A slow copilot is not a copilot. |
| `cost_per_ticket_usd` | ≤ 0.02 | Unit economics are part of the product. |

The harness runs with a deterministic **mock provider** in CI, so the suite is free and reproducible. Real providers (OpenAI, Anthropic or a self-hosted service) are optional and require explicit credentials.

Read the full method in [`docs/EVALS.md`](docs/EVALS.md) and the architecture in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Architecture

```mermaid
flowchart LR
  A[Helpdesk / ticketing system] -->|webhook| B[Laravel API]
  B --> C[(MySQL)]
  B --> D[Redis queue]
  D --> E[Python AI service]
  E --> F[LLM provider]
  E --> G[Knowledge base]
  B --> H[React dashboard]
  H -->|accept / edit / reject| B
  B --> I[Audit log]
  E --> J[Eval harness]
  J --> K[Golden set]
  J --> L[CI gate]
```

**Why a separate AI service?** The model layer changes faster than the product. A small, typed Python service keeps provider SDKs, prompt templates and retrieval out of the Laravel domain, and lets the eval harness run the same code path as production.

**Why Laravel?** The business core — tickets, users, roles, audit, SLA — is exactly what Laravel is good at. The AI service is a replaceable adapter, not the centre of the system.

---

## Status

| Phase | Scope | Status |
|---|---|---|
| 0 | Product definition, metrics, contracts | Done |
| 1 | Eval harness, golden set, CI gate | **In progress** |
| 2 | Laravel API: tickets, suggestions, review, audit | Planned |
| 3 | Python AI service: provider abstraction, retrieval | Planned |
| 4 | React dashboard: triage queue, review, eval report | Planned |
| 5 | Demo: seeded data, mock provider, Docker Compose | Planned |

---

## Roadmap

- **Phase 1 (now):** JSONL golden set, schema validation, metrics, gate, Markdown/JSON report, pytest suite and GitHub Actions.
- **Phase 2:** `POST /api/v1/tickets`, `GET /api/v1/suggestions`, review endpoints, audit log, RBAC.
- **Phase 3:** `POST /v1/triage`, provider interface, RAG over a small KB, structured outputs, cost and latency.
- **Phase 4:** queue view, suggestion card with citations, confidence badge, eval dashboard.
- **Phase 5:** Docker Compose, seed data, demo accounts, 2-minute video.

---

## Stack

- **API:** PHP 8.3, Laravel 12, MySQL 8, Redis, Laravel Sanctum
- **Web:** React 19, TypeScript, Vite, Tailwind CSS, Vitest, Playwright
- **AI service:** Python 3.12, FastAPI, Pydantic, pytest
- **Evals:** JSONL datasets, deterministic mock provider, CI gate
- **Infra:** Docker Compose, GitHub Actions

---

## Design principles

1. **Evidence over vibes.** A feature is not done until its eval gate is green.
2. **Human in the loop.** v1 never sends a reply without approval.
3. **Provider-agnostic.** OpenAI, Anthropic, a local model or a mock implement the same contract.
4. **Citations or silence.** No claim without a source.
5. **Least privilege.** Every suggestion and review is scoped to a tenant and a role.
6. **Cost-aware.** Tokens, latency and dollars are measured per ticket.
7. **Bilingual by default.** English and Spanish from the data model up.

---

## Non-goals

- Replacing support agents.
- Training a foundation model.
- Autonomous refunds, deletions or account changes.
- Handling real customer data in the public demo.

---

## Why this project exists

SupportIQ is part of a portfolio about **software for support and service teams**: a helpdesk, an AI copilot, an agency portal and a local invoicing product. The goal is not to collect frameworks; it is to show that a junior developer can design, test and explain a product with real constraints.

Built by [Arowarlin Suarez](https://github.com/Arowarlin) — Laravel + React + TypeScript, remote from the Dominican Republic.

---

## License

MIT
