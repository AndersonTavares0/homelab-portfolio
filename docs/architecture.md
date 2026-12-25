# Architecture

The five cases operate at different boundaries. The diagrams show the responsibility of each component in a recorded design, using generic roles for services and execution paths.

[Portfolio home](../README.md) · [Infrastructure](infrastructure.md) · [Operations](operations.md)

## Reference architecture

This logical model shows the layers and responsibilities across the homelab using generic roles. It omits addresses, guest IDs, ports, hostnames, hardware models, versions, schedules, and access rules, and does not depict a physical inventory or live operational state.

![Homelab reference architecture organized into seven color-coded logical planes (Edge, Apps, AI, Data, Automation, Observability, Sandbox), showing LAN and Tailscale remote clients entering via Caddy reverse proxy, local CA and DNS, and a host firewall, connected to a standalone Proxmox VE platform with six logical pools and external notification and feed sources.](assets/reference-architecture.svg)

| Plane | Responsibility |
| --- | --- |
| **Edge** | LAN and private mesh VPN access, internal HTTPS reverse proxy, local CA/DNS, and host firewall boundary. |
| **Apps** | Personal cloud and isolated user-managed services running in VMs and rootless Podman. |
| **AI** | Shared GPU access arbitrated by a lifecycle controller and priority gateway in front of `llama.cpp`. |
| **Data** | Dedicated storage volumes, NFS shares, a separate host backup target, and snapshot/export backups. |
| **Automation** | Reviewable Ansible/Semaphore runs, n8n workflows, Hermes assistant gateway, and small Python relays. |
| **Observability** | Logs, metrics, active probes, push heartbeats, and hypervisor monitoring with alerting. |
| **Sandbox** | Isolated on-demand cloud emulation, disposable study guests, and a cloud-init template. |

Generated with [homelab-diagram](https://github.com/Goblinmine/homelab-diagram) (MIT License) from the synthetic project file [reference-architecture.homelab.json](assets/reference-architecture.homelab.json). Exported with redaction enabled.

## Reading the diagrams

### Change and ownership

The automation design asks what an operation can change. The compute design asks who can own a shared resource. In both cases, one component makes the decision before a workload proceeds.

```mermaid
flowchart TB
    accTitle: Decisions Before Work Proceeds
    accDescr: Automation classifies a request before selecting an operation. A lifecycle controller verifies ownership before handing off a shared resource.
    subgraph change["Infrastructure change"]
        request["Requested operation"] --> review["Review scope and effect"]
        review --> execution["Inspect, simulate, or apply"]
    end
    subgraph compute["Shared compute"]
        workload["Workload request"] --> controller["Lifecycle controller"]
        controller --> handoff["Verified resource handoff"]
    end
```

Read the [automation design](projects/automation.md) for the write boundary and the [GPU Lab lifecycle](experiments/gpu-lab.md) for what happens when a handoff is interrupted.

### Collection and delivery

The telemetry case distinguishes the sampled value from its age and delivery status. The relay cases give the relay a narrow responsibility so that the delivery path can be reasoned about and tested independently.

| Case | Conceptual path | Boundary |
| --- | --- | --- |
| [Observability](projects/observability.md) | Observation → freshness assessment → display | A value carries its freshness. A separate monitor records receipt. |
| [Alert delivery](projects/alert-delivery.md) | Event → filtered notification → destination | The relay handles destination details and limits information in errors. |
| [Feed delivery](projects/rss-relay.md) | Feed → selection and deduplication → digest | One historical revision kept delivery independent of enrichment. |
