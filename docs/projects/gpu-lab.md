# Sharing a GPU safely

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [GPU lifecycle](../experiments/gpu-lab.md)

## Problem

Inference and interactive experiments needed turns on one GPU. An interrupted handoff could leave ownership uncertain, and delayed cleanup from an older session could interfere with a newer one.

## Lifecycle and isolation

The design gives one lifecycle controller the authority to assign the resource. A session has its own ownership identity so delayed operations can be recognized. Cleanup is repeatable and includes a check that the old workload has stopped before inference is restored.

Holding the resource unavailable when cleanup cannot be verified can interrupt both workloads. The design accepts that cost to avoid handing off a resource with uncertain ownership.

## Deciding when ownership can change

The key question after interruption is whether the previous workload can still use the resource. The following synthetic scenarios explain what the controller's design is intended to guarantee.

| Scenario | Decision criterion | Expected behavior |
| --- | --- | --- |
| An earlier session sends a delayed release after another session starts. | The release must belong to the current owner. | Preserve the newer session. |
| Cleanup finishes and the controller confirms the old workload stopped. | Verify that the lab workload stopped before returning the GPU to its default inference service. | Return the GPU to inference and verify readiness separately. |
| Cleanup cannot establish what is still using the resource. | Reuse requires proof of ownership and confirmation that the prior workload has stopped. | Keep the resource unavailable for review. |

## Evidence and limits

Historical tests in October 2026 exercised interrupted acquisition, disconnects, late release, and subsequent reacquisition. Those checks show how the controller handled recovery in the tested paths. The record leaves end-user job completion and performance open.

**Lesson.** Ownership and cleanup both need proof before another workload can use the resource.
