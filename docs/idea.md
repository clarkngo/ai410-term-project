# Idea (Week 6)

**App: Support Triage** — an AI assistant that sits in a small business's
customer support inbox, drafts policy-grounded replies to incoming tickets,
and holds anything involving a refund, discount, or escalation for a human
to approve before it goes out.

Support Triage combines all four Hands-On Skills around a single decision
point: can the system reply to a customer on its own, or does a human need
to sign off first? An agent with tool calling (HOS 1) reads incoming
tickets, looks up order status and refund eligibility, and drafts a reply.
Retrieval-augmented generation over the store's FAQ and policy documents
(HOS 2) grounds that reply in the business's actual rules instead of
invented ones. A guardrail layer checks every refund, discount, or
escalation the agent proposes against policy, blocking or holding it for
review, while ticket intake and document re-embedding run as background
jobs so customer-facing replies aren't blocked on ingestion (HOS 3). When a
ticket is held for review, a mobile client notifies the on-duty rep by push
notification, and an observability layer tracks latency, guardrail trip
rate, and job health so the team can see whether the system is behaving
(HOS 4).

The pieces aren't decorative: remove any one of them and the app breaks in
a specific, demonstrable way — no RAG and it invents policy; no guardrail
and it can auto-approve a refund it shouldn't; no background jobs and
ticket intake blocks the chat; no mobile/push loop and a flagged ticket
sits unseen.
