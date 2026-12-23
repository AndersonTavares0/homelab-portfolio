# Homelab · Engineering portfolio

**Infrastructure experiments in automation, observability, and local compute.**

I'm Anderson Tavares, a Software Engineering and Data Science student. I use this lab to check whether infrastructure changes work when a job fails or a service loses a dependency.

[Engineering projects](#selected-engineering-work) · [Architecture](docs/architecture.md) · [Operations](docs/operations.md) · [GitHub profile](https://github.com/AndersonTavares0)

## Selected engineering work

| Case study | Design decision | What the project checked |
| --- | --- | --- |
| [Sharing a GPU safely](docs/projects/gpu-lab.md) | Give one controller responsibility for assigning and reclaiming a shared resource. | Interrupted sessions, late release, and reacquisition. |
| [Automation with a review boundary](docs/projects/automation.md) | Run inspection, simulation, and changes through separate paths. | Facts and update previews without reported package changes. |
| [Making telemetry failures visible](docs/projects/observability.md) | Track sample age and monitor receipt independently of job success. | A successful collection and a corrected heartbeat path. |
| [Safer alert delivery](docs/projects/alert-delivery.md) | Keep destination credentials behind a relay that limits error details. | A test notification and a simulated delivery failure. |
| [Decoupling feed delivery from inference](docs/projects/rss-relay.md) | Keep forwarding independent of optional enrichment in one design iteration. | The empty-input path for that revision. |

Each case describes the trade-off and the limits of a historical check. The portfolio presents design evidence from specific revisions.

## How the lab is organized

The cases cover three kinds of engineering work. Each starts with a decision the design has to make.

```mermaid
flowchart TB
    accTitle: Three Homelab Practice Areas
    accDescr: Change management covers automation, runtime ownership covers shared compute, and operational evidence covers telemetry and integrations.
    lab["Homelab engineering"]
    lab --- changes["Change management<br/>Plan and review operations"]
    lab --- runtime["Runtime ownership<br/>Coordinate shared compute"]
    lab --- evidence["Operational evidence<br/>Check freshness and delivery"]
```

The [architecture guide](docs/architecture.md) shows how the pieces work together in each case.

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

- [Architecture](docs/architecture.md) for a conceptual map of the case studies.
- [Automation](docs/automation.md) and [operations](docs/operations.md) for review, validation, and recovery practices.
- [GPU Lab](docs/experiments/gpu-lab.md) for the resource lifecycle and recovery diagram.

Original text and diagrams are licensed under [CC BY 4.0](CONTENT-LICENSE.md).

See [Contributing](CONTRIBUTING.md) for case study updates and publication review.
