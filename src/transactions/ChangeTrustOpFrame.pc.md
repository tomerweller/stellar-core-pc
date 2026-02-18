## Pseudocode: stellar-core/src/transactions/ChangeTrustOpFrame.cpp

### doCheckValid

```
GUARD limit < 0                          → MALFORMED
GUARD !isAssetValid(line, ledgerVersion) → MALFORMED

@version(≥10):
  GUARD line.type == NATIVE              → MALFORMED

@version(≥16):
  GUARD isIssuer(sourceID, line)         → MALFORMED
```

### doApply

```
ASSERT: line.type != NATIVE

@version(≥3):
  "since version 3 it is not allowed to use
  CHANGE_TRUST on self"
  GUARD isIssuer(sourceID, line)
                          → SELF_NOT_ALLOWED
@version(<3):
  if isIssuer(sourceID, line):
    GUARD limit < INT64_MAX   → INVALID_LIMIT
    GUARD !loadAccount(sourceID) → NO_ISSUER
    → true (early return)

tlAsset = changeTrustAssetToTrustLineAsset(line)
trustLine = load(trustlineKey(sourceID, tlAsset))

if trustLine exists:
  "modifying an old trustline"
  GUARD limit < getMinimumLimit(trustLine)
                              → INVALID_LIMIT

  if limit == 0:
    "deleting a trustline"
    isPoolShare = asset.type == POOL_SHARE

    GUARD !isPoolShare
      AND hasTrustLineEntryExtV2
      AND liquidityPoolUseCount != 0
                              → CANNOT_DELETE

    sourceAccount = loadSourceAccount()
    removeEntryWithPossibleSponsorship(trustLine,
      sourceAccount)
    erase trustLine
    managePoolOnDeletedTrustLine(tlAsset)
  else:
    if line.type != POOL_SHARE:
      GUARD !loadAccount(issuer)  → NO_ISSUER
    MUTATE trustLine limit = limit

  → SUCCESS

else:
  "new trust line"
  GUARD limit == 0            → INVALID_LIMIT

  tl = new TRUSTLINE
  tl.accountID = sourceID
  tl.asset = tlAsset
  tl.limit = limit
  tl.balance = 0

  if line.type != POOL_SHARE:
    issuer = loadAccount(issuer)
    GUARD !issuer             → NO_ISSUER
    if !isAuthRequired(issuer):
      tl.flags = AUTHORIZED_FLAG
    if isClawbackEnabledOnAccount(issuer):
      tl.flags |= TRUSTLINE_CLAWBACK_ENABLED_FLAG

  GUARD !tryManagePoolOnNewTrustLine(tlAsset)
                              → (propagated error)

  sourceAccount = loadSourceAccount()
  switch createEntryWithPossibleSponsorship(tl,
    sourceAccount):
    SUCCESS     → continue
    LOW_RESERVE → CHANGE_TRUST_LOW_RESERVE
    TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
    TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING

  create(tl)
  → SUCCESS
```

**Calls**: [tryManagePoolOnNewTrustLine](#helper-trymanagepoolonnewtrustline) | [managePoolOnDeletedTrustLine](#helper-managepoolondeletedtrustline) | [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### Helper: tryManagePoolOnNewTrustLine

```
if tlAsset.type != POOL_SHARE:
  → true

cpParams = line.liquidityPool.constantProduct
GUARD !tryIncrementPoolUseCount(assetA)
  OR  !tryIncrementPoolUseCount(assetB)
                              → false (propagated)

pool = loadLiquidityPool(tlAsset.poolID)
if pool exists:
  ASSERT: poolSharesTrustLineCount < INT64_MAX
  MUTATE pool poolSharesTrustLineCount += 1
else:
  create new LIQUIDITY_POOL:
    reserveA = 0, reserveB = 0
    totalPoolShares = 0
    poolSharesTrustLineCount = 1
    params = cpParams

→ true
```

**Calls**: [tryIncrementPoolUseCount](#helper-tryincrementpoolusecount)

### Helper: tryIncrementPoolUseCount

```
if isIssuer(sourceID, asset) OR asset.type == NATIVE:
  → true

trustLine = load(trustlineKey(sourceID, asset))
GUARD !trustLine              → TRUST_LINE_MISSING
GUARD !isAuthorizedToMaintainLiabilities(trustLine)
                              → NOT_AUTH_MAINTAIN_LIABILITIES
ASSERT: liquidityPoolUseCount < INT32_MAX
MUTATE trustLine liquidityPoolUseCount += 1
→ true
```

### Helper: managePoolOnDeletedTrustLine

```
if tlAsset.type != POOL_SHARE:
  return

cpParams = line.liquidityPool.constantProduct
decrementLiquidityPoolUseCount(assetA, sourceID)
decrementLiquidityPoolUseCount(assetB, sourceID)

pool = loadLiquidityPool(tlAsset.poolID)
ASSERT: pool exists
decrementPoolSharesTrustLineCount(pool)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~250 | ~100 |
| Functions | 6 | 6 |
