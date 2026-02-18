# work

The work framework in stellar-core provides a cooperative, hierarchical task execution system. Work items form a tree managed by a top-level scheduler, where each item follows a state machine lifecycle with retry and abort support. All long-running operations (catchup, history publish, bucket merges, etc.) are modeled as compositions of these work primitives.

## Key Files

- [BasicWork.pc.md](BasicWork.pc.md) — Foundational work item with state machine, retry logic, and lifecycle management; all other work types derive from this.
- [Work.pc.md](Work.pc.md) — Base class for composite work items that manage child work via round-robin cranking and abort coordination.
- [WorkScheduler.pc.md](WorkScheduler.pc.md) — Top-level scheduler that periodically cranks child work items on the main thread.

## Architecture

`BasicWork` defines the core state machine (PENDING → RUNNING → SUCCESS/FAILURE/RETRYING → ABORTED) and retry policy. `Work` extends it with child management, allowing composite work trees where children are cranked in round-robin order. Specialized subclasses — `BatchWork`, `WorkSequence`, `ConditionalWork`, and `WorkWithCallback` — provide common composition patterns (concurrent batches, ordered sequences, conditional gating, and simple callbacks). The `WorkScheduler` sits at the root of the tree, firing a 50ms timer to drive all scheduled work forward on the main thread.

## All Files

| File | Description |
|------|-------------|
| [BasicWork.pc.md](BasicWork.pc.md) | Foundational work item with state machine, retry logic, and lifecycle management |
| [BatchWork.pc.md](BatchWork.pc.md) | Manages a batch of concurrent child work items, yielding more as children complete |
| [ConditionalWork.pc.md](ConditionalWork.pc.md) | Defers starting inner work until a condition function returns true, polling with a configurable delay |
| [Work.pc.md](Work.pc.md) | Base class for composite work items with child lifecycle, round-robin cranking, and abort coordination |
| [WorkScheduler.pc.md](WorkScheduler.pc.md) | Top-level scheduler that periodically cranks child work items on the main thread (50ms timer) |
| [WorkSequence.pc.md](WorkSequence.pc.md) | Executes a sequence of child work items one at a time, in order |
| [WorkWithCallback.pc.md](WorkWithCallback.pc.md) | Executes a user-provided callback function as a work item |
