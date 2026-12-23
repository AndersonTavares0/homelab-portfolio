# Architecture

The five cases operate at different boundaries. The diagrams show the responsibility of each component in a recorded design, using generic roles for services and execution paths.

[Portfolio home](../README.md) · [Infrastructure](infrastructure.md) · [Operations](operations.md)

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
