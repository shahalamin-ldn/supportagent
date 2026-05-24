# RUNBOOK — Database & Connectivity Chain

**Use when:** the app server is unreachable, the admin console can't
connect, multiple servers are offline at once, or there are database timeouts
/ slow logins. Essentially: anything that smells **estate-wide**.

**Goal:** isolate the broken link in the chain
`Client / Worker  ->  App Server  ->  Database`.

---

## Pre-flight

Confirm scope first — this changes everything:
- Is **one** server affected, or **several / all**? (One → use the server
  runbook instead.)
- Which environment?
- Is the **admin console** also unable to connect, or just servers?
- When did it last work? Any known change — a deployment, an infra change, a
  certificate, a maintenance window?

A whole-estate outage is at least P2, often P1. Classify accordingly and say so
early; the requester needs to know it's being treated seriously.

---

## Step 1 — Is the App Server up?

The app server is the hub. If it's down, everything downstream looks broken.

- **App server VM power state** in Azure — running?
  - Deallocated → Azure issue; starting it is a production action → **approval
    step**.
- **application server service** on the app server — running?
  - Stopped → starting it is the likely fix, but on a production app server
    treat it as an **approval / change-managed step**, not a silent action.
- If the app server is healthy → continue to Step 2.

## Step 2 — Can the App Server reach the Database?

The app server itself depends on the database. If the app server can't reach
the DB, the app server will fail even though *it* is running.

- Check connectivity from the app server to the database (host/port reachable).
- **Not reachable** → continue to Step 3 (database side).
- **Reachable** → the break is between clients/servers and the app server;
  skip to Step 4.

## Step 3 — Database health

- Is the **database server / instance** up and accepting connections?
  - Down → this is a database-team escalation. A production database is never a
    self-service restart. Escalate immediately with severity stated.
- Is the database **under load** (CPU, memory, blocking, connection limit
  reached)? → engage the database team; note metrics in the escalation.
- **Capacity drift:** very large session-log / audit tables can degrade
  performance over time. If maintenance/archiving isn't running, that's a root
  cause worth naming — recommend a maintenance plan.
- Any **recent change** to the database tier, networking, or a private
  endpoint? Recent change is the prime suspect.

Database actions are an **escalation**, not a fix the agent hands to the
requester. Recommend, don't do.

## Step 4 — Connectivity between clients/servers and the App Server

If the app server and database are both healthy but clients/servers still
can't connect, the break is in the network path.

- **NSG rules:** was a network security group rule changed recently? A blocked
  port stops the whole estate.
- **DNS:** can clients/servers resolve the app server name? A private DNS
  change can break name resolution silently.
- **Certificates:** the server connection may use a certificate. An expired
  certificate produces sudden, total, "nothing changed on our side" failure.
  Check expiry dates — this is a very common root cause and an easy one to miss.
- **Routing / peering:** for servers in a different subnet/VNet, check VNet
  peering and routes.

These are infrastructure-owned. Identify the likely cause precisely, then
escalate to the infrastructure team with specifics — a vague "network problem"
escalation wastes a cycle.

---

## Hypothesis ranking guide

Given a sudden estate-wide outage with no platform change, rank suspects:

1. **Certificate expiry** — if the failure is sudden, total, and timed to a
   date boundary.
2. **Recent infra change** — NSG, DNS, peering, a maintenance window.
3. **App server service stopped** — after a VM reboot/maintenance.
4. **Database unavailable or saturated.**
5. **platform application fault** — least likely if nothing in platform
   changed; consider last.

State your top hypothesis and the single check that confirms it before
recommending anything.

---

## Resolve or escalate

Almost everything in this runbook is an **escalation or an approval step** —
app server, database, and networking are production-critical and frequently
owned by other teams. The agent's value here is **fast, precise isolation**:
naming the broken link and the owning team so the right people act immediately.

Write up with `templates/escalation.md`. State: severity, scope, the link you
isolated, supporting evidence, the recommended action, and who owns it.

## Close-out

Record root cause and — importantly — a prevention note. Estate-wide outages
usually have a preventable cause: an unmonitored certificate, no alert on the
app server service, no database maintenance plan. Naming the prevention is half
the value of the ticket.
