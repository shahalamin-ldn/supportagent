# Estate Profile — [INSTANCE NAME]

> This file holds the estate-specific knowledge the agent reasons from.
> The generic platform / Azure knowledge lives in `shared/knowledge-base/`.
> This file is the ONLY place company-specific detail belongs.
>
> **work/ copy:** real details. Stays internal. Never shared.
> **showcase/ copy:** fictional details only. Safe to demo. No real data.

Replace every `[FILL IN]`.

---

## Versions
- core platform version: `[FILL IN]`
- SQL Server version: `[FILL IN]`
- Windows Server version on the VMs: `[FILL IN]`

## Topology
- App servers: `[FILL IN]` (single / clustered?)
- Worker servers: `[FILL IN]` (how many)
- Environments: `[FILL IN]` (Prod / UAT / Dev — separate DBs? separate app
  servers?)
- Database hosting: `[FILL IN]` (Azure SQL Managed Instance? SQL Server on a
  VM? Always On availability group?)

## Naming conventions
- Worker server VM naming: `[FILL IN]`
- App server VM naming: `[FILL IN]`
- (So the agent can tell which component a ticket refers to.)

## Azure layout
- Subscription: `[FILL IN]`
- Resource group(s): `[FILL IN]`
- Region(s): `[FILL IN]`
- VM sizes (app server / worker server): `[FILL IN]`
- OS disk type: `[FILL IN]`
- Auto-shutdown schedule (which VMs, what time): `[FILL IN]`

## Networking
- VNet / subnet layout: `[FILL IN]`
- How servers reach the database: `[FILL IN]`
- Certificates in play and expiry dates: `[FILL IN]`

## Identity
- Service account(s) for unattended login: `[FILL IN]`
- AD or Entra ID; password expiry interval: `[FILL IN]`
- Who unlocks / resets those accounts: `[FILL IN]`

## Licensing
- Licence type and renewal date: `[FILL IN]`
- Who renews it: `[FILL IN]`

## Escalation contacts
- Application development team: `[FILL IN]`
- Infrastructure / Azure team: `[FILL IN]`
- Database team: `[FILL IN]`
- Security / incident response (SOC): `[FILL IN]`
- vendor support: `[FILL IN]`

## Change management
- Production change process: `[FILL IN]`
- Out-of-hours / on-call arrangement: `[FILL IN]`

## Company-specific terms
- `[FILL IN]` — job names, codenames, or terms the agent will see in
  tickets but wouldn't otherwise understand.
