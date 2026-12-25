# Operations and recovery

These are practices illustrated by the homelab's case studies. The evidence describes individual project checks, including the boundaries of what each check established.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Automation](automation.md)

## What the records support

| Question | Practice | Example |
| --- | --- | --- |
| What does the change affect? | Define the scope and inspect or simulate independently of the apply step. | [Automation](projects/automation.md) |
| Did the change work at the consumer? | Check the observed result separately from a successful local process. | [Observability](projects/observability.md) |
| Can the system recover after interruption? | Establish a known state and verify cleanup before another workload starts. | [GPU Lab](projects/gpu-lab.md) |
| Do failures expose sensitive data? | Exercise the error path with synthetic values before trusting the integration. | [Alert delivery](projects/alert-delivery.md) |

See the [evidence guide](evidence.md) for the checks behind these cases and examples of what would require further validation.

A runbook for a change should record its target, expected behavior, validation and recovery steps. The public cases focus on the reasoning and evidence behind those steps.
