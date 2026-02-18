## Pseudocode: stellar-core/src/transactions/PathPaymentStrictReceiveOpFrame.cpp

Implements the strict-receive path payment: delivers an exact destination amount, walking the path backwards from destination to source, converting through the DEX.

### doCheckValid

```
GUARD destAmount <= 0 OR sendMax <= 0
                              → MALFORMED
GUARD sendAsset is invalid OR destAsset is invalid
                              → MALFORMED
for each asset in path:
  GUARD asset is invalid      → MALFORMED

→ true
```

### doApply

```
setResultSuccess()

@version(<8):
  doesSourceAccountExist =
    loadAccountWithoutRecord(sourceID) exists
@version(≥8):
  doesSourceAccountExist = true

bypassIssuerCheck = shouldBypassIssuerCheck(path)

if !bypassIssuerCheck:
  GUARD !loadAccount(destID)  → NO_DESTINATION

GUARD !updateDestBalance(destAmount,
  bypassIssuerCheck)          → false

record last = SimplePaymentResult(
  destID, destAsset, destAmount)

"build the full path from the destination,
 ending with sendAsset"
fullPath = path reversed + sourceAsset

"Walk the path"
recvAsset = destAsset
maxAmountRecv = destAmount
for each sendAsset in fullPath:
  if recvAsset == sendAsset:
    continue

  GUARD !checkIssuer(sendAsset) → false

  @version(≥FIRST_PROTOCOL_SUPPORTING_OPERATION_LIMITS):
    offersCrossed = result.offers.size
    maxOffersToCross = getMaxOffersToCross()
      - offersCrossed
  @version(<FIRST_PROTOCOL_SUPPORTING_OPERATION_LIMITS):
    maxOffersToCross = INT64_MAX

  amountSend = 0
  amountRecv = 0
  GUARD !convert(sendAsset, INT64_MAX, amountSend,
    recvAsset, maxAmountRecv, amountRecv,
    STRICT_RECEIVE, offerTrail) → false

  maxAmountRecv = amountSend
  recvAsset = sendAsset

  "insert in front to match the path's order"
  prepend offerTrail to result.offers

GUARD maxAmountRecv > sendMax
                              → OVER_SENDMAX

GUARD !updateSourceBalance(maxAmountRecv,
  bypassIssuerCheck,
  doesSourceAccountExist)     → false

→ true
```

**Calls**: [shouldBypassIssuerCheck](PathPaymentOpFrameBase.pc.md#shouldbypassissuercheck) | [updateDestBalance](PathPaymentOpFrameBase.pc.md#updatedestbalance) | [checkIssuer](PathPaymentOpFrameBase.pc.md#checkissuer) | [convert](PathPaymentOpFrameBase.pc.md#convert) | [updateSourceBalance](PathPaymentOpFrameBase.pc.md#updatesourcebalance)

### checkTransfer

```
→ maxRecv == amountRecv
```

NOTE: Strict receive requires the exact destination amount was received.

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~130 | ~60 |
| Functions | 3 (+13 result setters) | 3 |

NOTE: 13 result-code setter functions are omitted as boilerplate.
