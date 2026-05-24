# Knowledge Base — Azure Hosting (Generic)

> Generic Azure-hosting knowledge for a server estate. Safe to share.
> Estate-specific Azure details live in each instance's estate-profile.md.

---

## Why Azure hosting matters for support

platform runs on the VMs as it would on-premises, but many tickets are really
*Azure* problems wearing a platform costume:

- A server "offline" may be a VM deallocated by an Azure maintenance event or
  an auto-shutdown policy.
- "Job suddenly slow" may be VM throttling, a noisy neighbour, or a disk
  hitting its IOPS cap.
- "Can't connect to the app server" may be an NSG rule change, a private DNS
  issue, or an expired certificate — not platform.

Always ask: *is this a platform fault, or an Azure fault surfacing through
platform?* That question alone resolves a lot of tickets.

## The Azure layer — things to know

- **VM power states:** Running; Stopped (still allocated, still billed); Stopped
  (deallocated, not billed, releases the VM). A deallocated VM runs nothing.
  Auto-shutdown schedules deallocate VMs — a frequent "server offline
  overnight" cause.
- **Maintenance / reboots:** Azure can reboot VMs for host maintenance. After an
  unplanned reboot, auto-login service must bring the server back to a logged-in
  state — if it doesn't, that's an auto-login service issue.
- **Networking:** App server <-> worker server <-> database depend on NSG rules,
  routing, and DNS. A recent infra change is a prime suspect for sudden
  connectivity loss.
- **Disks:** An OS disk filling up (logs, temp files) can stall the worker server.
  Disk performance tiers cap IOPS/throughput — relevant for "slow" reports.
- **Identity:** Service accounts used for unattended login may be AD or Entra
  ID. A password expiry or locked account stops unattended logins cold.

## Triage heuristic — server "down" or "offline"

Check in this order:

1. **Is the VM running?** Deallocated VM = Azure problem, not platform.
2. **Is the OS reachable?** Running-but-stuck may need a reboot (an approval
   step).
3. **Is auto-login service running and the session logged in?** If not → auto-login service
   runbook.
4. **Can the worker server reach the app server and database?** If not →
   connectivity runbook.
5. **Only then** treat it as a platform application fault.

Most "platform is broken" tickets resolve at step 1, 2, or 3.
