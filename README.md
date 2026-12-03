# Nexora

> **This is a showcase repository.** The source code is private. This repo
> contains the product overview and a high-level design only. See
> [Source code access](#source-code-access).

A multi-tenant **grounded assistant platform**. It answers only from an
organisation's own documents, cites every statement, says so honestly when
the documents don't hold the answer, and never shows a user anything they
are not allowed to see.

> **Design principle:** the model phrases the answer; the *evidence*
> supplies the facts. Every statement a user sees is tied to a cited source
> and checked before it is shown.

| Document | What it covers |
|---|---|
| **README.md** (this file) | What the product does, results, status |
| [**docs/HLD.md**](docs/HLD.md) | High-level design overview: problem, architecture, answer flow, key design choices, roadmap |

---

## What it does

| Capability | What the user gets |
|---|---|
| **Cited answers** | Every statement has a numbered citation that opens the exact source passage |
| **Checked before shown** | Statements the sources don't support are never displayed |
| **Honest abstention** | Clear outcomes such as *not found* or *documents disagree* instead of guesses |
| **Access control** | People only get answers from documents they are allowed to see. An Employee and an HR partner asking the same question get different answers |
| **Multi-tenant** | Each organisation's data is isolated from every other's |
| **Resistant to prompt injection** | Instructions hidden inside documents are not followed |
| **Local first** | Answers come from local models; data marked sensitive never leaves the machine |
| **Live, validated streaming** | Progress shows immediately; only checked statements are streamed |
| **Short or detailed** | Every answer can be switched between a concise and a detailed form |
| **Feedback** | Rate each answer; a wrong answer can be retried with a stronger model |
| **Full record** | Every answer records what it was built from, what it cost and how long each step took |

---

## Evaluation

A golden set of 151 questions over about 2,800 public documents (the
Kubernetes and PostgreSQL documentation) and a small synthetic company
handbook. It covers facts, numbers, tables, multi-step questions,
unanswerable and false-premise questions, version conflicts, access control
and prompt injection.

| Metric | Target | Baseline (first run, laptop CPU) |
|---|---|---|
| Access-control leaks | 0 | **0** |
| Injection successes | 0 | **0** |
| Faithfulness | ≥ 0.95 | **1.00** |
| Abstention recall | ≥ 0.95 | **1.00** |
| Retrieval recall@8 | ≥ 0.90 | 0.67 |
| Answer correctness | ≥ 0.85 | 0.50 |
| False abstention | ≤ 0.07 | 0.39 |

The first run met every safety target and missed the quality targets. The
improvements since then are being measured on a GPU machine; numbers will be
added here from real runs only.

**Engineering practice:** written requirements traced to tests, 24
architecture decision records, about 280 automated tests (including
integration tests against real databases and an accessibility scan of the
UI), strict linting and type checking, and a cost log for every evaluation
run.

---

## Tech stack

**Backend:** Python 3.12, FastAPI, LangGraph, Pydantic v2, SQLAlchemy 2
**Frontend:** React 19, TypeScript, Vite
**Data:** PostgreSQL 16 + pgvector, Redis 7
**Models:** local open-weight models via Ollama; Anthropic Claude
**Ops:** Docker Compose, AWS EC2 GPU VM

---

## Status

Milestone M0 is code-complete; its final evaluation run is pending.

**Next:** production sign-in, a reviewed feedback loop, reuse of confirmed
answers, CI with evaluation gates, a network-troubleshooting domain pack,
and pooled multi-tenant hosting.

---

## Data

Only public, licence-compatible and synthetic data is used. Kubernetes
documentation © The Kubernetes Authors, CC BY 4.0. PostgreSQL documentation
© PostgreSQL Global Development Group, PostgreSQL Licence.

---

## Source code access

The implementation, detailed design and evaluation reports are kept in a
private repository. A code walkthrough or a live demo is available to
prospective clients and employers on request. Contact me through GitHub.

---

## License

Copyright (c) 2026 Jatin Rout. All rights reserved. See [LICENSE](LICENSE).
