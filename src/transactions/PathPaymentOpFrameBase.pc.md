## Pseudocode: stellar-core/src/transactions/PathPaymentOpFrameBase.cpp

Base class for path payment operations (strict send and strict receive). Provides shared logic for issuer checks, DEX conversion, and source/destination balance updates.

### getDestID

```
→ toAccountID(getDestMuxedAccount())
```

### insertLedgerKeysToPrefetch

```
destID = getDestID()
keys += accountKey(destID)

if destAsset is not native:
  keys += trustlineKey(destID, destAsset)
if sourceAsset is not native:
  keys += trustlineKey(sourceID, sourceAsset)
```

### isDexOperation

```
→ path is non-empty OR sourceAsset != destAsset
```

### checkIssuer

```
if asset is not native:
  @version(<13):
    if loadAccount(issuer) fails:
      → setResultNoIssuer(asset), false
→ true
```

### convert

```
ASSERT: offerTrail is empty
ASSERT: sendAsset != recvAsset

"sendAsset -> recvAsset"
r = convertWithOffersAndPools(
  sendAsset, maxSend, amountSend,
  recvAsset, maxRecv, amountRecv,
  round,
  filter: if offer.sellerID == sourceID
    → eStopCrossSelf,
  offerTrail, maxOffersToCross)

ASSERT: amountSend >= 0 AND amountRecv >= 0

switch r:
  eFilterStopCrossSelf:
    → setResultOfferCrossSelf, false
  eOK:
    if checkTransfer(maxSend, amountSend,
                     maxRecv, amountRecv):
      break
    // fall through
  ePartial:
    → setResultTooFewOffers, false
  eCrossedTooMany:
    → opEXCEEDED_WORK_LIMIT, false

→ true
```

**Calls**: [checkTransfer](PathPaymentStrictReceiveOpFrame.pc.md#checktransfer)

### shouldBypassIssuerCheck

```
"if the payment doesn't involve intermediate
 accounts and the destination is the issuer
 we don't bother checking if the destination
 account even exist so that it's always possible
 to send credits back to its issuer"
→ destAsset is non-native
  AND path is empty
  AND sourceAsset == destAsset
  AND issuer(destAsset) == destID
```

### updateSourceBalance

```
if sourceAsset is native:
  @version(≥8):
    sourceAccount = loadAccount(sourceID)
    GUARD !sourceAccount → MALFORMED
  @version(<8):
    sourceAccount = loadSourceAccount()

  GUARD amount > getAvailableBalance(sourceAccount)
                              → UNDERFUNDED

  ASSERT: doesSourceAccountExist
  ok = addBalance(sourceAccount, -amount)
  ASSERT: ok

else:
  if !bypassIssuerCheck:
    GUARD !checkIssuer(asset) → false

  sourceLine = loadTrustLine(sourceID, asset)
  GUARD !sourceLine           → SRC_NO_TRUST
  GUARD !sourceLine.isAuthorized
                              → SRC_NOT_AUTHORIZED
  GUARD !sourceLine.addBalance(-amount)
                              → UNDERFUNDED

→ true
```

**Calls**: [checkIssuer](#checkissuer)

### updateDestBalance

```
destID = getDestID()

if destAsset is native:
  destination = loadAccount(destID)
  GUARD !addBalance(destination, amount):
    @version(≥11):
      → LINE_FULL
    @version(<11):
      → MALFORMED

else:
  if !bypassIssuerCheck:
    GUARD !checkIssuer(asset) → false

  destLine = loadTrustLine(destID, destAsset)
  GUARD !destLine             → DEST_NO_TRUST
  GUARD !destLine.isAuthorized
                              → DEST_NOT_AUTHORIZED
  GUARD !destLine.addBalance(amount)
                              → LINE_FULL

→ true
```

**Calls**: [checkIssuer](#checkissuer)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~170 | ~100 |
| Functions | 8 | 8 |
