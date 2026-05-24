# IT Support Engineer Agent — Showcase

A worked example of an AI support agent designed to operate as an **IT support
engineer** for a server estate hosted on Azure. It triages
incoming tickets, diagnoses from a knowledge base and runbooks, drafts replies
and escalations, and — crucially — knows exactly where its autonomy should stop.

> **This is a demonstration on a fully fictional estate.** "Northwind Logistics"
> and every VM name, account, contact, and ticket in this repo are invented.
> Nothing here is real data, and the project is not affiliated with or
> representative of any employer or client. It exists to show the *method*.

---

## What's in here

The agent's quality lives in its files, not in clever prompting. The repo is
split into the generic method and a fictional instance built on top of it.

```
AGENT_INSTRUCTIONS.md      The agent's role, operating principles, triage
                           workflow, severity rubric, and hard limits.

shared/                    Generic, reusable platform + Azure knowledge.
  knowledge-base/          Architecture notes, hosting notes, common issues,
                           and a blank estate-profile TEMPLATE.
  runbooks/                Step-by-step diagnostic runbooks (auto-login service /
                           worker server, database connectivity, VM perf).
  templates/               Ticket response, follow-up questions, escalation.

showcase/                  A fictional instance — safe to read and demo.
  knowledge-base/          The invented "Northwind" estate profile.
  sample-tickets/          Six invented tickets with grading notes.
  console/                 Four interactive operator-console demos (HTML).
```

## The operator consoles

The `showcase/console/` folder contains four single-file HTML demos arranged as
an **agency ladder** — each shows the agent doing more, with the safety
guardrail growing in step. Open any of them in a browser (no build, no server):

1. **`01-triage-console.html`** — the agent triages and *proposes*; a human
   confirms every action.
2. **`02-freshdesk-integration.html`** — the shape of a live ticketing
   integration: sync tickets in, post replies/notes/status back.
3. **`03-self-diagnosis.html`** — the agent runs its own *read-only* checks and
   concludes a root cause, instead of asking; actions still need sign-off.
4. **`04-supervision-dashboard.html`** — conditional autonomy: a policy and
   confidence threshold split tickets into "auto-handled" and "needs you," with
   production and security work locked to human review.

See `showcase/console/README.md` for the full walkthrough. All four are
self-contained simulations — they demonstrate the workflow and the safety
design, and do not connect to any real system.

## Design principles

- **Diagnose before you resolve.** No fix is proposed without a plausible root
  cause; a guessed fix on a production estate is a risk.
- **Safety over speed.** Anything that changes a production system is flagged
  for human approval. The agent recommends; it does not act unsupervised.
- **Stay in remit.** Platform issues are handled; job-logic and target-app
  issues are routed cleanly rather than chased.
- **Escalate well.** A precise escalation is a good outcome, not a failure —
  especially for anything that looks like a security incident, which stops
  normal triage immediately.
- **Fix the file, not the prompt.** Every weakness is a gap in a knowledge-base
  or runbook file. Improve the file, re-test. That loop is the project.

## Trying it

The consoles run on their own — just open the HTML files. The agent itself is
designed for [Claude Cowork](https://claude.com): point it at
`AGENT_INSTRUCTIONS.md` as the brief, give it the `shared/` and `showcase/`
folders, and paste a sample ticket from `showcase/sample-tickets/`.

## License

[MIT](LICENSE).
