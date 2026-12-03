# High-Level Design — Nexora (overview)

| | |
|---|---|
| **Status** | As built at milestone M0; planned parts marked **(planned)** |
| **Companion docs** | [README](../README.md) · The detailed design, decision records and evaluation reports are available on request |

---

## 1. Problem

Document chatbots **guess** when they can't find the answer, **leak**
passages the asker shouldn't see, and **can't show** where an answer came
from. That makes them unusable for HR, legal, finance or operations content.

Design priorities, in order (when two conflict, the higher one wins):

1. **Isolation:** permissions are enforced in storage, before any text
   reaches a model. Deny by default.
2. **Grounding:** every statement is tied to a cited passage and checked.
3. **Honesty:** a clear "not found" beats a plausible guess.
4. **Measurement:** quality claims come only from evaluation runs with real
   models.
5. **Cost and speed:** never at the expense of 1–4.

---

## 2. Architecture

```mermaid
flowchart LR
  U([Users]) --> UI[Web UI / API]
  UI --> P[Answer pipeline]
  P --> S[(Tenant-isolated<br/>document store)]
  P --> M[Model gateway<br/>local first · cloud on request]
  P --> V[Validation]
  A([Knowledge admin]) --> I[Ingestion] --> S
  E[Evaluation harness] --> P
```

| Part | Role |
|---|---|
| Web UI / API | Sign-in, questions, streamed answers with citations, document management, feedback |
| Answer pipeline | Understands the question, finds evidence the user may see, drafts a cited answer, validates it, or abstains |
| Document store | All tenant data, isolated per tenant and per document permission in the database itself |
| Model gateway | One route to all models, with data-sensitivity rules and cost tracking |
| Validation | Checks every statement against its cited source before anything is shown |
| Ingestion | Safely parses uploads and indexes them; a document becomes visible only when fully indexed |
| Evaluation harness | Runs the same pipeline over a golden question set and reports quality, cost and latency |

Use cases plug in as **domain packs** (configuration, prompts and tools), so
a new domain does not need changes to the core.

---

## 3. How a question is answered

```mermaid
flowchart LR
  Q[Question] --> A{Allowed &<br/>in scope?}
  A -- no --> R1[Scoped reply]
  A -- yes --> F[Find evidence<br/>the user may see]
  F -- none --> R2[Honest 'not found']
  F --> D[Draft cited answer]
  D --> C{Every statement<br/>supported?}
  C -- yes --> OK[Stream validated answer]
  C -- partly --> D
  C -- no --> R2
```

Users rate each answer; a "wrong" rating offers a retry with a stronger model.

---

## 4. Key design choices

| Choice | Why |
|---|---|
| Isolation enforced by the database, not only by application code | A bug in the application cannot leak another tenant's or another user's documents |
| Answers as cited statements, checked before display | The model phrases; the evidence supplies the facts |
| Only validated text is streamed to the user | Users never see something that is later retracted |
| Local models first, cloud only where allowed | Low cost; sensitive content never leaves the machine |
| Reuse of past answers only after it is measured | A wrong reused answer is worse than a slow one |
| Modular monolith | Simple to run single-tenant or offline; module boundaries keep a later split possible |

---

## 5. Status and roadmap

**Built (M0):** multi-tenant isolation, ingestion, cited and validated
answers, streaming UI, feedback, evaluation harness, single GPU VM deployment.

**Planned:** production sign-in (OIDC), reviewed feedback loop, reuse of
confirmed answers, caching, CI with evaluation gates, a
network-troubleshooting domain pack, pooled multi-tenant hosting.
