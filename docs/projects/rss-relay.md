# Decoupling feed delivery from inference

[Portfolio home](../../README.md) · [Architecture](../architecture.md)

## Problem

Delivering a routine feed digest depended on a local model even when the reader only needed the original entries. That tied delivery to a scarce shared resource.

## Trade-off

One revision separated delivery from enrichment. The relay selected and deduplicated entries before sending them in their original language. That reduced the dependencies needed to forward news and gave up model-assisted ranking and translation in that revision.

A later revision brought back model-backed processing. This case records the trade-off in the simpler design, including what the receiver gained and lost.

## What a delivery test would establish

A synthetic digest can distinguish assembly from delivery. Start with two copies of the same fictional entry and one distinct fictional entry. A successful assembly check produces a digest with two distinct entries and keeps their sample titles as supplied. A separate receipt check confirms that the test destination received that digest.

| Check | Expected result |
| --- | --- |
| Empty input | No digest is sent. |
| Input contains a duplicate | The assembled digest contains only one copy of that entry. |
| Delivery succeeds | The test destination receives the assembled digest. |

These are example acceptance criteria for the revision described above.

## Evidence and limits

A historical check in October 2026 compiled the relay and exercised the empty-input path. The test ended before sending any message. Populated digests, delivery, and throughput would need a different test.

**Lesson.** Define what delivery has to guarantee before making it depend on enrichment.
