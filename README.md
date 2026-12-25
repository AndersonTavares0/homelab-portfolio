# Homelab engineering portfolio

**What proves that an infrastructure change worked?**

I'm Anderson Tavares, a Software Engineering and Data Science student. I use this lab to explore what happens when an operation is interrupted, a measurement goes stale, or an integration loses a dependency.

[Case studies](#selected-engineering-work) · [Evidence guide](docs/evidence.md) · [Architecture](docs/architecture.md) · [GitHub profile](https://github.com/AndersonTavares0)

## Selected engineering work

### Making a safe change

- [Automation with a review boundary](docs/projects/automation.md) separates inspecting a system, previewing an update, and applying a change.
- [Sharing a GPU safely](docs/projects/gpu-lab.md) examines how a shared resource can change hands after an interruption.

### Verifying what people receive

- [Making telemetry failures visible](docs/projects/observability.md) shows why a recent measurement and a received heartbeat answer different questions.
- [Safer alert delivery](docs/projects/alert-delivery.md) examines what a notification relay reveals on a test delivery and one simulated failure.
- [Decoupling feed delivery from inference](docs/projects/rss-relay.md) studies what a feed relay gains and gives up when delivery and enrichment are independent.

<a name="how-the-lab-is-organized"></a>

## Choosing evidence

I start with the behavior I need to see after making a change. That determines whether a check needs to observe the local operation, its consumer, or recovery after interruption.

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

The [evidence guide](docs/evidence.md) compares the recorded checks across the five projects and what each leaves open.

## Technology stack

| Area | Tools and techniques explored |
| --- | --- |
| Platform | Proxmox VE, Linux, virtual machines, and containers. |
| Container workloads | Podman, Linux service supervision, and Docker experiments. |
| Automation | Ansible playbooks and Semaphore for launching jobs. |
| Observability | Grafana dashboards, Loki logs, and Uptime Kuma checks. |
| Local compute | Model inference and interactive GPU workloads. |

See [infrastructure](docs/infrastructure.md) and [service roles](docs/services.md) for context on how these tools appear in the project notes.

## Documentation

- [Architecture](docs/architecture.md) maps the responsibilities shown in the case studies.
- [Automation](docs/automation.md) and [operations](docs/operations.md) describe how to review changes and validate recovery.
- [GPU lifecycle](docs/experiments/gpu-lab.md) shows the resource handoff and recovery states.

Original text and diagrams are licensed under [CC BY 4.0](CONTENT-LICENSE.md). See [Contributing](CONTRIBUTING.md) for the publication review process.
