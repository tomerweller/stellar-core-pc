# simulation

Multi-node simulation and synthetic load generation framework for stellar-core. Provides tools to spin up local network topologies, drive transaction load against running nodes, and benchmark transaction-apply performance under various resource constraints.

## Key Files

- [Simulation.pc.md](Simulation.pc.md) — Multi-node simulation engine managing node lifecycles, connections, and time advancement
- [LoadGenerator.pc.md](LoadGenerator.pc.md) — Synthetic load driver scheduling classic and Soroban transactions in timed steps
- [TxGenerator.pc.md](TxGenerator.pc.md) — Transaction builder for test accounts, classic payments, and Soroban operations

## Architecture

`Simulation` is the core orchestrator: it creates Application nodes in virtual-clock loopback, real-clock loopback, or TCP mode and wires them together. `Topologies` provides factory functions that produce pre-configured `Simulation` instances with common network shapes (pair, cycle, core-tier, hierarchical). `LoadGenerator` drives sustained transaction load against a live node, while `TxGenerator` constructs the individual transactions (payments, Soroban uploads, contract invocations, upgrades). `ApplyLoad` is a standalone benchmarking harness that measures ledger-apply throughput via limit-based filling or binary-search for maximum SAC TPS.

## All Files

| File | Description |
|------|-------------|
| [ApplyLoad.pc.md](ApplyLoad.pc.md) | Benchmarking harness for Soroban and classic transaction-apply throughput |
| [LoadGenerator.pc.md](LoadGenerator.pc.md) | Drives synthetic load generation against a running node with multiple modes |
| [Simulation.pc.md](Simulation.pc.md) | Multi-node simulation framework for testing consensus and overlay behavior |
| [Topologies.pc.md](Topologies.pc.md) | Factory functions creating pre-wired simulations with various network topologies |
| [TxGenerator.pc.md](TxGenerator.pc.md) | Transaction generator for test accounts, classic payments, and Soroban operations |
