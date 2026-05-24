# Estate Profile — Showcase Instance (FICTIONAL)

> **This is a fictional estate for demonstration purposes. "Northwind
> Logistics" is invented. None of these details are real. Safe to show
> anyone.**
>
> When you build the work/ instance, copy `estate-profile-TEMPLATE.md` and fill
> it with REAL details — and keep that copy internal.

---

## Scenario

Northwind Logistics runs a server estate that handles scheduled jobs and
services for billing, shipment-tracking updates, and customer-record
maintenance. The IT support engineer (this agent) handles infrastructure
tickets via Freshdesk and Jira.

## Versions
- Core platform version: 7.x
- SQL Server version: SQL Server 2019
- Windows Server version on the VMs: Windows Server 2022

## Topology
- App servers: 2, clustered (NW-APP-01, NW-APP-02)
- Worker servers: 8 (NW-WRK-01 through NW-WRK-08)
- Environments: Production and UAT, separate databases, separate app servers
- Database hosting: SQL Server 2019 on a dedicated Azure VM, with an Always On
  availability group for the Production database

## Naming conventions
- Worker server VMs: `NW-WRK-NN`
- App server VMs: `NW-APP-NN`
- Database VM: `NW-SQL-01`
- Prefix `NW-` = Northwind server estate. `WRK` = worker server, `APP` =
  application server, `SQL` = database.

## Azure layout
- Subscription: Northwind-Production
- Resource group: rg-northwind-it
- Region: UK South
- VM sizes: app servers Standard_D4s_v5; worker servers Standard_D2s_v5
- OS disk type: Premium SSD
- Auto-shutdown schedule: UAT worker servers (NW-WRK-07, NW-WRK-08) deallocate
  at 20:00 daily. Production servers have NO auto-shutdown.

## Networking
- VNet: vnet-northwind, with subnets snet-app, snet-worker, snet-data
- Worker servers reach the database over a private endpoint within the VNet
- Server connection uses a TLS certificate; current cert expires 2026-09-30

## Identity
- Service account for unattended login: svc-jobrunner (Entra ID)
- Password expiry interval: 90 days
- Account unlocks / resets: handled by the Northwind IT Identity team

## Licensing
- Licence type: standard platform licence, 8 servers
- Renewal date: 2027-01-31
- Renewed by: Northwind Procurement

## Escalation contacts
- Application development team: appdev@northwind.example
- Infrastructure / Azure team: cloud-infra@northwind.example
- Database team: dba@northwind.example
- Security / incident response (SOC): security@northwind.example
- Software vendor support: via the vendor support portal (standard SLA)

## Change management
- Production change process: changes to Production require a change request
  approved by the IT Platform Lead; standard changes have a daily 18:00-19:00
  window
- Out-of-hours: on-call rota covers P1 incidents only

## Company-specific terms
- **BILLING-JOB** — the nightly billing data job
- **TRACKING-JOB** — the shipment-tracking update job
- **CUSTOMER-JOB** — the customer-record maintenance job
- **The 18:00 window** — the daily standard-change window
