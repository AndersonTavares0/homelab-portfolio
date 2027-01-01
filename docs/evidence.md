# Evidence behind the case studies

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Operations](operations.md)

The same word, “success,” can refer to a local process finishing, a consumer receiving a result, or a system recovering after interruption. This guide identifies the observation behind each historical result and the question that remains open.

## Choose the check

```mermaid
flowchart TB
    accTitle: Choosing Evidence for a Change
    accDescr: Start with the intended outcome. Choose a check that observes local behavior, receipt by a consumer, or recovery after interruption.
    outcome["What must work?"] --> local["Local operation"]
    outcome --> delivery["Result reaches a consumer"]
    outcome --> recovery["Work resumes after interruption"]
    local --> readback["Observe the resulting state"]
    delivery --> receipt["Verify receipt"]
    recovery --> retry["Exercise cleanup and retry"]
```

## Results by case

| Case | Observation in the record | Separate check needed |
| --- | --- | --- |
| [Infrastructure automation](projects/automation.md#evidence-and-limits) | Fact collection and update simulation ran without reporting package changes or reboots. | Confirm the intended state after an apply, then exercise rollback. |
| [Rightsizing the stack](projects/rightsizing-the-stack.md#evidence-and-limits) | Sequential replacements verified that Prometheus scrapes, Fluent Bit log delivery to Loki, Alertmanager/Loki Ruler notifications, and scheduled Ansible checks continued working. | Observe whether CLI and PromQL/LogQL workflows remain ergonomic during a multi-service incident. |
| [Shared GPU](projects/gpu-lab.md#evidence-and-limits) | Recovery checks covered interruption, delayed release, and reacquisition. | Complete a normal workload after recovering and verify its result. |
| [Observability](projects/observability.md#evidence-and-limits) | A manual collection succeeded. The records also describe corrections to a heartbeat path and a dashboard query. | Repeat checks at the consumer to establish delivery and freshness over time. |
| [Alert delivery](projects/alert-delivery.md#evidence-and-limits) | A test notification and a simulated failure exercised two paths. | Verify receipt and review what each additional failure case exposes. |
| [Feed relay](projects/rss-relay.md#evidence-and-limits) | The relay compiled and processed empty input. | Send a populated test digest and compare it with the expected entries. |

## Example of progressively stronger checks

Consider an entirely synthetic recovery exercise. A storage probe finds an available destination. A separate check locates a completed copy. A restore exercise opens the recovered files and verifies their contents. Each step supports a different claim. To say the data is recoverable, the deciding observation is what the restored copy contains.

Apply the same rule to the portfolio's projects. Pick the point where the expected outcome is observable and include a failure case that could make earlier signals misleading.
