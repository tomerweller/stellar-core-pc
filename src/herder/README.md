# herder

The Herder module is stellar-core's central coordination layer between SCP consensus, the ledger, the transaction pool, and the overlay network. It orchestrates consensus rounds, manages pending transactions and SCP envelopes, constructs and validates transaction sets with surge pricing, applies ledger upgrades, and monitors quorum health.

## Key Files

- [HerderImpl.pc.md](HerderImpl.pc.md) — Core Herder implementation: orchestrates SCP consensus, transaction queuing, ledger triggering, and state machine transitions
- [HerderSCPDriver.pc.md](HerderSCPDriver.pc.md) — SCP driver bridging the Herder to the consensus engine; handles value validation, envelope signing, and externalization
- [TxSetFrame.pc.md](TxSetFrame.pc.md) — Transaction set framing: wire-format parsing, validation, surge pricing application, and apply-order sorting
- [TransactionQueue.pc.md](TransactionQueue.pc.md) — Transaction queue with fee-based eviction, replace-by-fee logic, and rate-limited flooding
- [PendingEnvelopes.pc.md](PendingEnvelopes.pc.md) — Manages the lifecycle of SCP envelopes: fetching, validation, processing, and quorum set/tx set caching
- [SurgePricingUtils.pc.md](SurgePricingUtils.pc.md) — Surge pricing priority queues for transaction selection with multi-lane resource accounting
- [Upgrades.pc.md](Upgrades.pc.md) — Ledger upgrade proposal, validation, and application for protocol versions, fees, reserves, and Soroban config

- [QuorumIntersectionCheckerImpl.pc.md](QuorumIntersectionCheckerImpl.pc.md) — Quorum intersection checking using bitset-encoded graphs and SCC analysis

## Architecture

The Herder operates as a state machine (Booting → Syncing → Tracking) that drives SCP consensus rounds. `HerderImpl` is the central coordinator: it receives SCP envelopes via `PendingEnvelopes`, delegates consensus decisions through `HerderSCPDriver`, builds transaction sets via `TxSetFrame` and `ParallelTxSetBuilder`, and triggers ledger closes by passing `LedgerCloseData` to the LedgerManager. Transaction admission is governed by `TransactionQueue` and `TxQueueLimiter` with surge pricing from `SurgePricingUtils`, while `Upgrades` handles network-wide parameter changes and `QuorumIntersectionCheckerImpl` ensures quorum safety.

## All Files

| File | Description |
|------|-------------|
| [Herder.pc.md](Herder.pc.md) | Constants for timing parameters, validity brackets, and resource limits used across SCP and transaction flooding |
| [HerderImpl.pc.md](HerderImpl.pc.md) | Core Herder implementation: state machine, SCP orchestration, transaction queuing, and ledger triggering |
| [HerderPersistenceImpl.pc.md](HerderPersistenceImpl.pc.md) | Persists SCP history (envelopes, quorum sets) to the database for streaming and recovery |
| [HerderSCPDriver.pc.md](HerderSCPDriver.pc.md) | SCP driver: value validation, candidate combination, envelope signing, timer management, and externalization |
| [HerderUtils.pc.md](HerderUtils.pc.md) | Utility functions for extracting StellarValues from SCP envelopes and parsing quorum maps |
| [LedgerCloseData.pc.md](LedgerCloseData.pc.md) | Data structure for passing ledger close information from Herder to LedgerManager |
| [ParallelTxSetBuilder.pc.md](ParallelTxSetBuilder.pc.md) | Builds parallel Soroban transaction phases via conflict-aware cluster bin-packing |
| [PendingEnvelopes.pc.md](PendingEnvelopes.pc.md) | Manages SCP envelope lifecycle: fetching, validation, processing, and LRU caching of quorum/tx sets |
| [QuorumIntersectionCheckerImpl.pc.md](QuorumIntersectionCheckerImpl.pc.md) | Quorum intersection checker using bitset graphs, SCC analysis, and criticality detection |
| [QuorumTracker.pc.md](QuorumTracker.pc.md) | Tracks the transitive quorum set reachable from the local node via BFS expansion |
| [RustQuorumCheckerAdaptor.pc.md](RustQuorumCheckerAdaptor.pc.md) | Adaptor between stellar-core and the Rust-based quorum intersection checker subprocess |
| [SurgePricingUtils.pc.md](SurgePricingUtils.pc.md) | Surge pricing priority queues with multi-lane resource accounting and eviction logic |
| [TransactionQueue.pc.md](TransactionQueue.pc.md) | Transaction queue with per-account management, fee-based eviction, and arbitrage damping |
| [TxQueueLimiter.pc.md](TxQueueLimiter.pc.md) | Resource limit enforcement for the transaction queue using surge pricing eviction |
| [TxSetFrame.pc.md](TxSetFrame.pc.md) | Transaction set framing: wire parsing, validation, surge pricing, and apply-order sorting for sequential and parallel phases |
| [TxSetUtils.pc.md](TxSetUtils.pc.md) | Utilities for sorting, filtering, and grouping transactions within transaction sets |
| [Upgrades.pc.md](Upgrades.pc.md) | Ledger upgrade proposal, validation, and application for protocol versions, fees, reserves, and Soroban config |
