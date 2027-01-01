# Making telemetry failures visible

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [Operations](../operations.md)

## Problem

A scheduled collector could finish successfully while a separate monitor never received its heartbeat. A dashboard could also retain a good value after the source stopped responding.

## What changed

I tracked the last known value, when it was observed, and whether the monitor received a heartbeat as separate signals. Failures can then stay visible without erasing a useful previous measurement.

| Question | Signal |
| --- | --- |
| What did the source last report? | Last good value |
| Is that observation recent? | Timestamp and freshness |
| Did the monitor hear from the job? | Heartbeat receipt |

An operator has more signals to interpret, but a stale reading or missed heartbeat now has a visible meaning of its own.

## Example readings

These synthetic readings illustrate how an operator can interpret the signals together.

| Scenario | Last good value | Sample age | Heartbeat | Operator readout |
| --- | --- | --- | --- | --- |
| Recent value and heartbeat | Available | Recent | Received | The sample is recent and the monitor recorded receipt. Service health requires a separate check. |
| Stale value and heartbeat | Available | Stale | Received | The monitor heard from the job. The cause of the stale sample still needs investigation. |
| Recent value without heartbeat | Available | Recent | Missing | The sample is recent. Receipt is unconfirmed. |
| Heartbeat before first sample | Unavailable | Unknown | Received | The monitor recorded receipt. There is no sample to assess. |

## Operating the Prometheus, Loki, Alloy, and Grafana stack

In practice, the observability pipeline separated collection, storage, alerting, and visualization into distinct layers:

- **Metrics and PromQL alerts (`Prometheus`):** Scraped host, guest, and service exporters on a regular cadence and evaluated PromQL alerting rules covering host health, guest availability, backup freshness, and disk utilization.
- **Centralized logs (`Loki`):** Aggregated service and system journals into a single store queryable with LogQL, making it possible to correlate controller, container, and kernel events by timestamp across guests.
- **Node log shipping (`Grafana Alloy`):** Deployed across guests to collect local `systemd` journals and forward structured log streams to `Loki`.
- **Provisioned dashboards and rules (`Grafana`):** Dashboards, datasources, and alert rules were provisioned as YAML code rather than clicked together manually, keeping configuration reviewable and reproducible.

## How the stack evolved

After auditing resource cost against day-to-day operational value on a single constrained host, the core engines—`Prometheus` for metrics and `Loki` for logs—remained in place, while the heavier surrounding layers were simplified:

- **`Alertmanager` + `Loki Ruler`** replaced `Grafana` alerting, removing the persistent UI and database overhead while preserving alert evaluation, routing, and `Glance` for a lightweight operational overview.
- **`Fluent Bit`** replaced `Grafana Alloy` as the per-node log shipper, cutting memory and disk footprint to a small fraction while keeping native `journald` collection and `Loki` delivery.

See [Rightsizing the stack](rightsizing-the-stack.md) for the full comparison and trade-offs.

## Evidence and limits

Records from September and October 2026 describe a successful manual collection, a corrected heartbeat path, and a dashboard query correction. The check to extend this evidence would observe actual receipt at the monitor and verify that the display marks retained measurements stale during a simulated source failure. The historical checks leave long-term delivery rates open.

**Lesson.** A scheduled job and its consumer each need a way to report what happened.
