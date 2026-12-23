# Services and roles

This reference explains technologies mentioned in the cases. It groups them by responsibility so readers can relate a tool to the problem it helps solve.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Infrastructure](infrastructure.md)

| Responsibility | Examples | Where to read about the decision |
| --- | --- | --- |
| Virtualization and workloads | Proxmox VE, Linux, Podman | [Infrastructure](infrastructure.md) |
| Reviewable automation | Ansible and Semaphore | [Automation](projects/automation.md) |
| Shared access to compute | Linux service supervision and container isolation | [GPU lifecycle](experiments/gpu-lab.md) |
| Metrics, logs, and heartbeats | Grafana, Loki, Uptime Kuma | [Observability](projects/observability.md) |
| Event and feed delivery | Small Python relays and external notification services | [Alert relay](projects/alert-delivery.md), [feed relay](projects/rss-relay.md) |
