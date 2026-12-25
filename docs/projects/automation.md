# Automation with a review boundary

[Portfolio home](../../README.md) · [Architecture](../architecture.md) · [Automation workflow](../automation.md)

## Problem

Collecting system facts, previewing updates, and changing software carry different risks. A single task that handles all three can make the effect of a run difficult to review.

## How the pieces fit

I used Semaphore to launch versioned Ansible playbooks. Inspection collects facts, simulation previews updates, and a separate job applies changes. That structure makes the point where a task can write to a system visible during review.

The split adds a deliberate handoff between preview and apply. That gives the operator a chance to review the predicted impact alongside the target and expected result.

## Evidence and limits

A historical validation in October 2026 collected facts and simulated updates without reporting package changes or reboots. To verify an apply, compare the resulting system state with the intended update. To verify rollback, check that the earlier state is restored. Each outcome needs a separate observation.

**Lesson.** Define the write boundary in the automation and verify changes after applying them.
