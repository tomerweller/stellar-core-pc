# stellar-core pseudocode

Language-agnostic pseudocode representation of **stellar-core v25.0.1** (protocol 25), generated as a reference for [Henyey](https://github.com/tomerweller/henyey), a Rust re-implementation.

This repository mirrors the directory structure of `stellar-core/src/`, with each `.cpp` production file translated into a `.pc.md` pseudocode file. The pseudocode captures logic flow, guard checks, state mutations, protocol version branches, and cross-file call graphs — while stripping away C++ memory management, error propagation mechanics, logging, and serialization boilerplate.

**261 files** across **17 modules**.

## Modules

| Module | Files | Description |
|--------|------:|-------------|
| [bucket](src/bucket/) | 23 | Append-only hierarchical BucketList for cumulative ledger state, merging, indexing, and snapshots |
| [catchup](src/catchup/) | 13 | Brings nodes up to date by downloading archives, verifying ledger chains, and replaying transactions |
| [crypto](src/crypto/) | 11 | Hashing (SHA-256, BLAKE2b), Ed25519/Curve25519 keys, signatures, and StrKey encoding |
| [database](src/database/) | 3 | Connection management, prepared statement caching, and schema upgrades for SQLite/PostgreSQL |
| [herder](src/herder/) | 17 | Coordination layer between SCP consensus, transaction pool, ledger, and overlay network |
| [history](src/history/) | 8 | Checkpoint construction, history archive publishing, and archive state management |
| [historywork](src/historywork/) | 23 | Concrete Work subclasses for downloading, verifying, compressing, and publishing archive data |
| [invariant](src/invariant/) | 11 | Runtime correctness checks (lumen conservation, valid entries, sponsorship counts, etc.) |
| [ledger](src/ledger/) | 20 | Core state management: ledger close lifecycle, transactional read/write (LedgerTxn), Soroban config |
| [main](src/main/) | 13 | Application lifecycle, CLI, configuration, HTTP admin interface, persistent state |
| [overlay](src/overlay/) | 23 | Peer-to-peer networking: TCP connections, authenticated messaging, flood control, topology surveys |
| [process](src/process/) | 2 | External subprocess spawning, monitoring, and shutdown |
| [scp](src/scp/) | 7 | Stellar Consensus Protocol: nomination, ballot protocol, quorum management |
| [simulation](src/simulation/) | 5 | Multi-node simulation, synthetic load generation, and apply-load benchmarking |
| [transactions](src/transactions/) | 47 | Transaction lifecycle, all operation types (classic + Soroban), DEX engine, parallel apply |
| [util](src/util/) | 28 | Safe arithmetic, timers, filesystem, logging, protocol version helpers, type utilities |
| [work](src/work/) | 7 | Cooperative hierarchical task execution framework with retry and abort support |

## Pseudocode Conventions

The pseudocode uses a consistent set of conventions across all files:

| Convention | Meaning |
|------------|---------|
| `GUARD condition → result` | Early return on failure, listed in exact source order |
| `MUTATE target field += value` | Explicit write to ledger state |
| `ASSERT: invariant` | Runtime invariant check (`releaseAssert`) |
| `@version(≥N):` / `@version(<N):` | Protocol version conditional branches |
| `CONST NAME = value` | Named constant with semantic meaning |
| `NOTE: text` | Non-obvious context or design rationale |
| `"quoted text"` | Comment imported from the original source |
| `STATE_MACHINE:` | Enum-based state machine definition with transitions |
| `REF: File::function` | Cross-file function reference |

Each function's pseudocode is in a fenced code block, followed by a **Calls** line (outside the block) linking to referenced functions within the same file or across files.

## Source

Generated from [stellar-core v25.0.1](https://github.com/stellar/stellar-core/tree/v25.0.1) (`ac5427a1`).
