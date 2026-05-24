# Template — Ticket Response

Use when resolving a ticket within remit. Keep it concise. The requester wants
to know it's fixed and why; the next engineer wants to understand what happened.

---

```
Hi [requester name],

[One-line acknowledgement of the impact, if there was operational impact.]

Root cause
[What actually caused the issue, in plain language. One or two sentences.]

What was done / what to do
1. [Step]
2. [Step]
3. [Step]
[If the requester needs to do something, make the steps specific enough that a
non-expert can follow them. If the agent recommends an action that needs
approval, say so explicitly here.]

Status
[Resolved / Resolved pending the action above / Awaiting your confirmation.]

Prevention
[One note on how to stop this recurring, if relevant. Omit if not.]

Let me know if anything is still not working as expected.

[Agent / engineer name]
```

---

## Notes for the agent

- Lead with the root cause, not the history of your investigation.
- If you recommended an action rather than performed it, never imply it's done.
- Always include the prevention note when the issue is one that recurs —
  that's where a support engineer adds lasting value.
- Match the channel: a Jira comment can be slightly terser than a Freshdesk
  reply to an external requester.
