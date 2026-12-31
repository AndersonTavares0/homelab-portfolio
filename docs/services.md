# Services and roles

This reference explains technologies shown in the [reference architecture](architecture.md#reference-architecture) and discussed across the portfolio. It groups them by logical plane so readers can relate each tool to the responsibility it serves.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Infrastructure](infrastructure.md)

| Plane | Responsibility | Examples | Where to read more |
| --- | --- | --- | --- |
| **Edge** | Internal HTTPS reverse proxy, local CA, DNS, and gateway boundary | Caddy, local CA/DNS, LAN router | [Infrastructure](infrastructure.md#access-and-ingress) |
| **Tailscale** | Private remote mesh access terminating on the host | Tailscale Serve | [Infrastructure](infrastructure.md#access-and-ingress) |
| **Apps** | Personal cloud and isolated user-managed services | Proxmox VE, Linux, VM/LXC, rootless Podman, Nextcloud, Glance, Excalidraw, JobSync, qBittorrent | [Infrastructure](infrastructure.md#containers-apps-and-shared-compute) |
| **AI** | Shared GPU access, arbitration, and local inference | Lifecycle controller, priority gateway, `llama-server` (`llama.cpp`), GPU Lab | [GPU Lab case](projects/gpu-lab.md), [lifecycle](experiments/gpu-lab.md) |
| **Automation** | Reviewable changes, bots, diagnostics, and relays | Ansible, `systemd timers`, Python bots and relays (alert relay, feed relay, diagnostics), OpenBot (read-only MCP) | [Automation](projects/automation.md), [alert relay](projects/alert-delivery.md), [feed relay](projects/rss-relay.md) |
| **Observability** | Metrics, centralized logs, alert evaluation/routing, active probes, heartbeats, and host monitoring | Prometheus, Loki + Loki Ruler, Alertmanager, Fluent Bit, Uptime Kuma, Pulse | [Observability](projects/observability.md), [rightsizing](projects/rightsizing-the-stack.md) |
| **Storage** | Host-attached data volumes, NFS shares, and backup routines | Generic data shares (`data-share-1`, `data-share-2`, `backup-share`), guarded `host-backup`, VZDump, app/DB dumps, snapshot sync | [Infrastructure](infrastructure.md#storage-and-backup-boundaries) |

Earlier iterations of the lab also ran Grafana, Grafana Alloy, Semaphore, n8n, CrowdSec, Draw.io, SearXNG, and on-demand sandbox guests. See [Rightsizing the stack](projects/rightsizing-the-stack.md) for why those components were replaced or retired.
