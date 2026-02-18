## Pseudocode: stellar-core/src/invariant/ConservationOfLumens.cpp

Verifies that lumens are conserved across operations: the total
change in account balances, claimable balances, liquidity pool
reserves, and Stellar Asset Contract balances must equal zero
(or match inflation payouts for INFLATION operations).

### Helper: calculateDeltaBalance

```
calculateDeltaBalance(lumenContractInfo,
                      current, previous):
  ASSERT: current or previous exists
  let = (current ?? previous).data.type

  switch let:
    case ACCOUNT:
      → (current ? current.account.balance : 0)
        - (previous ? previous.account.balance : 0)

    case CLAIMABLE_BALANCE:
      asset = (current ?? previous)
        .claimableBalance.asset
      GUARD asset.type != NATIVE → 0
      → (current ? current.claimableBalance.amount : 0)
        - (previous ? previous.claimableBalance.amount
           : 0)

    case LIQUIDITY_POOL:
      currentBody = current?.liquidityPool
        .body.constantProduct
      previousBody = previous?.liquidityPool
        .body.constantProduct
      assetA = (currentBody ?? previousBody).params.assetA
      assetB = (currentBody ?? previousBody).params.assetB

      delta = 0
      if assetA.type == NATIVE:
        delta += (currentBody ? currentBody.reserveA : 0)
          - (previousBody ? previousBody.reserveA : 0)
      if assetB.type == NATIVE:
        delta += (currentBody ? currentBody.reserveB : 0)
          - (previousBody ? previousBody.reserveB : 0)
      → delta

    case CONTRACT_DATA:
      contractData = (current ?? previous).contractData
      GUARD contract.type != CONTRACT
            OR contractId != lumenContractID
            OR key.type != VEC
            OR key.vec empty
        → 0

      "The balanceSymbol should be the first"
      "entry in the SCVec"
      GUARD key.vec[0] != balanceSymbol → 0

      getAmount(entry):
        if entry is null: → 0
        val = entry.contractData.val
        if val.type == MAP AND map not empty:
          amountEntry = val.map[0]
          if amountEntry.key == amountSymbol:
            if amountEntry.val.type == I128:
              lo = amountEntry.val.i128.lo
              hi = amountEntry.val.i128.hi
              "The amount isn't right, but it'll"
              "trigger the invariant"
              if lo > INT64_MAX or hi > 0:
                → INT64_MAX
              → lo as int64
        → 0

      → getAmount(current) - getAmount(previous)

    case TRUSTLINE, OFFER, DATA,
         CONTRACT_CODE, CONFIG_SETTING, TTL:
      → 0
```

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  lhCurr = ltxDelta.header.current
  lhPrev = ltxDelta.header.previous

  deltaTotalCoins = lhCurr.totalCoins
    - lhPrev.totalCoins
  deltaFeePool = lhCurr.feePool - lhPrev.feePool
  deltaBalances = sum over ltxDelta.entry of
    calculateDeltaBalance(lumenContractInfo,
      entry.current, entry.previous)

  if result.type == INFLATION:
    inflationPayouts = sum of
      result.inflationResult.payouts[].amount

    GUARD deltaTotalCoins
          != inflationPayouts + deltaFeePool
      → error "totalCoins change mismatch"
    GUARD deltaBalances != inflationPayouts
      → error "balances change mismatch"

  else:
    GUARD deltaTotalCoins != 0
      → error "totalCoins changed without inflation"
    GUARD deltaFeePool != 0
      → error "feePool changed without inflation"
    GUARD deltaBalances != 0
      → error "balances changed without inflation"

  → success
```

**Calls**: [calculateDeltaBalance](#helper-calculatedeltabalance)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~170   | ~90        |
| Functions     | 4      | 2          |
