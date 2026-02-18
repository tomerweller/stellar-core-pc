# util

General-purpose utility library for stellar-core, providing foundational infrastructure used across all subsystems. Includes safe arithmetic, filesystem operations, logging, timers, protocol version helpers, type utilities, and various small helpers for hashing, threading, and diagnostics.

## Key Files

- [Timer.pc.md](Timer.pc.md) — Virtual clock with real-time and virtual-time modes, timer events, and a fair-share action scheduler
- [numeric.pc.md](numeric.pc.md) — Safe 128-bit arithmetic: bigDivide, bigSquareRoot, hugeDivide for overflow-safe calculations
- [types.pc.md](types.pc.md) — Core type utilities: ledger key extraction, asset validation, hash operations, balance arithmetic, and string helpers
- [Scheduler.pc.md](Scheduler.pc.md) — Fair-share action scheduler with priority queues, droppable actions, and overload detection
- [Fs.pc.md](Fs.pc.md) — Filesystem operations: file locking, atomic rename, path helpers, and directory management
- [Logging.pc.md](Logging.pc.md) — Logging initialization, configuration, log level management, and file rotation
- [ProtocolVersion.pc.md](ProtocolVersion.pc.md) — Protocol version comparison helpers (isBefore, startsFrom, equals)
- [GlobalChecks.pc.md](GlobalChecks.pc.md) — Global assertion and abort utilities, main-thread checks

- [Backtrace.pc.md](Backtrace.pc.md) — Backtrace printing with pre-allocated demangle buffer
- [BinaryFuseFilter.pc.md](BinaryFuseFilter.pc.md) — Probabilistic membership filter using binary fuse filters with SipHash
- [DebugMetaUtils.pc.md](DebugMetaUtils.pc.md) — Debug meta file path helpers and rotation logic
- [FileSystemException.pc.md](FileSystemException.pc.md) — Platform-specific filesystem error formatting (Windows only)
- [HashOfHash.pc.md](HashOfHash.pc.md) — std::hash specialization for uint256 using shortHash
- [JitterInjection.pc.md](JitterInjection.pc.md) — Thread jitter injection for concurrency testing
- [LogSlowExecution.pc.md](LogSlowExecution.pc.md) — Rate-limited slow-execution logging via RAII
- [Math.pc.md](Math.pc.md) — Random number generation, k-means clustering, and global RNG state
- [MetaUtils.pc.md](MetaUtils.pc.md) — Transaction meta normalization with deterministic sort order
- [MetricResetter.pc.md](MetricResetter.pc.md) — Visitor that clears all metric types (counters, meters, histograms, timers)
- [RandHasher.pc.md](RandHasher.pc.md) — Random hash mixer initialization for hash tables
- [SecretValue.pc.md](SecretValue.pc.md) — SecretValue equality operators
- [StatusManager.pc.md](StatusManager.pc.md) — Keyed status message store for operational state
- [TarjanSCCCalculator.pc.md](TarjanSCCCalculator.pc.md) — Tarjan's algorithm for strongly connected components on bitset adjacency graphs
- [Thread.pc.md](Thread.pc.md) — Platform-specific thread priority adjustment (Windows, Linux, macOS)
- [TmpDir.pc.md](TmpDir.pc.md) — Temporary directory management with automatic cleanup
- [TxResource.pc.md](TxResource.pc.md) — Multi-dimensional resource arithmetic for Soroban transactions
- [XDRCereal.pc.md](XDRCereal.pc.md) — JSON serialization overrides for Stellar XDR types via Cereal

## Subdirectories

### xdrquery/

Query engine for filtering and extracting fields from XDR-encoded ledger entries. Provides a small expression AST with matchers, field extractors, and accumulators.

- [xdrquery/XDRQuery.pc.md](xdrquery/XDRQuery.pc.md) — Constructors and accessors for XDR query matchers, field extractors, and accumulators
- [xdrquery/XDRQueryEval.pc.md](xdrquery/XDRQueryEval.pc.md) — Evaluation engine for XDR query expressions (literal, field, boolean, comparison, accumulator nodes)

