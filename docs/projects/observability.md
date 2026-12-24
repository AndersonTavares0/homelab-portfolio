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
| Normal run | Available | Recent | Received | The value and the delivery path are current. |
| Source unavailable | Available | Stale | Received | The scheduled job can reach its monitor, but the retained value is old. |
| Heartbeat missing | Available | Recent | Missing | A recent value exists. The monitor did not confirm receipt from the job. |

## Evidence and limits

Records from September and October 2026 describe a successful manual collection, a corrected heartbeat path, and a dashboard query correction. Long-term delivery rates were outside those checks.

**Lesson.** A scheduled job and its consumer each need a way to report what happened.
