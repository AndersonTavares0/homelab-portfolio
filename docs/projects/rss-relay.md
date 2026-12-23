# Decoupling feed delivery from inference

[Portfolio home](../../README.md) · [Architecture](../architecture.md)

## Problem

Delivering a routine feed digest depended on a local model even when the reader only needed the original entries. That tied delivery to a scarce shared resource.

## Trade-off

One revision separated delivery from enrichment. The relay selected and deduplicated entries before sending them in their original language. That reduced the dependencies needed to forward news and gave up model-assisted ranking and translation in that revision.

A later revision brought back model-backed processing. This case records the trade-off in the simpler design, including what the receiver gained and lost.

## Evidence and limits

A historical check in October 2026 compiled the relay and exercised the empty-input path. The test ended before sending any message. Populated digests, delivery, and throughput would need a different test.

**Lesson.** Define what delivery has to guarantee before making it depend on enrichment.
