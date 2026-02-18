# main

The core application module of stellar-core. This module contains the top-level `Application` type and its concrete implementation, the CLI entry point, configuration parsing, HTTP admin/query interfaces, persistent state management, and various operational utilities for database maintenance, XDR inspection, and network upgrades.

## Key Files

- [ApplicationImpl.pc.md](ApplicationImpl.pc.md) — Concrete `Application` implementation: subsystem initialization, lifecycle (start/shutdown), IO contexts, and worker threads
- [Config.pc.md](Config.pc.md) — Configuration parsing, validation, and defaults for all stellar-core settings
- [CommandLine.pc.md](CommandLine.pc.md) — CLI argument parsing and subcommand dispatch (run, catchup, new-db, etc.)
- [Application.pc.md](Application.pc.md) — Factory method and network passphrase validation for the `Application` object
- [PersistentState.pc.md](PersistentState.pc.md) — SQLite-backed key-value store for durable node state (LCL, SCP slots, network passphrase)
- [CommandHandler.pc.md](CommandHandler.pc.md) — HTTP admin command handler: registers routes and dispatches queries/mutations

- [AppConnector.pc.md](AppConnector.pc.md) — Thin facade delegating subsystem access to overlay and background threads
- [ApplicationUtils.pc.md](ApplicationUtils.pc.md) — CLI utility functions for catchup, publishing, self-check, and ledger dumping
- [QueryServer.pc.md](QueryServer.pc.md) — Thread-pooled HTTP query server for bucket list lookups
- [Maintainer.pc.md](Maintainer.pc.md) — Periodic database maintenance: trims old SCP and ledger header entries
- [Diagnostics.pc.md](Diagnostics.pc.md) — Bucket file statistics: entry type counts, sizes, and per-account aggregates
- [dumpxdr.pc.md](dumpxdr.pc.md) — CLI utilities for reading, printing, and signing XDR-encoded data
- [SettingsUpgradeUtils.pc.md](SettingsUpgradeUtils.pc.md) — Constructs Soroban transactions for network settings upgrades via a config contract

## Architecture

`Application` is the central object in stellar-core, owning every subsystem (Herder, LedgerManager, OverlayManager, etc.) and their IO contexts. `ApplicationImpl` wires these together at startup, spawning worker, eviction, overlay, and ledger-close thread pools as configured. `Config` drives all behavior through a TOML configuration file, while `CommandLine` maps CLI subcommands to the appropriate utility functions in `ApplicationUtils`. Runtime admin control flows through `CommandHandler` (HTTP) and persistent node state is tracked in `PersistentState` (SQLite).

## All Files

| File | Description |
|------|-------------|
| [AppConnector.pc.md](AppConnector.pc.md) | Thread-safe facade delegating subsystem access from overlay/background threads |
| [Application.pc.md](Application.pc.md) | Factory method and network passphrase validation for creating `Application` |
| [ApplicationImpl.pc.md](ApplicationImpl.pc.md) | Full `Application` implementation: subsystem init, lifecycle, IO contexts, worker threads |
| [ApplicationUtils.pc.md](ApplicationUtils.pc.md) | CLI utility functions for catchup, publishing, self-check, ledger/bucket operations |
| [CommandHandler.pc.md](CommandHandler.pc.md) | HTTP admin interface: route registration and handler dispatch |
| [CommandLine.pc.md](CommandLine.pc.md) | CLI argument parsing and subcommand dispatch for all stellar-core commands |
| [Config.pc.md](Config.pc.md) | Configuration parsing, validation, quorum set defaults, and all node settings |
| [Diagnostics.pc.md](Diagnostics.pc.md) | Bucket file statistics: entry type counts, sizes, per-account aggregates |
| [dumpxdr.pc.md](dumpxdr.pc.md) | CLI tools for dumping, decoding, and signing XDR streams and envelopes |
| [Maintainer.pc.md](Maintainer.pc.md) | Periodic database maintenance trimming old SCP and ledger header rows |
| [PersistentState.pc.md](PersistentState.pc.md) | SQLite key-value store for durable node state (LCL, SCP data, passphrase) |
| [QueryServer.pc.md](QueryServer.pc.md) | Thread-pooled HTTP server for bucket list entry lookups |
| [SettingsUpgradeUtils.pc.md](SettingsUpgradeUtils.pc.md) | Soroban transaction builders for network settings upgrades via config contract |
