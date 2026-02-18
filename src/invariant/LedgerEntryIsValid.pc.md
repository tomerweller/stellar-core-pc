## Pseudocode: stellar-core/src/invariant/LedgerEntryIsValid.cpp

Validates structural correctness of every modified ledger entry after
each operation. Checks type-specific constraints (balances, limits,
flags, ordering, immutability) and protocol-version-gated extensions.

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  currLedgerSeq = ltxDelta.header.current.ledgerSeq
  GUARD currLedgerSeq > INT32_MAX
    → error "ledgerSeq exceeds limits"

  ver = ltxDelta.header.current.ledgerVersion
  for each entryDelta in ltxDelta.entry:
    if entryDelta.current is null:
      continue
    s = checkIsValid(entryDelta.current,
      entryDelta.previous, currLedgerSeq, ver)
    GUARD s not empty → s + entry.toString()

  → success
```

**Calls**: [checkIsValid (LedgerEntry)](#checkisvalid-ledgerentry)

### checkIsValid (LedgerEntry)

```
checkIsValid(le, previous, ledgerSeq, version):
  GUARD le.lastModifiedLedgerSeq != ledgerSeq
    → error "lastModifiedLedgerSeq mismatch"

  @version(<14):
    GUARD le.ext.v == 1
      → "v1 extension before protocol version 14"

  switch le.data.type:
    case ACCOUNT:
      → checkIsValid(le.data.account, version)
    case TRUSTLINE:
      → checkIsValid(le.data.trustLine,
          previous, version)
    case OFFER:
      → checkIsValid(le.data.offer, version)
    case DATA:
      → checkIsValid(le.data.data, version)
    case CLAIMABLE_BALANCE:
      GUARD le.ext.v != 1
            OR NOT le.ext.v1.sponsoringID
        → "ClaimableBalance is not sponsored"
      → checkIsValid(le.data.claimableBalance,
          previous, version)
    case LIQUIDITY_POOL:
      GUARD le.ext.v != 0
        → "LiquidityPool is sponsored"
      → checkIsValid(le.data.liquidityPool,
          previous, version)
    case CONTRACT_DATA:
      → checkIsValid(le.data.contractData,
          previous, version)
    case CONTRACT_CODE:
      → checkIsValid(le.data.contractCode,
          previous, version)
    case CONFIG_SETTING:
      → checkIsValid(le.data.configSetting,
          previous, version)
    case TTL:
      → checkIsValid(le.data.ttl,
          previous, version)
    default:
      → "invalid type"
```

### checkIsValid (AccountEntry)

```
checkIsValid(ae, version):
  GUARD ae.balance < 0
    → "balance is negative"
  GUARD ae.seqNum < 0
    → "seqNum is negative"
  GUARD ae.numSubEntries > INT32_MAX
    → "numSubEntries exceeds limit"
  GUARD NOT accountFlagIsValid(ae.flags, version)
    → "flags are invalid"
  GUARD NOT isStringValid(ae.homeDomain)
    → "homeDomain is invalid"
  GUARD signers not strictly increasing by key
    → "signers are not strictly increasing"

  @version(>=10):
    GUARD any signer has weight > UINT8_MAX
          or weight == 0
      → "signers have invalid weights"

  if hasAccountEntryExtV2(ae):
    @version(<14):
      → "v2 extension before protocol version 14"
    GUARD signers.size
          != extV2.signerSponsoringIDs.size
      → "signers not paired with"
        " signerSponsoringIDs"

    @version(>=18):
      GUARD ae.numSubEntries
            > UINT32_MAX - extV2.numSponsoring
        → "numSubEntries + numSponsoring overflow"

  → success
```

### checkIsValid (TrustLineEntry)

```
checkIsValid(tl, previous, version):
  GUARD tl.asset.type == NATIVE
    → "asset is native"
  GUARD NOT isAssetValid(tl.asset, version)
    → "asset is invalid"
  GUARD tl.asset.type == POOL_SHARE
        AND tl.ext.v == 1
        AND (liabilities.buying != 0
             OR liabilities.selling != 0)
    → "Pool share TrustLine has liabilities"

  if hasTrustLineEntryExtV2(tl):
    @version(<18):
      → "v2 extension before protocol version 18"
    GUARD tl.ext.v1.ext.v2
          .liquidityPoolUseCount < 0
      → "liquidityPoolUseCount is negative"

  GUARD tl.balance < 0
    → "balance is negative"
  GUARD tl.limit <= 0
    → "limit is not positive"
  GUARD tl.balance > tl.limit
    → "balance exceeds limit"
  GUARD NOT trustLineFlagIsValid(tl.flags, version)
    → "flags are invalid"
  GUARD previous exists
        AND NOT isClawbackEnabledOnTrustline(
          previous.trustLine)
        AND isClawbackEnabledOnTrustline(tl)
    → "clawback flag was enabled"

  → success
```

### checkIsValid (OfferEntry)

```
checkIsValid(oe, version):
  GUARD oe.offerID <= 0
    → "offerID must be positive"
  GUARD NOT isAssetValid(oe.selling, version)
    → "selling asset is invalid"
  GUARD NOT isAssetValid(oe.buying, version)
    → "buying asset is invalid"
  GUARD oe.amount <= 0
    → "amount is not positive"
  GUARD oe.price.n <= 0 OR oe.price.d < 1
    → "price is invalid"
  GUARD (oe.flags AND NOT MASK_OFFERENTRY_FLAGS)
        != 0
    → "flags are invalid"
  → success
