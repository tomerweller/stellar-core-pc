## Pseudocode: stellar-core/src/transactions/LiquidityPoolDepositOpFrame.cpp

Implements the LiquidityPoolDeposit operation which adds reserves to a constant-product liquidity pool, minting pool shares proportional to the deposit. Handles both empty and non-empty pool cases with price bound checks.

### isOpSupported

```
isOpSupported(header):
  -> protocolVersion >= 18
     and !isPoolDepositDisabled(header)
```

### Helper: isBadPrice

```
isBadPrice(amountA, amountB, minPrice, maxPrice):
  "a*d < b*n is equivalent to a/b < n/d
   but avoids rounding"
  if amountA == 0 or amountB == 0
     or amountA * minPrice.d < amountB * minPrice.n
     or amountA * maxPrice.d > amountB * maxPrice.n:
    -> true
  -> false
```

### Helper: minAmongValid

```
minAmongValid(x, xValid, y, yValid):
  if xValid and yValid:
    result = min(x, y)
  else if xValid:
    result = x
  else if yValid:
    result = y
  else:
    -> false
  -> true
```

### depositIntoEmptyPool

```
depositIntoEmptyPool(amountA, amountB, amountPoolShares,
                     availableA, availableB,
                     availableLimitPoolShares, res):
  amountA = op.maxAmountA
  amountB = op.maxAmountB

  GUARD availableA < amountA or availableB < amountB
    -> LIQUIDITY_POOL_DEPOSIT_UNDERFUNDED

  GUARD isBadPrice(amountA, amountB,
                   op.minPrice, op.maxPrice)
    -> LIQUIDITY_POOL_DEPOSIT_BAD_PRICE

  amountPoolShares = sqrt(amountA * amountB)

  GUARD availableLimitPoolShares < amountPoolShares
    -> LIQUIDITY_POOL_DEPOSIT_LINE_FULL

  -> true
```

**Calls**: [isBadPrice](#helper-isbadprice)

### depositIntoNonEmptyPool

```
depositIntoNonEmptyPool(amountA, amountB,
    amountPoolShares, availableA, availableB,
    availableLimitPoolShares, cp, res):

  sharesA = totalPoolShares * op.maxAmountA
            / cp.reserveA  (round down)
  sharesB = totalPoolShares * op.maxAmountB
            / cp.reserveB  (round down)

  amountPoolShares = minAmongValid(
    sharesA, sharesAValid,
    sharesB, sharesBValid)
  NOTE: at least one must not overflow since
    either reserveA >= totalPoolShares
    or reserveB >= totalPoolShares

  amountA = amountPoolShares * cp.reserveA
            / cp.totalPoolShares  (round up)
  amountB = amountPoolShares * cp.reserveB
            / cp.totalPoolShares  (round up)

  GUARD availableA < amountA or availableB < amountB
    -> LIQUIDITY_POOL_DEPOSIT_UNDERFUNDED

  GUARD isBadPrice(amountA, amountB,
                   op.minPrice, op.maxPrice)
    -> LIQUIDITY_POOL_DEPOSIT_BAD_PRICE

  GUARD availableLimitPoolShares < amountPoolShares
    -> LIQUIDITY_POOL_DEPOSIT_LINE_FULL

  -> true
```

**Calls**: [isBadPrice](#helper-isbadprice), [minAmongValid](#helper-minamongvalid)

### Helper: updateBalance

```
updateBalance(header, trustline, account, delta):
  if trustline exists:
    trustline.addBalance(header, delta)
  else:
    account.addBalance(header, delta)
```

### doApply

```
doApply(app, ltx, res, opMeta):
  tlPool = loadPoolShareTrustLine(
    sourceID, op.liquidityPoolID)
  GUARD !tlPool
    -> LIQUIDITY_POOL_DEPOSIT_NO_TRUST

  lp = loadLiquidityPool(op.liquidityPoolID)
  cp = lp.body.constantProduct
  ASSERT: cp.params.assetA != cp.params.assetB

  tlA = loadTrustLineIfNotNative(sourceID, assetA)
  tlB = loadTrustLineIfNotNative(sourceID, assetB)
  ASSERT: non-native assets have trustlines

  GUARD (tlA and !tlA.isAuthorized())
     or (tlB and !tlB.isAuthorized())
    -> LIQUIDITY_POOL_DEPOSIT_NOT_AUTHORIZED

  if assetA or assetB is native:
    source = loadAccount(sourceID)

  availableA = tlA ? tlA.availableBalance
                   : source.availableBalance
  availableB = tlB ? tlB.availableBalance
                   : source.availableBalance
  availableLimitPoolShares =
    getMaxAmountReceive(tlPool)

  if cp.totalPoolShares != 0:
    if !depositIntoNonEmptyPool(amountA, amountB,
         amountPoolShares, availableA, availableB,
         availableLimitPoolShares, cp, res):
      -> false
  else:
    if !depositIntoEmptyPool(amountA, amountB,
         amountPoolShares, availableA, availableB,
         availableLimitPoolShares, res):
      -> false

  GUARD INT64_MAX - amountA < cp.reserveA
     or INT64_MAX - amountB < cp.reserveB
     or INT64_MAX - amountPoolShares < cp.totalPoolShares
    -> LIQUIDITY_POOL_DEPOSIT_POOL_FULL

  ASSERT: amountA > 0 and amountB > 0
          and amountPoolShares > 0

  MUTATE source/tlA balance -= amountA
  MUTATE cp reserveA += amountA
  MUTATE source/tlB balance -= amountB
  MUTATE cp reserveB += amountB
  MUTATE tlPool balance += amountPoolShares
  MUTATE cp totalPoolShares += amountPoolShares

  emit transfer event(assetA, source -> pool,
                      amountA)
  emit transfer event(assetB, source -> pool,
                      amountB)

  -> LIQUIDITY_POOL_DEPOSIT_SUCCESS
```

**Calls**: [depositIntoEmptyPool](#depositintoemptypool), [depositIntoNonEmptyPool](#depositintonon emptypool), [updateBalance](#helper-updatebalance), [eventForTransferWithIssuerCheck](EventManager.pc.md#eventfortransferwithissuercheck)

### doCheckValid

```
doCheckValid(ledgerVersion, res):
  GUARD op.maxAmountA <= 0 or op.maxAmountB <= 0
    -> LIQUIDITY_POOL_DEPOSIT_MALFORMED

  GUARD op.minPrice.n <= 0 or op.minPrice.d <= 0
    -> LIQUIDITY_POOL_DEPOSIT_MALFORMED

  GUARD op.maxPrice.n <= 0 or op.maxPrice.d <= 0
    -> LIQUIDITY_POOL_DEPOSIT_MALFORMED

  "min.n * max.d > min.d * max.n is equivalent to
   minPrice > maxPrice but avoids rounding"
  GUARD minPrice.n * maxPrice.d >
        minPrice.d * maxPrice.n
    -> LIQUIDITY_POOL_DEPOSIT_MALFORMED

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
| Lines (logic) | ~300   | ~155       |
| Functions     | 9      | 9          |
