# Infrastructure

The homelab runs on a single standalone host to experiment with Linux services, reviewable automation, shared compute, observability, and recovery boundaries. The [reference architecture](architecture.md#reference-architecture) maps these layers using generic logical roles.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Service roles](services.md)

## Virtualization and operating systems

Proxmox VE and Linux provide the hypervisor layer for virtual machines, LXC containers, and a cloud-init Debian base template. An isolated, on-demand study pool hosts disposable Linux guests and Floci for local cloud emulation without affecting running services.

The [automation case](projects/automation.md) describes a historical fact-collection and simulation run on the virtualization platform.

## Access and ingress

LAN clients reach services through a local gateway and an internal HTTPS reverse proxy (Caddy) backed by a private local CA and DNS resolution. Remote clients connect directly to the host over a private Tailscale mesh tunnel (`Tailscale Serve`). Specific addresses, hostnames, ports, and firewall rules remain private.

## Containers, apps, and shared compute

User-facing workloads run across dedicated VMs (such as Nextcloud and a rootless Podman/Quadlet host) and LXC containers (including Docker-backed workflows such as n8n). Productivity and utility apps include Glance, Excalidraw, Draw.io, SearXNG, JobSync, and qBittorrent.

For AI workloads, a lifecycle controller and priority gateway coordinate shared access to a single dedicated GPU in front of `llama-server` (`llama.cpp`) so interactive GPU Lab experiments and inference take turns safely. The [GPU Lab walkthrough](experiments/gpu-lab.md) explains the handoff, reuse criteria, and what happens when cleanup cannot be verified.

## Storage and backup boundaries

Data volumes and backup targets are attached directly to the same standalone physical machine (not a separate NAS). Dedicated data volumes are exported over NFS as generic shares (`data-share-1`, `data-share-2`, `backup-share`), alongside a separate guarded host backup volume (`host-backup`). Backup routines combine guest VZDump archives, application/database exports, and `link-dest` snapshot copies. The [evidence guide](evidence.md) distinguishes storage availability checks from verified restores.
