# Sharing a GPU safely

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [GPU lifecycle](../experiments/gpu-lab.md)

## Problem

Inference and interactive experiments needed turns on one GPU. An interrupted handoff could leave ownership uncertain, and delayed cleanup from an older session could interfere with a newer one.

## Lifecycle and isolation

The design gives one lifecycle controller the authority to assign the resource. A session has its own ownership identity so delayed operations can be recognized. Cleanup is repeatable and includes a check that the old workload has stopped before inference is restored.

Holding the resource unavailable when cleanup cannot be verified can interrupt both workloads. The design accepts that cost to avoid handing off a resource with uncertain ownership.

## Evidence and limits

Historical tests in October 2026 exercised interrupted acquisition, disconnects, late release, and subsequent reacquisition. Those checks show how the controller handled recovery in the tested paths. The record leaves end-user job completion and performance open.

**Lesson.** Ownership and cleanup both need proof before another workload can use the resource.
