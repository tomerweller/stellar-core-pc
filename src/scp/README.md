# scp

Implementation of the Stellar Consensus Protocol (SCP), the federated Byzantine agreement system that allows Stellar nodes to reach consensus on transaction sets and ledger state. The module covers both phases of SCP — nomination (proposing candidate values) and the ballot protocol (committing a single value) — along with quorum management and driver callbacks.

## Key Files

- [SCP.pc.md](SCP.pc.md) — Top-level controller that manages slots and routes envelopes
- [Slot.pc.md](Slot.pc.md) — Orchestrates nomination and ballot protocol for a single consensus slot
- [BallotProtocol.pc.md](BallotProtocol.pc.md) — Ballot protocol state machine (prepare → confirm → externalize)
- [NominationProtocol.pc.md](NominationProtocol.pc.md) — Nomination phase: round-based leader election and candidate value promotion

## Architecture

`SCP` is the entry point — it holds the `LocalNode` identity and a map of `Slot` instances keyed by slot index. Each `Slot` owns a `NominationProtocol` and a `BallotProtocol`, running them in sequence: nomination produces a composite candidate value, which the ballot protocol then drives through federated voting to externalization. `SCPDriver` is the abstract callback interface that the embedding application (e.g. Herder) implements to supply hashing, value validation, and persistence. `LocalNode` and `QuorumSetUtils` provide quorum-set management, normalization, and the quorum/v-blocking threshold checks that underpin all federated voting decisions.

## All Files

| File | Description |
|------|-------------|
| [BallotProtocol.pc.md](BallotProtocol.pc.md) | Ballot protocol state machine driving federated voting through prepare, confirm, and externalize phases |
| [LocalNode.pc.md](LocalNode.pc.md) | Local node identity, quorum set management, and quorum/v-blocking set checks |
| [NominationProtocol.pc.md](NominationProtocol.pc.md) | Nomination phase with round-based leader election and candidate value promotion via federated voting |
| [QuorumSetUtils.pc.md](QuorumSetUtils.pc.md) | Quorum set validation, normalization, and canonical ordering utilities |
| [SCP.pc.md](SCP.pc.md) | Top-level SCP controller that manages slots, routes envelopes, and provides quorum reporting |
| [SCPDriver.pc.md](SCPDriver.pc.md) | Abstract driver interface with hashing helpers, node weight computation, and envelope/value wrappers |
| [Slot.pc.md](Slot.pc.md) | Single consensus slot orchestrating nomination and ballot protocol, with statement history and federated accept/ratify |