```

### checkIsValid (DataEntry)

```
checkIsValid(de, version):
  GUARD de.dataName.size == 0
    → "dataName is empty"
  GUARD NOT isStringValid(de.dataName)
    → "dataName is invalid"
  → success
```

### Helper: validatePredicate

```
validatePredicate(pred, depth):
  GUARD depth > 4 → false

  switch pred.type:
    case UNCONDITIONAL:
      → true
    case AND:
      GUARD andPredicates.size != 2 → false
      → validatePredicate(andPredicates[0],
          depth + 1)
        AND validatePredicate(andPredicates[1],
          depth + 1)
    case OR:
      GUARD orPredicates.size != 2 → false
      → validatePredicate(orPredicates[0],
          depth + 1)
        AND validatePredicate(orPredicates[1],
          depth + 1)
    case NOT:
      GUARD notPredicate is null → false
      → validatePredicate(notPredicate,
          depth + 1)
    case BEFORE_ABSOLUTE_TIME:
      → pred.absBefore >= 0
    default:
      → false
```

### checkIsValid (ClaimableBalanceEntry)

```
checkIsValid(cbe, previous, version):
  @version(<17):
    GUARD cbe.ext.v == 1
      → "v1 extension before protocol version 17"

  GUARD isClawbackEnabledOnClaimableBalance(cbe)
        AND cbe.asset.type == NATIVE
    → "clawback set on native balance"
  GUARD NOT claimableBalanceFlagIsValid(cbe)
    → "flags are invalid"

  if previous exists:
    ASSERT: previous.data.type == CLAIMABLE_BALANCE
    GUARD cbe != previous.claimableBalance
      → "cannot be modified"

  GUARD cbe.claimants empty
    → "claimants is empty"
  GUARD NOT isAssetValid(cbe.asset, version)
    → "asset is invalid"
  GUARD cbe.amount <= 0
    → "amount is not positive"

  for each claimant in cbe.claimants:
    GUARD NOT validatePredicate(
      claimant.v0.predicate, 1)
      → "claimant is invalid"

  → success
```

**Calls**: [validatePredicate](#helper-validatepredicate)

### checkIsValid (LiquidityPoolEntry)

```
checkIsValid(lp, previous, version):
  @version(<18):
    → "only valid from V18"
  GUARD lp.body.type != CONSTANT_PRODUCT
    → "type must be constant product"

  cp = lp.body.constantProduct
  GUARD NOT isAssetValid(cp.params.assetA, version)
    → "assetA is invalid"
  GUARD NOT isAssetValid(cp.params.assetB, version)
    → "assetB is invalid"
  GUARD NOT (cp.params.assetA < cp.params.assetB)
    → "assets are in invalid order"
  GUARD cp.params.fee != 30
    → "fee is not 30 basis points"
  GUARD cp.reserveA < 0
    → "reserveA is negative"
  GUARD cp.reserveB < 0
    → "reserveB is negative"
  GUARD cp.totalPoolShares < 0
    → "totalPoolShares is negative"
  GUARD cp.poolSharesTrustLineCount < 0
    → "poolSharesTrustLineCount is negative"

  if previous exists:
    GUARD previous.data.type != LIQUIDITY_POOL
      → "used to be of different type"
    GUARD lpPrev.body.type != lp.body.type
      → "body changed type"
    GUARD lpPrev.body.constantProduct.params
          != lp.body.constantProduct.params
      → "parameters changed"

  → success
```

### checkIsValid (ContractDataEntry)

```
checkIsValid(cde, previous, version):
  "Lumen contract validation"
  if cde.contract.type == CONTRACT
     AND contractId == lumenContractID:
    if cde.key.type == VEC AND vec not empty
       AND vec[0] == balanceSymbol:
      GUARD cde.durability != PERSISTENT
        → "Balance entry must be persistent"
      GUARD val.type != MAP OR map empty
        → "val must be a populated Map"
      amountEntry = val.map[0]
      GUARD amountEntry.key != amountSymbol
        → "amount symbol is incorrect"
      GUARD amountEntry.val.type != I128
        → "amount must be a I128"
      lo = amountEntry.val.i128.lo
      hi = amountEntry.val.i128.hi
      GUARD lo > INT64_MAX OR hi > 0
        → "amount is invalid"
  → success
```

### checkIsValid (ContractCodeEntry)

```
checkIsValid(cce, previous, version):
  GUARD sha256(cce.code) != cce.hash
    → "code doesn't match hash"
  GUARD previous is null → success
  GUARD previous.data.type != CONTRACT_CODE
    → "used to be of different type"
  GUARD cce.hash != prevCode.hash
    → "hash modified"
  GUARD cce.code != prevCode.code
    → "code modified"
  → success
```

### checkIsValid (ConfigSettingEntry)

```
checkIsValid(cfg, previous, version):
  "ConfigSettingEntry is not affected on operation"
  "apply path, so invariants will not be checked"
  → success
```

### checkIsValid (TTLEntry)

```
checkIsValid(te, previous, version):
  GUARD previous is null → success
  GUARD previous.data.type != TTL
    → "used to be of different type"
  GUARD previous.ttl.keyHash != te.keyHash
    → "keyHash modified"
  GUARD previous.ttl.liveUntilLedgerSeq
        > te.liveUntilLedgerSeq
    → "liveUntilLedgerSeq decreased"
  → success
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~500   | ~250       |
| Functions     | 14     | 14         |
