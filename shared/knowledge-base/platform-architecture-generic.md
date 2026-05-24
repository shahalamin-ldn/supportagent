# Knowledge Base — Platform Architecture (Generic)

> Generic platform knowledge — true for any server estate. Safe to share.
> Estate-specific details live in each instance's estate-profile.md, NOT here.

---

## Platform components

- **Admin console** — the desktop app engineers use to configure the
  environment, set up jobs, and run sessions manually.
- **Application server** — the central service. Brokers connections, handles
  scheduling, encryption, and database access. If this is down, the estate is
  effectively down.
- **Worker server** — a machine that runs scheduled jobs. Typically an
  auto-login service plus a job-runner service on a VM.
- **Auto-login service** — a Windows service that lets a worker server log
  itself into a Windows session unattended, so jobs run with no human at the
  console.
- **Job-runner service** — the service on a worker server that actually
  executes a scheduled job once the Windows session is up.
- **Database** — SQL Server database holding job definitions, work queues,
  session logs, the audit trail, and configuration. The single source of truth.
- **Monitoring console** — the operational view for starting, stopping,
  scheduling, and monitoring sessions.

## How a job runs (the happy path)

1. The scheduler (on the application server) triggers, or a human starts a session.
2. The application server tells a worker server to start a session for a job.
3. If a logged-in Windows session is needed, the auto-login service logs the server in.
4. The job-runner service executes the job, reading/writing work-queue items in the DB.
5. Session logs are written back to the database.
6. The monitoring console reflects status; the session ends, the server frees up.

A support ticket is usually a break somewhere in this chain. Locating which
link broke is most of the diagnosis.

## Glossary

- **Session** — one execution of a job on a worker server.
- **Work queue** — a database-backed list of items for jobs to work
  through; supports retries and locking.
- **Pending / Locked / Completed / Exception** — work-queue item states.
- **Worker server** — the machine that runs scheduled jobs (also called a job server).
- **Pool** — a group of worker servers that share work.
