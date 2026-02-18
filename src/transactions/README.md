# transactions

The transaction processing engine of stellar-core. This module implements the complete transaction lifecycle — validation, signature checking, fee processing, sequence number management, and operation application — for all Stellar operation types (classic and Soroban). It also provides the DEX offer-exchange engine, ledger entry utilities, parallel application infrastructure, and transaction metadata generation.

## Key Files

- [TransactionFrame.pc.md](TransactionFrame.pc.md) — Core transaction lifecycle: validation, fee processing, sequence numbers, signature checking, operation application, and Soroban resource fee handling
- [OperationFrame.pc.md](OperationFrame.pc.md) — Base class for all operation types; dispatches construction via `makeHelper` and delegates to type-specific `doApply`/`doCheckValid`
- [TransactionFrameBase.pc.md](TransactionFrameBase.pc.md) — Factory that constructs the correct transaction frame (regular or fee-bump) from a wire-format envelope
- [FeeBumpTransactionFrame.pc.md](FeeBumpTransactionFrame.pc.md) — Fee bump wrapper that delegates to an inner TransactionFrame; handles fee source signatures, validation, and Soroban refund forwarding
- [OfferExchange.pc.md](OfferExchange.pc.md) — Offer exchange engine for crossing order-book offers and liquidity pools, with protocol-era rounding strategies
- [ManageOfferOpFrameBase.pc.md](ManageOfferOpFrameBase.pc.md) — Shared base for ManageSellOffer, ManageBuyOffer, and CreatePassiveSellOffer with offer validation and exchange logic
- [TransactionUtils.pc.md](TransactionUtils.pc.md) — Utility functions for ledger entry construction, loading, balance/liability management, authorization checks, and asset conversion
- [MutableTransactionResult.pc.md](MutableTransactionResult.pc.md) — Mutable wrappers around TransactionResult XDR for tracking fee charges, refundable Soroban fees, and operation results

## Architecture

All operation types inherit from `OperationFrame`, which provides the `makeHelper` factory dispatching to concrete operation frames (e.g., `PaymentOpFrame`, `ManageSellOfferOpFrame`). Each operation frame implements `doCheckValid` for validation and `doApply` for ledger state mutation. Offer-related operations share a further base class `ManageOfferOpFrameBase`, and trust flag operations share `TrustFlagsOpFrameBase`. Transactions are wrapped in `TransactionFrame` (or `FeeBumpTransactionFrame` for fee bumps), which orchestrates the full lifecycle: signature verification via `SignatureChecker`, fee charging, sequence number checks, precondition evaluation, operation application, and metadata generation via `TransactionMeta`. Parallel Soroban transaction application is supported through `ParallelApplyStage` and `ParallelApplyUtils`.

## All Files

