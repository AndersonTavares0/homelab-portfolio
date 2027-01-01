# Homelab engineering portfolio

**A personal infrastructure lab for testing changes, failures, and recovery.**

I'm Anderson Tavares, a Software Engineering and Data Science student. These six case studies show how I review infrastructure changes, rightsize a constrained stack, share compute safely, and check that signals reach the people who need them.

[Explore the cases](#selected-engineering-work) · [Compare the evidence](docs/evidence.md) · [See the architecture notes](docs/architecture.md) · [GitHub profile](https://github.com/AndersonTavares0)

## Project map

```mermaid
flowchart TB
    accTitle: Homelab Portfolio Project Map
    accDescr: The six case studies group into changing infrastructure, handing off compute, and verifying signals and delivery. The connections show reading paths through the portfolio.
    lab["Homelab engineering"]
    lab --- change["Change infrastructure"]
    lab --- compute["Hand off compute"]
    lab --- signals["Verify signals and delivery"]
    change --- automation["Review an update"]
    change --- rightsizing["Rightsize the stack"]
    compute --- gpu["Share one GPU"]
    signals --- telemetry["Read stale telemetry"]
    signals --- alerts["Send a safe alert"]
    signals --- feeds["Deliver a feed digest"]

    classDef root fill:#123047,stroke:#2b7796,stroke-width:2px,color:#ffffff
    classDef area fill:#cff4f2,stroke:#28817d,color:#0e383a
    classDef caseStudy fill:#edf2ff,stroke:#6384bf,color:#172d55
    class lab root
    class change,compute,signals area
    class automation,rightsizing,gpu,telemetry,alerts,feeds caseStudy
```

## Selected engineering work

**Start here:** [Sharing a GPU safely](docs/projects/gpu-lab.md) for a recovery decision, or [Making telemetry failures visible](docs/projects/observability.md) for a worked example of a signal that can mislead.

| Case study | Question it answers |
| --- | --- |
| [Automation with a review boundary](docs/projects/automation.md) | How can I preview an update before it changes a system? |
| [Rightsizing the stack](docs/projects/rightsizing-the-stack.md) | How do you cut resource overhead on a single host without losing observability or safety? |
| [Sharing a GPU safely](docs/projects/gpu-lab.md) | When is a shared resource safe to reassign after an interruption? |
| [Making telemetry failures visible](docs/projects/observability.md) | What can I infer when a sample is stale but a heartbeat still arrives? |
| [Safer alert delivery](docs/projects/alert-delivery.md) | What should a relay reveal when a notification fails? |
| [Decoupling feed delivery from inference](docs/projects/rss-relay.md) | What happens when delivery has no dependency on optional enrichment? |

<a name="how-the-lab-is-organized"></a>

## Reference architecture

This logical model maps the logical planes across a single standalone Proxmox VE host, keeping addresses, guest IDs, ports, hardware specs, and access rules out of public view. See the [architecture notes](docs/architecture.md#reference-architecture) for the plane summary and editable diagram source.

[![Homelab logical reference architecture across a single standalone Proxmox VE host.](docs/assets/reference-architecture.svg)](docs/architecture.md#reference-architecture)

## Choosing evidence

The cases distinguish a local operation finishing, a consumer receiving its result, and a workload recovering after an interruption. The [evidence guide](docs/evidence.md#choose-the-check) shows which check answers each question and what the historical tests established.

## Technology stack

A standalone Proxmox VE and Linux host underpins the lab. Workloads run in VMs, LXC containers, and rootless Podman. Access uses a Caddy internal HTTPS reverse proxy, local CA/DNS, and Tailscale Serve for private remote access. Automation and workflows rely on Ansible with `systemd timers`, dedicated lightweight Python bots and relays, and OpenBot with read-only MCP diagnostics; shared GPU inference runs behind a lifecycle controller and priority gateway in front of `llama-server` (`llama.cpp`). Observability combines Prometheus, Loki with Loki Ruler, Alertmanager, Fluent Bit, Glance, Uptime Kuma, and Pulse. See the [infrastructure notes](docs/infrastructure.md), [service roles](docs/services.md), and the [rightsizing case study](docs/projects/rightsizing-the-stack.md) for context on how the stack evolved.

## Documentation

- [Architecture](docs/architecture.md) for the [reference diagram](docs/architecture.md#reference-architecture), responsibilities, and boundaries in the cases.
- [Automation](docs/automation.md) and [operations](docs/operations.md) for verification and recovery practices.
- [GPU lifecycle](docs/experiments/gpu-lab.md) for the handoff and recovery states.

Original text and diagrams are licensed under [CC BY 4.0](CONTENT-LICENSE.md). See [Contributing](CONTRIBUTING.md) for publication review.
