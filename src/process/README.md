# process

Manages spawning, monitoring, and shutting down external subprocesses in stellar-core. Provides a process manager with configurable concurrency limits, a pending queue, and progressive shutdown semantics (polite then forced). Supports both POSIX and Windows platforms.

## Key Files

- [ProcessManagerImpl.pc.md](ProcessManagerImpl.pc.md) — Core process manager: lifecycle state machine, spawn/monitor/shutdown of subprocesses with concurrency control
- [PosixSpawnFileActions.pc.md](PosixSpawnFileActions.pc.md) — RAII wrapper around POSIX spawn file actions for safe fd manipulation during process creation

## Architecture

The `ProcessManagerImpl` is the central component, implementing a state machine (`PENDING → RUNNING → TRIED_POLITE_SHUTDOWN → TRIED_FORCED_SHUTDOWN → TERMINATED`) that governs each subprocess lifecycle. It enforces a concurrency limit via a pending queue and handles platform-specific spawning (posix_spawnp on Unix, CreateProcess on Windows). `PosixSpawnFileActions` is a small Unix-only helper that provides RAII management of `posix_spawn_file_actions_t` for setting up file descriptors during process creation.

## All Files

| File | Description |
|------|-------------|
| [PosixSpawnFileActions.pc.md](PosixSpawnFileActions.pc.md) | RAII wrapper around POSIX spawn file actions (Unix only) |
| [ProcessManagerImpl.pc.md](ProcessManagerImpl.pc.md) | Subprocess manager with lifecycle state machine, concurrency limits, and progressive shutdown |