| File | Description |
|------|-------------|
| [AllowTrustOpFrame.pc.md](AllowTrustOpFrame.pc.md) | Sets authorization flags on a trustline (legacy; inherits from TrustFlagsOpFrameBase) |
| [BeginSponsoringFutureReservesOpFrame.pc.md](BeginSponsoringFutureReservesOpFrame.pc.md) | Establishes a sponsorship relationship for future reserve requirements |
| [BumpSequenceOpFrame.pc.md](BumpSequenceOpFrame.pc.md) | Bumps the source account's sequence number to a specified value |
| [ChangeTrustOpFrame.pc.md](ChangeTrustOpFrame.pc.md) | Creates, updates, or deletes a trustline for a non-native asset or liquidity pool |
| [ClaimClaimableBalanceOpFrame.pc.md](ClaimClaimableBalanceOpFrame.pc.md) | Claims a claimable balance entry, transferring the asset to the source account |
| [ClawbackClaimableBalanceOpFrame.pc.md](ClawbackClaimableBalanceOpFrame.pc.md) | Claws back a claimable balance entry on behalf of the asset issuer |
| [ClawbackOpFrame.pc.md](ClawbackOpFrame.pc.md) | Claws back a specified amount from a trustline on behalf of the asset issuer |
| [CreateAccountOpFrame.pc.md](CreateAccountOpFrame.pc.md) | Creates a new account with an initial XLM balance |
| [CreateClaimableBalanceOpFrame.pc.md](CreateClaimableBalanceOpFrame.pc.md) | Creates a claimable balance entry with a list of claimants and predicates |
| [CreatePassiveSellOfferOpFrame.pc.md](CreatePassiveSellOfferOpFrame.pc.md) | Creates a passive sell offer (delegates to ManageSellOfferOpFrame with passive flag) |
| [EndSponsoringFutureReservesOpFrame.pc.md](EndSponsoringFutureReservesOpFrame.pc.md) | Ends a sponsorship relationship established by BeginSponsoringFutureReserves |
| [EventManager.pc.md](EventManager.pc.md) | Manages SAC event emission (transfer, mint, burn, clawback) for classic and Soroban operations |
| [ExtendFootprintTTLOpFrame.pc.md](ExtendFootprintTTLOpFrame.pc.md) | Soroban operation that extends TTL of contract data/code entries and charges rent fees |
| [FeeBumpTransactionFrame.pc.md](FeeBumpTransactionFrame.pc.md) | Fee bump transaction wrapper; delegates to inner TransactionFrame with fee source handling |
| [InflationOpFrame.pc.md](InflationOpFrame.pc.md) | Distributes newly minted XLM plus fees to top vote-getting accounts (disabled since protocol v12) |
| [InvokeHostFunctionOpFrame.pc.md](InvokeHostFunctionOpFrame.pc.md) | Soroban smart contract invocation: footprint reads, host function call, storage changes, and resource metering |
| [LiquidityPoolDepositOpFrame.pc.md](LiquidityPoolDepositOpFrame.pc.md) | Deposits reserves into a constant-product liquidity pool, minting pool shares |
| [LiquidityPoolWithdrawOpFrame.pc.md](LiquidityPoolWithdrawOpFrame.pc.md) | Redeems pool shares to withdraw proportional reserves from a liquidity pool |
| [LumenEventReconciler.pc.md](LumenEventReconciler.pc.md) | Reconciles XLM balance changes into mint/burn events for pre-protocol-8 operations |
| [ManageBuyOfferOpFrame.pc.md](ManageBuyOfferOpFrame.pc.md) | Buy-side offer operation with inverted price; delegates to ManageOfferOpFrameBase |
| [ManageDataOpFrame.pc.md](ManageDataOpFrame.pc.md) | Creates, updates, or deletes a named data entry on the source account |
| [ManageOfferOpFrameBase.pc.md](ManageOfferOpFrameBase.pc.md) | Shared base for offer operations: validation, exchange, and ledger-update logic |
| [ManageSellOfferOpFrame.pc.md](ManageSellOfferOpFrame.pc.md) | Sell-side offer operation; delegates to ManageOfferOpFrameBase |
| [MergeOpFrame.pc.md](MergeOpFrame.pc.md) | Deletes the source account and transfers its XLM balance to a destination |
| [MutableTransactionResult.pc.md](MutableTransactionResult.pc.md) | Mutable wrappers around TransactionResult for fee charges, Soroban refunds, and operation results |
| [OfferExchange.pc.md](OfferExchange.pc.md) | DEX offer exchange engine for crossing order-book offers and liquidity pools |
| [OperationFrame.pc.md](OperationFrame.pc.md) | Base class for all operations; factory dispatch, signature/support validation |
| [ParallelApplyStage.pc.md](ParallelApplyStage.pc.md) | Iterator over ApplyStage clusters for parallel transaction application |
| [ParallelApplyUtils.pc.md](ParallelApplyUtils.pc.md) | Multi-layered ledger state management for parallel Soroban transaction application (CAP-0063) |
| [PathPaymentOpFrameBase.pc.md](PathPaymentOpFrameBase.pc.md) | Shared base for path payments: issuer checks, DEX conversion, balance updates |
| [PathPaymentStrictReceiveOpFrame.pc.md](PathPaymentStrictReceiveOpFrame.pc.md) | Delivers an exact destination amount, converting backwards through the DEX path |
| [PathPaymentStrictSendOpFrame.pc.md](PathPaymentStrictSendOpFrame.pc.md) | Sends an exact source amount through a conversion path with a minimum destination guarantee |
| [PaymentOpFrame.pc.md](PaymentOpFrame.pc.md) | Simple payment; delegates to PathPaymentStrictReceive with no path |
| [RestoreFootprintOpFrame.pc.md](RestoreFootprintOpFrame.pc.md) | Soroban operation that restores archived persistent contract entries and charges rent fees |
| [RevokeSponsorshipOpFrame.pc.md](RevokeSponsorshipOpFrame.pc.md) | Transfers, establishes, or removes sponsorship of ledger entries and signers |
| [SetOptionsOpFrame.pc.md](SetOptionsOpFrame.pc.md) | Configures account settings: inflation destination, auth flags, home domain, thresholds, and signers |
| [SetTrustLineFlagsOpFrame.pc.md](SetTrustLineFlagsOpFrame.pc.md) | Sets or clears authorization and clawback flags on a trustline (inherits TrustFlagsOpFrameBase) |
| [SignatureChecker.pc.md](SignatureChecker.pc.md) | Validates transaction signatures against signers, accumulating weight until threshold is met |
| [SignatureUtils.pc.md](SignatureUtils.pc.md) | Utility functions for creating and verifying decorated signatures (ed25519, hash-x, signed payload) |
| [SponsorshipUtils.pc.md](SponsorshipUtils.pc.md) | Sponsorship lifecycle management: feasibility checks, reserve accounting, and transfers |
| [TransactionBridge.pc.md](TransactionBridge.pc.md) | Bridge utilities for accessing/mutating envelope fields across V0, V1, and fee-bump types |
| [TransactionFrame.pc.md](TransactionFrame.pc.md) | Core transaction lifecycle: validation, fees, sequence numbers, signatures, and operation application |
| [TransactionFrameBase.pc.md](TransactionFrameBase.pc.md) | Factory method constructing the correct frame type from a wire-format envelope |
| [TransactionMeta.pc.md](TransactionMeta.pc.md) | Builds transaction metadata (v2/v3/v4) including ledger changes, Soroban events, and restoration meta |
| [TransactionSQL.pc.md](TransactionSQL.pc.md) | Database-backed serialization of transaction sets, results, and meta into checkpoint files |
| [TransactionUtils.pc.md](TransactionUtils.pc.md) | Ledger entry construction, balance/liability management, authorization, and asset conversion utilities |
| [TrustFlagsOpFrameBase.pc.md](TrustFlagsOpFrameBase.pc.md) | Shared base for AllowTrust and SetTrustLineFlags: authorization validation, flag calculation, and offer cleanup |
