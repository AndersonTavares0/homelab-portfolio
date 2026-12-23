# GPU Lab

The GPU Lab explores how inference and interactive experiments can take turns using the same resource. A single lifecycle controller is responsible for deciding whether the resource can change hands.

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [Case study](../projects/gpu-lab.md)

## Lifecycle

Once a lab session ends or is interrupted, the controller verifies cleanup before returning the resource to inference. When that verification fails, the system holds the resource unavailable for review.

```mermaid
stateDiagram-v2
    accTitle: Shared Compute Ownership Lifecycle
    accDescr: A handoff starts with acquisition, proceeds to a lab session when ownership is verified, and restores inference after cleanup. Unverified cleanup leaves the resource unavailable.
    state "Lab session" as Lab
    state "Held for review" as Unavailable
    [*] --> Inference
    Inference --> Acquiring: Request lab access
    Acquiring --> Lab: Verify ownership
    Acquiring --> Recovering: Acquisition interrupted
    Lab --> Recovering: Session ends or fails
    Recovering --> Inference: Verify cleanup and restoration
    Recovering --> Unavailable: Verification fails
```

## Isolation and recovery

The recorded design gives each session its own ownership identity. A delayed operation from an earlier session can be recognized even if a new one has already started. The isolated workload is considered acquired once its placement is verified.

## What I learned

The resource handoff has two checks. The first establishes ownership. The second verifies the old workload is gone and the resource can serve another workload. The [historical tests](../projects/gpu-lab.md#evidence-and-limits) exercised these checks during interruption and reuse.
