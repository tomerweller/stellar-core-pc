## Pseudocode: stellar-core/src/transactions/PaymentOpFrame.cpp

Implements the Payment operation by delegating to PathPaymentStrictReceive with identical send/dest asset and no path, then mapping the result code back.

### doCheckValid

```
GUARD amount <= 0                → MALFORMED
GUARD !isAssetValid(asset, ver)  → MALFORMED
```

### doApply

```
ledgerVersion = loadHeader().ledgerVersion
destID = toAccountID(destination)

"if sending to self XLM directly, just mark as
 success, else we need at least to check trustlines"
"in ledger version 2 it would work for any asset type"
@version(≥3):
  instantSuccess = (destID == sourceID)
    AND (asset.type == NATIVE)
@version(<3):
  instantSuccess = (destID == sourceID)

if instantSuccess:
  emit transfer event
  → SUCCESS

"build a pathPaymentOp"
ppOp = PathPaymentStrictReceiveOp:
  sendAsset   = asset
  destAsset   = asset
  destAmount  = amount
  sendMax     = amount
  destination = destination

ppResult = ppayment.doCheckValid(ledgerVersion)
  AND ppayment.doApply(app, ltx)

if !ppResult:
  ASSERT: ppRes.code == opINNER
  map PathPaymentStrictReceive code to Payment code:
    UNDERFUNDED         → UNDERFUNDED
    SRC_NOT_AUTHORIZED  → SRC_NOT_AUTHORIZED
    SRC_NO_TRUST        → SRC_NO_TRUST
    NO_DESTINATION      → NO_DESTINATION
    NO_TRUST            → NO_TRUST
    NOT_AUTHORIZED      → NOT_AUTHORIZED
    LINE_FULL           → LINE_FULL
    NO_ISSUER           → NO_ISSUER
    default             → abort
  → mapped error code

ASSERT: ppRes inner code ==
  PATH_PAYMENT_STRICT_RECEIVE_SUCCESS

→ SUCCESS
```

**Calls**: [PathPaymentStrictReceiveOpFrame.doApply](PathPaymentStrictReceiveOpFrame.pc.md#doapply)

### insertLedgerKeysToPrefetch

```
keys += accountKey(destID)
if asset.type != NATIVE:
  keys += trustlineKey(destID, asset)
  keys += trustlineKey(sourceID, asset)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~45 |
| Functions | 3 | 3 |
