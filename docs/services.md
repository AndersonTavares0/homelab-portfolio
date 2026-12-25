# Services and roles

This reference explains technologies shown in the [reference architecture](architecture.md#reference-architecture) and discussed across the portfolio. It groups them by logical plane so readers can relate each tool to the responsibility it serves.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Infrastructure](infrastructure.md)

| Plane | Responsibility | Examples | Where to read more |
| --- | --- | --- | --- |
| **Edge** | Internal HTTPS reverse proxy, local CA, DNS, and gateway boundary | Caddy, local CA/DNS, LAN router | [Infrastructure](infrastructure.md#access-and-ingress) |
| **Tailscale** | Private remote mesh access terminating on the host | Tailscale Serve | [Infrastructure](infrastructure.md#access-and-ingress) |
| **Apps** | Personal cloud and isolated user-managed services | Proxmox VE, Linux, VM/LXC, rootless Podman, Nextcloud, Glance, Excalidraw, Draw.io, SearXNG, JobSync, qBittorrent | [Infrastructure](infrastructure.md#containers-apps-and-shared-compute) |
| **AI** | Shared GPU access, arbitration, and local inference | Lifecycle controller, priority gateway, `llama-server` (`llama.cpp`), GPU Lab | [GPU Lab case](projects/gpu-lab.md), [lifecycle](experiments/gpu-lab.md) |
| **Automation** | Reviewable changes, workflows, assistants, and relays | Ansible, Semaphore, n8n, Docker, Hermes Agent, Python relays (alert relay, historical feed relay), periodic checks | [Automation](projects/automation.md), [alert relay](projects/alert-delivery.md), [feed relay](projects/rss-relay.md) |
| **Observability** | Logs, metrics, active probes, heartbeats, and host monitoring | Grafana, Loki, Alloy, Prometheus, Uptime Kuma, Pulse | [Observability](projects/observability.md) |
| **Storage** | Host-attached data volumes, NFS shares, and backup routines | Generic data shares (`data-share-1`, `data-share-2`, `backup-share`), guarded `host-backup`, VZDump, app/DB dumps, snapshot sync | [Infrastructure](infrastructure.md#storage-and-backup-boundaries) |
| **Sandbox** | Isolated on-demand cloud and Linux study environments | Floci, Linux sandbox guest, Debian cloud-init template | [Infrastructure](infrastructure.md#virtualization-and-operating-systems) |
