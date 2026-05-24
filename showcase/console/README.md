# Operator consoles — the agency ladder

Four self-contained HTML demos of the IT support agent, arranged
as a progression. Each is a single file — just open it in a browser, no setup.
**All four are simulations on the fictional Northwind estate.** They mock data and
mock any external calls; nothing touches a real system. Safe to demo and publish.

Open them in order — they tell the story of an agent becoming progressively more
capable, with the safety guardrail growing in step.

## The files

**`01-triage-console.html` — baseline.**
The agent triages a queue in priority order and *proposes* everything:
classification, hypothesis, the drafted reply/escalation. A human confirms every
action. The agent reasons; it does not act on its own. This is where trust starts.

**`02-freshdesk-integration.html` — live data.**
The same operator workflow, but showing the shape of a real Freshdesk connection:
connect, sync tickets in, and post replies / notes / status changes back, with a
visible API-call log. The agent also re-prioritises tickets the requester
mis-rated (e.g. a "Low" that is really a P1 security incident). The integration is
simulated by a mock Freshdesk API.

**`03-self-diagnosis.html` — Rung 1: the agent gathers its own evidence.**
Instead of asking the requester for missing detail, the agent runs **read-only**
diagnostic checks itself (VM power state, service status, service-account status,
cert expiry, recent NSG changes, monitoring console history) and concludes a root cause
from the evidence. Diagnosis becomes autonomous because it is read-only and safe;
**actions still require human sign-off.** The security ticket is deliberately *not*
investigated — the hard limit forbids the agent from probing a possible incident.

**`04-supervision-dashboard.html` — Rung 3: conditional autonomy.**
The human stops clicking every ticket and becomes a supervisor. An **autonomy
policy** lets you choose which classes the agent may handle on its own; a
**confidence threshold** sends low-confidence cases to you regardless. Tickets
split into two lanes — *auto-handled* (done, here for QA) and *needs you*
(exceptions). **Production and security tiers are locked to human review and cannot
be set to auto.** Flip a policy toggle or drag the threshold and watch the split
re-sort live.

## The idea

Agency increases left to right; the guardrail increases with it. The maturity of
the design is not how much the agent does autonomously — it is knowing exactly
where autonomy stops. Read-only diagnosis and the safe, reversible action classes
can be aggressive; anything that can break production, or any security incident,
stays human. That contrast is the point of the demo.

Not built here (sketched only): **Rung 2** (the agent walking a runbook as a live
loop) and **Rung 4** (proactive monitoring — the agent watching cert expiry, disk
trends and account expiry, and raising its own preventive tickets before failures
happen).
