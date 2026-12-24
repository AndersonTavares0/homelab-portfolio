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

## Evidence and limits

Records from September and October 2026 describe a successful manual collection, a corrected heartbeat path, and a dashboard query correction. The check to extend this evidence would observe actual receipt at the monitor and verify that the display marks retained measurements stale during a simulated source failure. The historical checks leave long-term delivery rates open.

**Lesson.** A scheduled job and its consumer each need a way to report what happened.
