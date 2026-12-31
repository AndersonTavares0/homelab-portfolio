# Automation

A repeatable operation should make its effect clear before it runs. The documented design distinguishes collecting facts, predicting a change, and applying a change.

[Portfolio home](../README.md) · [Operations](operations.md) · [Case study](projects/automation.md)

## Documented workflow

Versioned `Ansible` playbooks run on a schedule via `systemd timers` for read-only inspection and audit tasks, and manually for approved applies (earlier runs used `Semaphore` as a web runner before the stack was simplified; see [Rightsizing the stack](projects/rightsizing-the-stack.md)). The diagram generalizes how each kind of operation is reviewed.

```mermaid
flowchart TB
    accTitle: Reviewing Infrastructure Automation Runs
    accDescr: An inspection collects facts, a simulation forecasts impact, and an approved apply changes state and requires validation.
    request["Choose an operation"] --> kind{"What should it do?"}
    kind -->|"Inspect"| inspect["Collect facts"]
    kind -->|"Simulate"| simulation["Review predicted impact"]
    kind -->|"Apply"| approve["Confirm target and scope"]
    approve --> apply["Apply the change"]
    apply --> validate["Verify resulting behavior"]
```

## Decisions and lessons

- **Inspection** answers what exists or how it is configured.
- **Simulation** predicts impact and helps decide whether the change is worth applying.
- **Apply and validation** require a separate decision. Verify behavior after the operation and use the recorded recovery plan if the expected result is missing.

The historical check exercised inspection and simulation. The [case study](projects/automation.md#evidence-and-limits) records the result and the remaining questions.
