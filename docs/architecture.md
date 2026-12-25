# Architecture

The five cases operate at different boundaries. The diagrams show the responsibility of each component in a recorded design, using generic roles for services and execution paths.

[Portfolio home](../README.md) · [Infrastructure](infrastructure.md) · [Operations](operations.md)

## Reference architecture

This logical model depicts a single standalone Proxmox VE host and its logical roles without addresses, guest IDs, ports, hostnames, hardware models, versions, schedules, or access rules. Attached storage volumes belong to the same physical machine (not a separate NAS).

![Homelab logical reference architecture built with homelab-diagram. Left column lists eight logical planes (Edge, Apps, AI, Automation, Observability, Storage, Sandbox, Tailscale) and the legend. The top spine connects Internet to external services and the LAN router (local DNS, DHCP, firewall). LAN clients reach the host over local HTTPS; remote clients reach the host directly over a Tailscale mesh tunnel. Inside the single standalone host frame, local attached storage connects via NFS and disks to the Proxmox VE hypervisor showing generic hardware roles, three VMs (Podman Apps, Nextcloud, Hermes Agent), and a three-column pool of guests and services.](assets/reference-architecture.svg)

| Plane | Responsibility |
| --- | --- |
| **Edge** | Caddy internal HTTPS reverse proxy, local DNS, internal CA, and LAN gateway boundary. |
| **Apps** | Personal cloud (Nextcloud) and isolated rootless Podman services (`Glance`, `Excalidraw`, `Draw.io`, `SearXNG`, `JobSync`, `qBittorrent`). |
| **AI** | Shared GPU access coordinated by a lifecycle controller and priority gateway in front of `llama-server` (`llama.cpp`). |
| **Automation** | Reviewable Ansible/Semaphore runs, n8n workflows, Hermes assistant gateway, and checks/Python relays. |
| **Observability** | Logs, metrics, active probes, push heartbeats, and hypervisor monitoring (`Grafana`, `Loki`, `Alloy`, `Prometheus`, `Uptime Kuma`, `Pulse`). |
| **Storage** | Host-attached data volumes exported over NFS, a guarded local backup disk, and VZDump/app dump/snapshot routines. |
| **Sandbox** | Isolated on-demand cloud emulation (`Floci`), disposable Linux study guest, and cloud-init template. |
| **Tailscale** | Private remote mesh access terminating on the host (`Tailscale Serve`). |

Generated with [homelab-diagram](https://github.com/Goblinmine/homelab-diagram) (MIT License) using icons from [homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons) and the official [Floci mark](https://github.com/floci-io/floci-ui) (MIT License), from the synthetic source file [reference-architecture.homelab.json](assets/reference-architecture.homelab.json). Exported with redaction enabled.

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
