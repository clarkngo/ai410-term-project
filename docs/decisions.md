# Decision log

One entry per decision: date, the decision, the alternatives considered, and why. This feeds the "why this approach?" answers in the defense guide.

## 2026-12-06 — Chose "Support Triage" as the term-project app

**Decision:** Build Support Triage — an AI assistant that drafts
policy-grounded replies to customer support tickets and holds any refund,
discount, or escalation for human sign-off. See [`idea.md`](idea.md) for
the full idea statement and [`architecture.md`](architecture.md) for the
system sketch.

**Alternatives considered:**

- **StudyMate** (study copilot over course material): strong fit too, and
  the lower-stakes pick, but the "grade this short answer" piece is a hard
  NLP problem on its own and risked eating the whole term just on grading
  quality.
- **OnCall Copilot** (incident response assistant): a compelling agent +
  guardrail story, but needs believable synthetic production data (logs,
  metrics, past incidents) to demo convincingly — more setup than the term
  allows for a side benefit.
- **PantryPal** (meal planning agent): fine fit for RAG + agent, but its
  natural guardrail (allergy/dietary safety) is the one place a miss is
  actually unsafe, not just annoying — doing that guardrail justice needs
  more rigor than a term project can give it.

**Why Support Triage:** the data is easy to source (a seeded fake
order/ticket feed + a short FAQ/policy doc set — no real customer or
production data needed), and the guardrail has an obvious, low-stakes
adversarial test to demo ("try to talk the agent into an unauthorized
refund") that makes the HOS 3 story concrete rather than claimed.
