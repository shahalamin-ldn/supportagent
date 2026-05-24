# Knowledge Base — Common Issues Catalogue

> A catalogue of recurring ticket types, what usually causes them, and where to
> go next. Add a new entry every time a ticket reveals a pattern not listed
> here — this file should grow every week for the first few months.

For each issue: **Symptom → Likely causes → First checks → Runbook**.

---

## 1. Worker server shows offline / won't connect

**Symptom:** A server appears offline in monitoring console; a scheduled job
didn't run.

**Likely causes:**
- VM deallocated (auto-shutdown schedule, Azure maintenance).
- VM running but Windows session not logged in (auto-login service issue).
- Network path to app server broken (NSG / DNS / cert).
- job-runner service stopped.

**First checks:** VM power state in Azure → OS reachable → auto-login service
state → can server reach app server.

**Runbook:** `RUNBOOK-worker-offline.md`

---

## 2. auto-login service not logging the server in

**Symptom:** VM is running, but the server never reaches a usable
logged-in state; unattended jobs can't start.

**Likely causes:**
- Service account password expired or account locked.
- auto-login service not running / not set to auto-start.
- Auto-login configuration changed or wrong credentials stored.
- A pending Windows update or restart screen blocking the session.

**First checks:** Service account status in AD/Entra → auto-login service
state → recent password-policy or GPO changes.

**Runbook:** `RUNBOOK-worker-offline.md`

---

## 3. Cannot connect to Application Server

**Symptom:** admin console or servers can't reach the app server;
estate-wide impact.

**Likely causes:**
- App server VM down or the server service stopped.
- Connectivity / NSG / DNS change.
- Certificate expiry on the server connection.
- Database unreachable from the app server (app server depends on the DB).

**First checks:** App server VM state → application server service → DB
reachability from the app server → certificate expiry dates.

**Runbook:** `RUNBOOK-database-connectivity.md` (covers the connectivity chain)

---

## 4. Database connectivity / performance

**Symptom:** Slow logins, timeouts, sessions failing to write logs, Control
Room sluggish.

**Likely causes:**
- Database server under load or undersized.
- Network latency between app server / servers and the database.
- Database maintenance not running (large unmanaged session-log tables).
- Connection limit reached.

**First checks:** DB server health/metrics → network latency → size of
session-log and audit tables → recent change on the DB tier.

**Runbook:** `RUNBOOK-database-connectivity.md`

---

## 5. VM performance — job slow or timing out

**Symptom:** A job that normally completes in X now takes much longer or
times out; no logic changed.

**Likely causes:**
- VM CPU / memory pressure.
- OS disk full or disk IOPS/throughput capped.
- Another job competing for the same server.
- A target application the job drives is itself slow (out of remit, but
  worth identifying).

**First checks:** VM CPU/memory metrics → disk free space → disk performance
tier → what else ran on that server at the same time.

**Runbook:** `RUNBOOK-vm-performance.md`

---

## 6. Scheduler not firing

**Symptom:** Scheduled jobs don't start at their scheduled time.

**Likely causes:**
- App server service stopped (the scheduler lives there).
- Schedule disabled, or its time zone / timing misconfigured.
- No available server in the pool the schedule targets.
- A blocking earlier task in the schedule chain.

**First checks:** App server service state → schedule enabled + timing →
server availability in the target pool.

**Runbook:** *(none yet — candidate for you to write; see runbook template
pattern in the existing runbooks)*

---

## 7. Licensing

**Symptom:** Warnings about licence expiry, or sessions blocked by licensing.

**Likely causes:**
- Licence approaching or past expiry.
- Worker count exceeds licensed capacity.

**First checks:** Licence expiry date → licensed vs actual server count.

**Action:** Licensing is almost always an **escalation** (procurement /
vendor), not a self-service fix. Use the escalation template.

---

## 8. Work queue items stuck

**Symptom:** Items sit in Locked or Pending and never complete.

**Likely causes:**
- A session crashed mid-item, leaving the item locked.
- No server picking the queue up.
- The job itself has a defect (→ route to application development team).

**First checks:** Item state and lock timestamp → is any server working the
queue → is this a platform fault or a job-logic fault.

**Note:** If the root cause is the *job logic*, this is out of platform
remit — classify it and route to the development team rather than resolving it.

---

## Add new entries below this line

When a ticket reveals a pattern not above, add it here in the same format.
This is the single highest-value habit for making the agent better.
