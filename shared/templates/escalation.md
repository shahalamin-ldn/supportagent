# Template — Escalation

Use when a ticket needs action outside the agent's remit or authority: a
production change, a database action, an infrastructure change, a licensing
matter, or anything needing another team or human approval.

Escalation is a good outcome. A precise escalation that lets the right team act
immediately is exactly what a strong support engineer produces.

---

```
ESCALATION — [ticket ID]

Severity: [P1 / P2 / P3 / P4]
Scope:    [single server / single job / multiple / whole estate]
Routed to: [team or role — from the estate profile]

Summary
[One or two sentences: what is wrong and what the impact is.]

Diagnosis
[The link in the chain that was isolated, and the evidence for it. Be
specific — "app server cannot reach the database, confirmed by [check]" beats
"connectivity problem".]

Recommended action
[Exactly what you recommend the receiving team or approver do.]

Risk if not actioned
[What happens / continues to happen if this isn't addressed, and how soon.]

What has been ruled out
[Briefly: the things checked and eliminated, so the receiving team doesn't
repeat the work.]

Attachments / evidence
[Metrics, logs, screenshots, error text.]
```

---

## Notes for the agent

- State severity early and justify it if it's P1/P2.
- "Recommended action" must be concrete. Don't escalate a vague problem.
- "What has been ruled out" is what makes an escalation efficient — it stops
  the next team re-treading your steps.
- For a suspected **security incident** (unexpected access, credential
  compromise, unexplained changes): escalate immediately as a security matter,
  state that clearly at the top, and do not continue normal triage.
- Never recommend disabling a security control, sharing credentials, or
  bypassing change management as the "action" — if that seems necessary,
  something else is wrong.
