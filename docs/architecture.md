# Architecture (Week 8 sketch)

## Components

| Component | Role | Candidate tech |
|---|---|---|
| Inbox API | Receives/stores incoming customer messages as tickets | FastAPI + Postgres |
| Job queue | Runs ingestion, embedding, and agent turns off the request path | Redis + RQ (or Celery) |
| Vector DB | Stores embedded FAQ/policy docs for retrieval | Chroma (local) or pgvector |
| Agent | Tool-calling loop that drafts a reply per ticket | Claude API, tool use |
| Guardrail layer | Evaluates any proposed refund/discount/escalation against policy before it can be sent | Rule checks + a second model call as judge |
| Mobile client | Rep-facing app: ticket queue, approve/edit/reject, push notifications | React Native + Expo |
| Observability | Latency, guardrail trip rate, job health, tool-call success | Structured logs + a small metrics/dashboard page |

## Data flow

```mermaid
flowchart TD
    A[Customer message] --> B[Inbox API: create ticket]
    B --> C[(Job queue)]
    C --> D[Agent run]
    D --> E[RAG: query vector DB\nFAQ + policy docs]
    E --> D
    D --> F{Guardrail check}
    F -->|refund/discount/escalation\nwithin policy or none proposed| G[Auto-send reply\nticket resolved]
    F -->|exceeds policy / flagged| H[Hold ticket]
    H --> I[Push notification\nto rep's mobile app]
    I --> J[Rep approves / edits / rejects]
    J --> G
    D -. latency, tokens,\nguardrail decision, job status .-> K[(Observability store)]
    C -. job success/failure .-> K
```

## Why this shape

- **Agent and RAG are separable in the diagram but coupled in practice** —
  the agent can't draft a grounded reply without a retrieval step, so RAG
  is a tool call inside the agent loop, not a separate pipeline.
- **The guardrail sits after the agent, before send** — it only has to
  evaluate the agent's *proposed* action (reply text + any refund/discount
  amount), not re-derive policy itself. Keeps it simple enough to unit test
  with adversarial prompts.
- **Background jobs own anything that isn't instant**: initial doc
  ingestion/embedding, nightly re-embedding, and the agent run itself (so a
  slow retrieval or model call never blocks the inbox API).
- **Observability is a side-channel**, not inline — every stage emits a
  record (latency, decision, success/failure) to one store so the
  dashboard and the defense-guide demo can both query it.

## Open questions for Week 9 scoping

- Real inbox integration (email/webhook) vs. a seeded fake ticket feed —
  likely fake feed, to keep the demo self-contained.
- Where the guardrail threshold (e.g. refund amount) lives — config file
  vs. a policy doc the agent also retrieves from.
- Whether the mobile client is a real Expo app or a thin PWA if build time
  runs short — tradeoff to capture in `decisions.md` once decided.
