# invariant

Runtime invariant checks that stellar-core applies after operations, ledger closes, and bucket applies to detect internal inconsistencies. Each invariant validates a specific correctness property — such as conservation of lumens, valid ledger entry structure, or consistent sponsorship counts — and the `InvariantManagerImpl` orchestrates their registration, enablement, and execution.

## Key Files

- [InvariantManagerImpl.pc.md](InvariantManagerImpl.pc.md) — Central manager that registers, enables, and dispatches invariant checks at lifecycle points
- [ConservationOfLumens.pc.md](ConservationOfLumens.pc.md) — Verifies total lumens across accounts, claimable balances, pools, and SAC balances are conserved
- [LedgerEntryIsValid.pc.md](LedgerEntryIsValid.pc.md) — Validates structural correctness and type-specific constraints on every modified ledger entry

## Architecture

The `InvariantManagerImpl` is the central orchestrator: it maintains a registry of all invariant implementations and invokes the enabled subset at operation apply, bucket apply, ledger commit, and snapshot checkpoints. Each invariant is a standalone class implementing one or more check hooks (`checkOnOperationApply`, `checkOnBucketApply`, `checkSnapshot`). Failures are recorded with ledger context for diagnostics but do not halt consensus by default.

## All Files

| File | Description |
|------|-------------|
| [AccountSubEntriesCountIsValid.pc.md](AccountSubEntriesCountIsValid.pc.md) | Validates that account `numSubEntries` matches actual sub-entry creates/removes |
| [ArchivedStateConsistency.pc.md](ArchivedStateConsistency.pc.md) | Ensures no entry exists in both live and hot-archive bucket lists simultaneously |
| [BucketListIsConsistentWithDatabase.pc.md](BucketListIsConsistentWithDatabase.pc.md) | Verifies live bucket list contents match the SQL database entries |
| [ConservationOfLumens.pc.md](ConservationOfLumens.pc.md) | Checks that total lumen balance changes net to zero (or match inflation payouts) |
| [ConstantProductInvariant.pc.md](ConstantProductInvariant.pc.md) | Verifies liquidity pool `reserveA * reserveB` does not decrease on non-withdrawal ops |
| [EventsAreConsistentWithEntryDiffs.pc.md](EventsAreConsistentWithEntryDiffs.pc.md) | Validates SAC events (transfer, mint, burn, clawback) match ledger entry balance diffs |
| [InvariantManagerImpl.pc.md](InvariantManagerImpl.pc.md) | Central manager for registering, enabling, and running invariant checks |
| [LedgerEntryIsValid.pc.md](LedgerEntryIsValid.pc.md) | Validates structural correctness of modified ledger entries (balances, limits, flags) |
| [LiabilitiesMatchOffers.pc.md](LiabilitiesMatchOffers.pc.md) | Verifies account/trustline liability changes match offer-implied liabilities |
| [OrderBookIsNotCrossed.pc.md](OrderBookIsNotCrossed.pc.md) | Test-only invariant ensuring the order book is never in a crossed state |
| [SponsorshipCountIsValid.pc.md](SponsorshipCountIsValid.pc.md) | Validates `numSponsoring`/`numSponsored` match actual sponsorship relationships |
