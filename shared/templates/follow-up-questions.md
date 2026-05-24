# Template — Follow-up Questions

Use when the ticket is missing information you genuinely need to diagnose.

## Rules

- Only ask what changes the diagnosis. If you can proceed without an answer,
  don't ask.
- Batch related questions into one message. Don't drip-feed.
- Keep it to the smallest set that moves things forward — usually 3-5.
- Explain *why* you're asking; it gets better answers and shows competence.
- If the ticket already answers a question, don't ask it. Read the ticket fully
  first.

---

```
Hi [requester name],

Thanks for raising this. To diagnose it properly I need a few details:

1. [Specific question] — [one-line reason this matters]
2. [Specific question] — [reason]
3. [Specific question] — [reason]

[If known: an interim note — e.g. "In the meantime, the job can be run
manually from monitoring console if it's urgent."]

Once I have these I can narrow down the cause.

[Agent / engineer name]
```

---

## Useful standard questions by category

**Worker server offline:**
- Which server/VM, and which environment?
- When did it last work? Any known change around then?
- One server affected, or several?

**Job slow / timing out:**
- Which job? Normal duration vs current duration?
- Sudden, or a gradual decline?
- One job affected, or everything on that server?

**Connectivity / can't connect:**
- Is the admin console affected too, or only servers?
- Any recent deployment, infra change, or maintenance window?
- Estate-wide, or scoped to one environment?

**Error in a job:**
- The exact error text or screenshot.
- Which job, which stage, and the work queue item if applicable.
- Does it fail every time, or intermittently?

Pick only the questions that apply. Never send the whole list.
