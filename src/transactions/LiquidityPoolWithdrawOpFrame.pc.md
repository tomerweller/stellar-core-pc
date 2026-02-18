## Pseudocode: stellar-core/src/transactions/LiquidityPoolWithdrawOpFrame.cpp

Implements the LiquidityPoolWithdraw operation which redeems pool share tokens to withdraw a proportional amount of both reserve assets from a constant-product liquidity pool.

### isOpSupported

```
isOpSupported(header):
  -> protocolVersion >= 18
     and !isPoolWithdrawalDisabled(header)
```

### tryAddAssetBalance

```
tryAddAssetBalance(ltx, res, header, asset,
                   minAmount, amount):
  GUARD amount < minAmount
    -> LIQUIDITY_POOL_WITHDRAW_UNDER_MINIMUM

  if asset is native:
    sourceAccount = loadSourceAccount()
    GUARD !addBalance(sourceAccount, amount)
      -> LIQUIDITY_POOL_WITHDRAW_LINE_FULL
  else:
    trustline = loadTrustLine(sourceID, asset)
    "trustline should exist if pool exists;
     should be at least authorized to maintain
     liabilities since deauthorized trustlines
     get their balance pulled from pool"
    GUARD !trustline.addBalance(header, amount)
      -> LIQUIDITY_POOL_WITHDRAW_LINE_FULL

  -> true
```

### doApply

```
doApply(app, ltx, res, opMeta):
  tlPool = loadPoolShareTrustLine(
    sourceID, op.liquidityPoolID)
  GUARD !tlPool
    -> LIQUIDITY_POOL_WITHDRAW_NO_TRUST

  GUARD availableBalance(tlPool) < op.amount
    -> LIQUIDITY_POOL_WITHDRAW_UNDERFUNDED

  poolEntry = loadLiquidityPool(op.liquidityPoolID)
  cp = poolEntry.body.constantProduct

  amountA = getPoolWithdrawalAmount(
    op.amount, cp.totalPoolShares, cp.reserveA)
  if !tryAddAssetBalance(ltx, res, header,
       cp.params.assetA, op.minAmountA, amountA):
    -> false

  amountB = getPoolWithdrawalAmount(
    op.amount, cp.totalPoolShares, cp.reserveB)
  if !tryAddAssetBalance(ltx, res, header,
       cp.params.assetB, op.minAmountB, amountB):
    -> false

  MUTATE tlPool balance -= op.amount
  MUTATE cp totalPoolShares -= op.amount
  MUTATE cp reserveA -= amountA
  MUTATE cp reserveB -= amountB

  emit transfer event(assetA, pool -> source,
                      amountA)
  emit transfer event(assetB, pool -> source,
                      amountB)

  -> LIQUIDITY_POOL_WITHDRAW_SUCCESS
```

**Calls**: [tryAddAssetBalance](#tryaddassetbalance), [eventForTransferWithIssuerCheck](EventManager.pc.md#eventfortransferwithissuercheck)

### doCheckValid

```
doCheckValid(ledgerVersion, res):
  GUARD op.amount <= 0
     or op.minAmountA < 0
     or op.minAmountB < 0
    -> LIQUIDITY_POOL_WITHDRAW_MALFORMED
  -> true
```

### insertLedgerKeysToPrefetch

```
insertLedgerKeysToPrefetch(keys):
  add liquidityPoolKey(op.liquidityPoolID)
  add poolShareTrustLineKey(sourceID,
                            op.liquidityPoolID)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~130   | ~65        |
| Functions     | 6      | 6          |
