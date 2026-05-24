# RUNBOOK — VM Performance / Job Running Slow

**Use when:** a job that normally runs fine is now slow, timing out, or
intermittently failing — and nobody changed the job logic.

**Goal:** determine whether the cause is the VM, the platform, or the target
application — then resolve or route accordingly.

---

## Pre-flight

- Which job and which server/VM?
- Normal duration vs current duration? ("Slow" needs a number to be useful.)
- Started suddenly, or degraded gradually? (Sudden → an event. Gradual →
  capacity drift.)
- Affecting one job, or everything on that server?

If everything on the server is slow → it's the VM (Steps 1-3). If only one
job is slow → also consider the target application (Step 4).

---

## Step 1 — CPU and memory

Check the VM's CPU and memory metrics over the affected period.

- **CPU near 100%** → the VM is undersized, or something else ran concurrently.
  Check what else was scheduled on that server at the same time.
- **Memory exhausted** → same logic. Worker servers are usually sized for
  one session at a time; concurrent sessions can starve each other.
- If pressure is clear and recurring → recommend resizing the VM or rebalancing
  the schedule. Resizing is change-managed → recommend, don't do.

## Step 2 — Disk space

- Is the OS disk near full? Logs, temp files, and Windows updates fill disks
  over time; a nearly-full disk degrades or stalls the server.
- If full → identify what's consuming it. Clearing genuine temp/log bloat is
  low-risk; anything else is an approval step.
- **Prevention:** if the disk fills on a cycle, recommend an alert and a
  cleanup task. A recurring "disk full" ticket means prevention was never put
  in.

## Step 3 — Disk performance (IOPS / throughput)

Often missed. A disk can have free *space* but still be the bottleneck.

- Check the disk's performance tier in the estate profile. Each tier caps IOPS
  and throughput.
- If the workload is disk-heavy and metrics show the disk hitting its cap → the
  disk tier is too low for the workload. Recommend a higher tier (change-managed).

## Step 4 — The target application

If only one job is slow and the VM looks healthy, the bottleneck may be the
application the job drives (a website, an ERP, a mainframe).

- This is **out of platform remit** — the agent does not fix the target app.
- But identifying it *is* the agent's job: state clearly that the platform is
  healthy and the slowness originates in the target application, and route to
  the application development team or the owner of that application.
- A precise "not us, and here's why" is a genuine resolution — it stops the
  ticket bouncing.

## Step 5 — Concurrency and scheduling

- Did two jobs get scheduled onto the same server at once?
- Was a new job recently added to a pool, increasing contention?
- If so → recommend rebalancing the schedule. Note it as the root cause.

---

## Resolve or escalate

- **Within remit** (clear genuine temp/log bloat): write up with
  `templates/ticket-response.md`, include a prevention note.
- **Change-managed** (VM resize, disk tier change, schedule rebalance):
  recommend via `templates/escalation.md` with the supporting metrics.
- **Target application** (out of remit): route to the owning team with a clear
  "platform is healthy" statement.

## Close-out

Record: root cause (VM / disk / target app / concurrency), action taken or
recommended, and a prevention note. Most performance tickets recur unless the
underlying capacity or scheduling issue is addressed — say so.
