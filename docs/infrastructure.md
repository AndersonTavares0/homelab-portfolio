# Infrastructure

The homelab gives me a place to run Linux services, experiment with automation, and learn how workloads behave when they share resources.

[Portfolio home](../README.md) · [Architecture](architecture.md) · [Service roles](services.md)

## Virtualization and operating systems

Proxmox VE and Linux provide the environment for the virtualization and automation projects. Virtual machines and containers offer different boundaries for running services and testing changes.

The [automation case](projects/automation.md) describes a historical fact-collection run on the virtualization platform.

## Containers and compute

The GPU Lab project uses Podman to contain an interactive workload and explores how a lifecycle controller coordinates access to a shared GPU. I also use Docker for container experiments.

The [GPU Lab walkthrough](experiments/gpu-lab.md) explains the handoff, the conditions that allow reuse, and what happens when cleanup cannot be verified.
