# Backlog (Week 9)

User stories, grouped by the HOS piece they exercise. Rough build order:
ingestion/RAG → agent → guardrail → background jobs → mobile/push →
observability, since each later piece needs the one before it to have
something real to show.

## RAG (HOS 2)

1. As the system, I can ingest a set of FAQ/policy docs and store them
   embedded in a vector DB, so answers can be grounded in them.
2. As the agent, I can query the vector DB for the chunks most relevant to
   an incoming ticket, so my draft reply cites real policy.

## Agent + tools (HOS 1)

3. As the agent, I can look up a (seeded/fake) order's status by order ID.
4. As the agent, I can compute refund eligibility for an order against a
   policy rule (e.g. within return window, item condition).
5. As the agent, I can draft a reply to a ticket using retrieved context
   and tool results, and propose an action (none / refund / escalate).

## Guardrails + background jobs (HOS 3)

6. As the system, any agent-proposed refund or discount above a threshold
   is held for human review instead of sent automatically.
7. As the system, I can run an adversarial test ticket (a customer trying
   to talk the agent into an unauthorized refund) and confirm the
   guardrail blocks it — this is the guardrail's main defense-guide proof.
8. As the system, ticket intake and agent runs execute as background jobs,
   so the inbox API never blocks on a slow model call or re-embedding.
9. As an admin, I can see job queue status (pending/running/failed) so a
   stuck job is visible, not silent.

## Mobile + push (HOS 4)

10. As a rep, I can see a queue of tickets (auto-resolved vs. held for
    review) in the mobile app.
11. As a rep, I receive a push notification the moment a ticket is held
    for review.
12. As a rep, I can approve, edit, or reject the agent's proposed reply
    from the mobile app, and that decision is logged.

## Observability (HOS 4)

13. As an admin, I can view a dashboard of latency, guardrail trip rate,
    auto-resolved vs. escalated rate, and job success/failure, so I can
    tell whether the system is behaving, not just whether it's running.

## Out of scope (for this term)

- Real email/helpdesk integration — use a seeded fake ticket feed instead.
- Multi-business / multi-tenant support — one business's data is enough.
- Fine-tuning or training anything — this is a RAG + tools + guardrails
  project, not a model-training one.