## Architecture

The util module is a leaf dependency with no upward references into domain-specific code. Its central piece is `VirtualClock` (Timer), which drives the entire event loop in both real-time and simulation modes, delegating work through the fair-share `Scheduler`. Safe 128-bit arithmetic in `numeric` underpins all balance and fee calculations. The `types` file provides the canonical `LedgerEntryKey` extraction used throughout ledger processing, while `ProtocolVersion` helpers gate behavior across protocol upgrades.

## All Files

| File | Description |
|------|-------------|
| [Backtrace.pc.md](Backtrace.pc.md) | Backtrace printing with pre-allocated demangle buffer |
| [BinaryFuseFilter.pc.md](BinaryFuseFilter.pc.md) | Probabilistic membership filter using binary fuse filters |
| [DebugMetaUtils.pc.md](DebugMetaUtils.pc.md) | Debug meta file path helpers and rotation logic |
| [FileSystemException.pc.md](FileSystemException.pc.md) | Platform-specific filesystem error formatting (Windows) |
| [Fs.pc.md](Fs.pc.md) | Filesystem operations: locking, renaming, path helpers |
| [GlobalChecks.pc.md](GlobalChecks.pc.md) | Global assertion/abort utilities and main-thread checks |
| [HashOfHash.pc.md](HashOfHash.pc.md) | std::hash specialization for uint256 |
| [JitterInjection.pc.md](JitterInjection.pc.md) | Thread jitter injection for concurrency testing |
| [Logging.pc.md](Logging.pc.md) | Logging initialization, configuration, and level management |
| [LogSlowExecution.pc.md](LogSlowExecution.pc.md) | Rate-limited slow-execution logging via RAII |
| [Math.pc.md](Math.pc.md) | Random number generation and k-means clustering |
| [MetaUtils.pc.md](MetaUtils.pc.md) | Transaction meta normalization (deterministic sort order) |
| [MetricResetter.pc.md](MetricResetter.pc.md) | Visitor that clears all metric types |
| [numeric.pc.md](numeric.pc.md) | Safe 128-bit arithmetic: bigDivide, bigSquareRoot, hugeDivide |
| [ProtocolVersion.pc.md](ProtocolVersion.pc.md) | Protocol version comparison helpers |
| [RandHasher.pc.md](RandHasher.pc.md) | Random hash mixer initialization |
| [Scheduler.pc.md](Scheduler.pc.md) | Fair-share action scheduler with overload detection |
| [SecretValue.pc.md](SecretValue.pc.md) | SecretValue equality operators |
| [StatusManager.pc.md](StatusManager.pc.md) | Keyed status message store |
| [TarjanSCCCalculator.pc.md](TarjanSCCCalculator.pc.md) | Tarjan's SCC algorithm on bitset adjacency graphs |
| [Thread.pc.md](Thread.pc.md) | Platform-specific thread priority adjustment |
| [Timer.pc.md](Timer.pc.md) | Virtual clock with real/virtual time, timer events, and scheduler |
| [TmpDir.pc.md](TmpDir.pc.md) | Temporary directory management with automatic cleanup |
| [TxResource.pc.md](TxResource.pc.md) | Multi-dimensional resource arithmetic for Soroban transactions |
| [types.pc.md](types.pc.md) | Core type utilities: ledger keys, assets, hashes, balances |
| [XDRCereal.pc.md](XDRCereal.pc.md) | JSON serialization overrides for Stellar XDR types |
| [xdrquery/XDRQuery.pc.md](xdrquery/XDRQuery.pc.md) | XDR query matchers, field extractors, and accumulators |
| [xdrquery/XDRQueryEval.pc.md](xdrquery/XDRQueryEval.pc.md) | Evaluation engine for XDR query expressions |
