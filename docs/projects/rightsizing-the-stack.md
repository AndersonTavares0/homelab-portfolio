# Rightsizing the stack

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [Operations](../operations.md)

## Problem

Running a full enterprise-style stack on a single standalone host creates a steady tax on memory, disk, and maintenance time. Persistent web UIs, embedded databases, general-purpose workflow engines, and rarely used applications compete for the same finite resources as core services and shared GPU workloads.

## Audit criteria

Before replacing or retiring any component, each service was evaluated against three questions:

- **Real operational value:** Is the tool actively used to prevent, detect, or resolve issues, or is it mostly idle?
- **Resource overhead:** How much memory, disk, and background I/O does it consume relative to the signal or capability it provides?
- **Preserved boundaries:** Can a smaller primitive keep the same alerting, centralized logging, and reviewable write boundaries?

## Before and after

| Before | After | Trade-off |
| --- | --- | --- |
| `Grafana` | `Alertmanager` + `Loki Ruler` + `Glance` | Kept `Prometheus` and `Loki` as the core metrics and logs engines while removing heavy UI and database overhead. Preserves alert routing and a lightweight operational overview, at the cost of rich interactive dashboard panels. |
| `Grafana Alloy` | `Fluent Bit` | Replaced a Go-based multi-signal collector with a lightweight C-based log shipper across nodes. Cuts per-node memory and disk footprint to a small fraction, while giving up unified multi-signal pipelines in one agent. |
| `Semaphore` | `Ansible` + `systemd timers` | Kept versioned playbooks and explicit inspect/simulate/apply boundaries without maintaining a persistent web UI and backend database. Shifts execution history from a browser UI to standard service journals and CLI output. |
| `n8n` | Dedicated lightweight `Python` bots and relays | Replaced a general-purpose Node workflow engine with small, focused scripts for chat ops, diagnostics, and feed/alert relays. Removes visual workflow editing in exchange for auditable code and a fraction of the memory footprint. |
| `CrowdSec` and unused apps (`Draw.io`, `SearXNG`, on-demand sandbox) | Retired | Relies on host/guest firewalling and centralized logs instead of an unused threat-detection daemon, and frees storage and maintenance effort from apps that saw little real use. Re-enabling any retired tool requires reprovisioning it on demand. |

## Why Fluent Bit replaced Grafana Alloy

Log collection runs on every monitored guest, so per-node overhead compounds quickly on a constrained host. `Grafana Alloy` is capable, but its Go runtime and multi-signal architecture carried a noticeably larger memory and disk footprint than needed when guests only shipped local journals to `Loki`.

`Fluent Bit` was selected as the replacement for four reasons:

- **Minimal footprint:** As a C-based shipper, it runs with a small fraction of the memory footprint and a fraction of the binary/package size compared to Alloy, keeping per-node observability overhead in the single-digit percent range.
- **Native compatibility:** It reads directly from `systemd` journals (`journald`) and ships natively to `Loki` without an intermediate aggregator or format adapter.
- **Simpler configuration:** Flat, declarative input/output sections make the agent easier to audit, template, and keep consistent across guests.
- **Narrow scope:** Limiting the node agent strictly to log shipping keeps failure modes isolated from metrics scraping and alert evaluation.

## Impact

Across the host, the consolidation delivered a multi-gigabyte disk reduction by clearing retired container images, workflow databases, UI state, and unused sandbox guests, alongside a substantial drop in baseline memory usage. Operational maintenance also shrank: fewer persistent web UIs and embedded databases need upgrades, backups, and health checks, while `Prometheus`, `Loki`, `Alertmanager`, `Loki Ruler`, `Uptime Kuma`, and `Pulse` continue covering metrics, logs, alerts, and availability.

## Evidence and limits

Each replacement was validated in sequence by confirming that `Prometheus` scrapes, `Fluent Bit` log ingestion into `Loki`, `Alertmanager` and `Loki Ruler` alert delivery, and scheduled `Ansible` checks remained operational after the previous tool was retired.

The main trade-off is interactive ergonomics: removing `Grafana` and `Semaphore` shifts ad-hoc inspection from browser dashboards to direct PromQL/LogQL queries, `Glance`, and CLI logs. Whether that balance holds during a complex multi-service incident requires ongoing observation.

**Lesson.** Keep the core engines that provide real signal and safety, and replace heavy surrounding UIs with the smallest primitive that preserves the boundary.
