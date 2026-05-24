# RUNBOOK — Worker Server Offline / auto-login service Failure

**Use when:** a ticket reports a worker server is offline, won't connect, or
isn't logging itself in for unattended work.

**Goal:** locate which link in the chain broke, then resolve (if low-risk) or
escalate (if it touches production).

---

## Pre-flight: get these facts first

If the ticket doesn't already contain them, ask (see follow-up template):
- Which server / VM? (name)
- Which environment? (Prod / UAT / Dev)
- When did it last work? Anything change around then?
- Is one server affected or several?

If several servers across the estate are affected, this is likely an app
server or connectivity problem, not an auto-login service problem — switch to
`RUNBOOK-database-connectivity.md`.

---

## Step 1 — Is the VM actually running?

Check the VM power state in Azure.

- **Deallocated / Stopped** → This is an Azure issue, not platform.
  - Check whether an auto-shutdown schedule deallocated it (see
    `shared/knowledge-base/azure-hosting-generic.md`).
  - Starting the VM is an action on a production server → **flag for human
    approval** before recommending it as done. Recommend starting it, and
    recommend reviewing whether the auto-shutdown schedule should apply to this
    VM at all.
  - **Stop here** once the VM is started and the server reconnects.
- **Running** → continue to Step 2.

## Step 2 — Is the OS healthy and reachable?

Can the VM be reached (RDP / management tooling)?

- **Not reachable** → VM is running but the OS may be hung.
  - A reboot may be required. A production reboot is an **approval step** —
    recommend it, do not present it as done.
  - After any reboot, the server must get back to a logged-in state — that
    is Step 3.
- **Reachable** → continue to Step 3.

## Step 3 — Is the Windows session logged in?

The worker server needs a logged-in Windows session to run most scheduled jobs.

- Check whether the server is at a logged-in desktop or stuck at a lock /
  login / "updates" screen.
- **Stuck at login screen** → the auto-login service didn't complete the login.
  Continue to Step 4.
- **Logged in** → the session is fine; the fault is connectivity or the
  job-runner service. Skip to Step 6.

## Step 4 — Is the auto-login service healthy?

- Is the auto-login service Windows service running, and set to start automatically?
  - **Not running** → starting the service is a low-risk fix on the server;
    recommend it and recommend setting startup to automatic if it wasn't.
  - **Running** → continue to Step 5.

## Step 5 — Service account check

Unattended login uses a service account. This is the most common real cause.

- Is the service account **locked out**? → unlocking is owned by the identity
  team (see the estate profile for the identity team) → escalate or request unlock.
- Has the account **password expired**, or was it changed by policy without
  updating the stored platform credential? → the stored credential must be
  updated. Recommend this; updating production credentials should follow
  change management.
- Was there a recent **GPO / password-policy change**? → note it as the likely
  root cause and recommend an exemption or a managed service account so it
  doesn't recur.

Most "server won't log in overnight" tickets resolve here. Always add a
prevention note: an alert on service-account expiry would catch this earlier.

## Step 6 — Connectivity and the job-runner service

If the session is logged in but the server still shows offline:

- Is the platform **job-runner service** running on the VM? If not, starting it
  is a low-risk fix — recommend it.
- Can the server **reach the app server**? If not → switch to
  `RUNBOOK-database-connectivity.md` (it covers the connectivity chain).
- Is there a **recent NSG / DNS / certificate** change? A recent infra change
  is a strong suspect — note it and loop in the infrastructure team.

---

## Resolve or escalate

- **Resolved within remit** (service started, startup mode corrected): write
  it up with `templates/ticket-response.md`. Include the root cause and a
  prevention note.
- **Needs production action** (VM start, reboot, credential change): write it
  up with `templates/escalation.md`, stating exactly what action you recommend,
  why, and the risk if it isn't done.
- **Identity / infra owned** (account unlock, NSG change): escalate to the
  owning team named in the knowledge base.

## Close-out

Record: which link in the chain broke, what fixed it (or what you recommended),
and whether this is a recurring pattern worth a new entry in
`shared/knowledge-base/common-issues.md`.
