## Pseudocode: stellar-core/src/transactions/PathPaymentStrictSendOpFrame.cpp

Path payment operation that sends an exact amount of a source
asset through a conversion path, requiring that at least
`destMin` of the destination asset is received.

### isOpSupported

```
@version(≥12):
  → true
@version(<12):
  → false
```

### doCheckValid

```
GUARD sendAmount ≤ 0 OR destMin ≤ 0
  → MALFORMED
GUARD sendAsset is not valid
  → MALFORMED
GUARD destAsset is not valid
  → MALFORMED
for each asset in path:
  GUARD asset is not valid
    → MALFORMED
→ true
```

### doApply

```
set result = SUCCESS

bypassIssuerCheck = shouldBypassIssuerCheck(path)

if not bypassIssuerCheck:
  GUARD destination account does not exist
    → NO_DESTINATION

if not updateSourceBalance(sendAmount,
                           bypassIssuerCheck, true):
  → false

"build the full path to the destination,
 ending with destAsset"
fullPath = path + [destAsset]

"Walk the path"
sendAsset = sourceAsset
maxAmountSend = sendAmount

for each recvAsset in fullPath:
  if recvAsset == sendAsset:
    continue

  if not checkIssuer(recvAsset):
    → false

  offersCrossed = result.offers.size()
  "offersCrossed will never be bigger than INT64_MAX"
  maxOffersToCross = getMaxOffersToCross()
                     - offersCrossed

  amountSend = 0
  amountRecv = 0
  if not convert(sendAsset, maxAmountSend,
                 amountSend, recvAsset, INT64_MAX,
                 amountRecv,
                 STRICT_SEND, offerTrail):
    → false

  maxAmountSend = amountRecv
  sendAsset = recvAsset

  "add offers that got taken on the way"
  append offerTrail to result.offers

GUARD maxAmountSend < destMin
  → UNDER_DESTMIN

if not updateDestBalance(maxAmountSend,
                         bypassIssuerCheck):
  → false

result.last = SimplePaymentResult(
  destID, destAsset, maxAmountSend)

emit claim-atom events for crossed offers
emit transfer event for source → destination

→ true
```

**Calls**: [shouldBypassIssuerCheck](PathPaymentOpFrameBase.pc.md#shouldBypassIssuerCheck), [updateSourceBalance](PathPaymentOpFrameBase.pc.md#updateSourceBalance), [checkIssuer](PathPaymentOpFrameBase.pc.md#checkIssuer), [convert](PathPaymentOpFrameBase.pc.md#convert), [updateDestBalance](PathPaymentOpFrameBase.pc.md#updateDestBalance)

### checkTransfer

```
→ (maxSend == amountSend)
```

NOTE: Strict-send requires exactly the send amount
is consumed, unlike strict-receive which checks the
receive side.

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 80     | 62         |
| Functions     | 17     | 4          |

NOTE: 13 functions omitted are trivial accessors and
result-code setters.
