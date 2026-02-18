## Pseudocode: stellar-core/src/transactions/OfferExchange.cpp

Offer exchange engine: crossing order-book offers and liquidity pools
for ManageOffer and PathPayment operations, with multiple protocol-era
rounding strategies and price-error bounds.

### canSellAtMostBasedOnSheep

"returns the amount of wheat that would be traded
while buying as much sheep as possible"

```
GUARD asset is native → INT64_MAX

sellerMaxSheep = sheepLine exists
  ? sheepLine.maxAmountReceive(header) : 0
wheatAmount = bigDivide(sellerMaxSheep,
  price.d, price.n, ROUND_DOWN)
if overflow → wheatAmount = INT64_MAX
→ wheatAmount
```

### canSellAtMost

```
if asset is native:
  → max(getAvailableBalance(header, account), 0)
if trustLine exists AND authorized to maintain liabilities:
  → max(trustLine.availableBalance(header), 0)
→ 0
```

**Calls**: [getAvailableBalance](TransactionUtils.pc.md#getavailablebalance)

### canBuyAtMost

```
if asset is native:
  → max(getMaxAmountReceive(header, account), 0)
else:
  → trustLine exists
    ? max(trustLine.maxAmountReceive(header), 0)
    : 0
```

**Calls**: [getMaxAmountReceive](TransactionUtils.pc.md#getmaxamountreceive)

### exchangeV2

"this guy can get X wheat to you.
How many sheep does that get him?"

```
reduced = (wheatReceived > maxWheatReceive)
wheatReceived = min(wheatReceived, maxWheatReceive)

sheepSend = bigDivide(wheatReceived,
  price.n, price.d, ROUND_DOWN)
if overflow → sheepSend = INT64_MAX

reduced = reduced OR (sheepSend > maxSheepSend)
sheepSend = min(sheepSend, maxSheepSend)

"bias towards seller (this cannot overflow)"
wheatReceived = bigDivide(sheepSend,
  price.d, price.n, ROUND_DOWN)

→ { wheatReceived, sheepSend, reduced }
```

### exchangeV3

```
reduced = (wheatReceived > maxWheatReceive)
numWheatReceived = min(wheatReceived, maxWheatReceive)

"bias towards seller"
sheepSend = bigDivide(numWheatReceived,
  price.n, price.d, ROUND_UP)
if overflow:
  reduced = true
  sheepSend = INT64_MAX

reduced = reduced OR (sheepSend > maxSheepSend)
sheepSend = min(sheepSend, maxSheepSend)

newWheat = bigDivide(sheepSend,
  price.d, price.n, ROUND_DOWN)
if overflow → newWheat = INT64_MAX
numWheatReceived = min(numWheatReceived, newWheat)

→ { numWheatReceived, sheepSend, reduced }
```

### checkPriceErrorBound

"Check that relative error between price and
effective price does not exceed 1%."

```
CONST K = 100   // 100 / 1% threshold

errN = K * price.n
errD = K * price.d

lhs = errN * wheatReceive   // 128-bit
rhs = errD * sheepSend      // 128-bit

if canFavorWheat AND rhs > lhs:
  → true

absDiff = abs(lhs - rhs)
cap = price.n * wheatReceive
→ (absDiff <= cap)
```

### Helper: calculateOfferValue

```
sendValue    = maxSend * priceN       // 128-bit
receiveValue = maxReceive * priceD    // 128-bit
→ min(sendValue, receiveValue)
```

### exchangeV10

"exchangeV10 is a system for crossing offers that
provides guarantees regarding the direction and
magnitude of rounding errors"

```
beforeThresholds =
  exchangeV10WithoutPriceErrorThresholds(
    price, maxWheatSend, maxWheatReceive,
    maxSheepSend, maxSheepReceive, round)

→ applyPriceErrorThresholds(
    price,
    beforeThresholds.numWheatReceived,
    beforeThresholds.numSheepSend,
    beforeThresholds.wheatStays, round)
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](#exchangev10withoutpriceerrorthresholds), [applyPriceErrorThresholds](#applypriceerrorthresholds)

### exchangeV10WithoutPriceErrorThresholds

```
wheatValue = calculateOfferValue(
  price.n, price.d, maxWheatSend, maxSheepReceive)
sheepValue = calculateOfferValue(
  price.d, price.n, maxSheepSend, maxWheatReceive)
wheatStays = (wheatValue > sheepValue)

if wheatStays:
  if round == PATH_PAYMENT_STRICT_SEND:
    wheatReceive = sheepValue / price.n  (ROUND_DOWN)
    sheepSend = min(maxSheepSend, maxSheepReceive)
  else if price.n > price.d
      OR round == PATH_PAYMENT_STRICT_RECEIVE:
    wheatReceive = sheepValue / price.n  (ROUND_DOWN)
    sheepSend = wheatReceive * price.n / price.d
                                         (ROUND_UP)
  else:
    sheepSend = sheepValue / price.d     (ROUND_DOWN)
    wheatReceive = sheepSend * price.d / price.n
                                         (ROUND_DOWN)
else:  // sheep stays
  if price.n > price.d:
    wheatReceive = wheatValue / price.n  (ROUND_DOWN)
    sheepSend = wheatReceive * price.n / price.d
                                         (ROUND_DOWN)
  else:
    sheepSend = wheatValue / price.d     (ROUND_DOWN)
    wheatReceive = sheepSend * price.d / price.n
                                         (ROUND_UP)

"Neither of these should ever throw."
ASSERT: 0 <= wheatReceive
  <= min(maxWheatReceive, maxWheatSend)
ASSERT: 0 <= sheepSend
  <= min(maxSheepReceive, maxSheepSend)

→ { wheatReceive, sheepSend, wheatStays }
```

**Calls**: [calculateOfferValue](#helper-calculateoffervalue)

### applyPriceErrorThresholds

```
if wheatReceive > 0 AND sheepSend > 0:
  wheatReceiveValue = wheatReceive * price.n
  sheepSendValue    = sheepSend * price.d

  "ExchangeV10 guarantees that if wheat stays
  then the wheat seller must be favored."
  ASSERT: NOT (wheatStays
    AND sheepSendValue < wheatReceiveValue)
  ASSERT: NOT (!wheatStays
    AND sheepSendValue > wheatReceiveValue)

  if round == NORMAL:
    if NOT checkPriceErrorBound(
        price, wheatReceive, sheepSend, false):
      sheepSend = 0
      wheatReceive = 0
  else:
    "When wheat seller favored, can be arbitrarily
    favored since path payment has sendMax/destMin."
    ASSERT: checkPriceErrorBound(
      price, wheatReceive, sheepSend, true)

else:  // one or both quantities zero
  if round == PATH_PAYMENT_STRICT_SEND:
    ASSERT: sheepSend != 0
  else:
    wheatReceive = 0
    sheepSend = 0

→ { wheatReceive, sheepSend, wheatStays }
```

**Calls**: [checkPriceErrorBound](#checkpriceerrorbound)

### adjustOffer (entry variant)

```
maxWheatSend = min(offer.amount,
  canSellAtMost(header, account, wheat, wheatLine))
maxSheepReceive =
  canBuyAtMost(header, account, sheep, sheepLine)
MUTATE offer amount =
  adjustOffer(price, maxWheatSend, maxSheepReceive)
```

**Calls**: [canSellAtMost](#cansellAtmost), [canBuyAtMost](#canbuyatmost), [adjustOffer (price variant)](#adjustoffer-price-variant)

### adjustOffer (price variant)

"The central property of adjustOffer is that it
has no effect when applied to an offer which has
already been adjusted."

```
result = exchangeV10(price, maxWheatSend, INT64_MAX,
  INT64_MAX, maxSheepReceive, NORMAL)
→ result.numWheatReceived
```

**Calls**: [exchangeV10](#exchangev10)

### performExchange

```
numWheatReceived = min(
  canSellAtMostBasedOnSheep(header, sheep,
    sheepLineB, price),
  canSellAtMost(header, accountB, wheat, wheatLineB),
  offer.amount)
ASSERT: numWheatReceived >= 0

newAmount = numWheatReceived

@version(<3):
  exchange = exchangeV2(numWheatReceived, price,
    maxWheatReceived, maxSheepSend)
@version(≥3):
  exchange = exchangeV3(numWheatReceived, price,
    maxWheatReceived, maxSheepSend)

numWheatReceived = exchange.numWheatReceived
numSheepSend     = exchange.numSheepSend

if exchange.type == REDUCED_TO_ZERO:
  → REDUCED_TO_ZERO
if exchange.type == BOGUS:
  "force delete the offer as it represents
  a bogus offer"
  numWheatReceived = 0
  numSheepSend = 0
  offerTaken = true

offerTaken = offerTaken OR
  (offer.amount <= numWheatReceived)
newAmount = offerTaken ? 0
  : (newAmount - numWheatReceived)
→ NORMAL
```

**Calls**: [canSellAtMostBasedOnSheep](#cansellAtmostbasedonsheep), [canSellAtMost](#cansellAtmost), [exchangeV2](#exchangev2), [exchangeV3](#exchangev3)

### crossOffer

```
ASSERT: maxWheatReceived > 0
ASSERT: maxSheepSend > 0

copy sheep, wheat, accountBID, offerID from offer

--- Phase 1: Compute exchange (read-only) ---
accountB = loadAccountWithoutRecord(accountBID)
ASSERT: accountB exists
sheepLineB = loadTrustLineWithoutRecord(sheep)
wheatLineB = loadTrustLineWithoutRecord(wheat)

exchangeResult = performExchange(...)
if REDUCED_TO_ZERO → eOfferCantConvert

--- Phase 2: Remove or update offer ---
if newAmount == 0:
  accountB = loadAccount(accountBID)
  removeEntryWithPossibleSponsorship(offer, accountB)
  erase offer
else:
  MUTATE offer amount = newAmount

--- Phase 3: Adjust balances ---
if numSheepSend != 0:
  if sheep is native:
    MUTATE accountB balance += numSheepSend
  else:
    MUTATE sheepLineB balance += numSheepSend
  if overflow → eOfferCantConvert

if numWheatReceived != 0:
  if wheat is native:
    MUTATE accountB balance -= numWheatReceived
  else:
    MUTATE wheatLineB balance -= numWheatReceived
  if overflow → eOfferCantConvert

emit ClaimAtom(CLAIM_ATOM_TYPE_V0)
→ eOfferTaken if newAmount == 0
  else eOfferPartial
```

**Calls**: [performExchange](#performexchange), [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship), [addBalance](TransactionUtils.pc.md#addbalance)

### crossOfferV10

```
ASSERT: maxWheatReceived > 0
ASSERT: maxSheepSend > 0

copy sheep, wheat, accountBID, offerID from offer

ASSERT: account exists for offer

--- Phase 1: Release liabilities ---
"Remove liabilities associated with the offer
being crossed. Will throw if either asset is
unauthorized"
releaseLiabilities(offer)

--- Phase 2: Load entries and adjust offer ---
load accountB, sheepLineB, wheatLineB

"As of protocol version 10, this call to
adjustOffer should have no effect."
adjustOffer(offer)

maxWheatSend = min(offer.amount,
  canSellAtMost(wheat))
maxSheepReceive = canBuyAtMost(sheep)

exchange = exchangeV10(offer.price,
  maxWheatSend, maxWheatReceived,
  maxSheepSend, maxSheepReceive, round)

numWheatReceived = exchange.numWheatReceived
numSheepSend     = exchange.numSheepSend
wheatStays       = exchange.wheatStays

--- Phase 3: Adjust balances ---
if numSheepSend != 0:
  if sheep is native:
    MUTATE accountB balance += numSheepSend
  else:
    MUTATE sheepLineB balance += numSheepSend
  ASSERT: no overflow

if numWheatReceived != 0:
  if wheat is native:
    MUTATE accountB balance -= numWheatReceived
  else:
    MUTATE wheatLineB balance -= numWheatReceived
  ASSERT: no overflow

--- Phase 4: Update or remove offer ---
if wheatStays:
  MUTATE offer amount -= numWheatReceived
  adjustOffer(offer)  // re-adjust after partial
else:
  MUTATE offer amount = 0

result = (amount == 0) ? eOfferTaken : eOfferPartial

if eOfferTaken:
  removeEntryWithPossibleSponsorship(offer, account)
  erase offer
else:
  acquireLiabilities(offer)

emit ClaimAtom
→ result
```

**Calls**: [releaseLiabilities](TransactionUtils.pc.md#releaseliabilities), [adjustOffer](#adjustoffer-entry-variant), [exchangeV10](#exchangev10), [acquireLiabilities](TransactionUtils.pc.md#acquireliabilities), [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### exchangeWithPool (math variant)

"Variables suffixed with ToPool are associated with
the asset sent to the pool, FromPool with the asset
received from the pool."

```
CONST maxBps = 10000
ASSERT: 0 <= feeBps < maxBps
ASSERT: reservesToPool > 0
ASSERT: reservesFromPool > 0

if round == PATH_PAYMENT_STRICT_SEND:
  ASSERT: maxReceiveFromPool == INT64_MAX
  maxReceiveFromPool = reservesFromPool
  GUARD maxSendToPool > INT64_MAX - reservesToPool
    → false
  toPool = maxSendToPool

  denominator = maxBps * reservesToPool
    + (maxBps - feeBps) * toPool
  fromPool = floor[
    (maxBps - feeBps) * reservesFromPool * toPool
    / denominator ]

  ASSERT: fromPool <= maxReceiveFromPool
  ASSERT: fromPool >= 0
  → (not overflow) AND (fromPool != 0)

if round == PATH_PAYMENT_STRICT_RECEIVE:
  ASSERT: maxSendToPool == INT64_MAX
  maxSendToPool = INT64_MAX - reservesToPool
  GUARD maxReceiveFromPool >= reservesFromPool
    → false
  fromPool = maxReceiveFromPool

  toPool = ceil[
    maxBps * reservesToPool * fromPool
    / ((reservesFromPool - fromPool)
       * (maxBps - feeBps)) ]

  ASSERT: toPool >= 0
  → (not overflow) AND (toPool <= maxSendToPool)
```

### exchangeWithPool (ledger variant)

```
@version(<18):
  → false   // pools only from v18
GUARD pool trading disabled → false
GUARD round == NORMAL → false
GUARD maxOffersToCross == 0 → false

CONST feeBps = LIQUIDITY_POOL_FEE_V18
poolID = getPoolID(toPoolAsset, fromPoolAsset,
  feeBps)
pool = loadLiquidityPool(poolID)
GUARD pool not found → false
GUARD reserveA <= 0 OR reserveB <= 0 → false

identify which reserve is toPool, which is fromPool
result = exchangeWithPool(reserves..., feeBps, round)

if result:
  MUTATE toPool reserve += toPool amount
  MUTATE fromPool reserve -= fromPool amount
  commit

→ result
```

**Calls**: [getPoolID](#getpoolid), [exchangeWithPool (math variant)](#exchangewithpool-math-variant)

### getPoolID

```
params = LiquidityPoolConstantProduct(
  assetA = min(x, y),
  assetB = max(x, y),
  fee = feeBps)
→ sha256(params)
```

### convertWithOffers

```
ASSERT: offerTrail is empty

sheepSend = 0
wheatReceived = 0

needMore = (maxWheatReceive > 0 AND maxSheepSend > 0)

@version(≥18):
  if needMore AND maxOffersToCross == 0:
    → eCrossedTooMany

while needMore:
  wheatOffer = loadBestOffer(sheep, wheat)
  if no offer → break

  NOTE: "Special behavior for offer 289733046
  can only happen in protocol 15"
  (hardcoded sponsorship fix for mainnet
  ledger 34793621)

  if filter exists:
    result = filter(wheatOffer)
    if eStopBadPrice → eFilterStopBadPrice
    if eStopCrossSelf → eFilterStopCrossSelf

  if offerTrail.size >= maxOffersToCross:
    → eCrossedTooMany

  @version(≥10):
    result = crossOfferV10(...)
    needMore = !wheatStays
  @version(<10):
    result = crossOffer(...)
    needMore = true

  ASSERT: 0 <= numSheepSend <= maxSheepSend
  ASSERT: 0 <= numWheatReceived <= maxWheatReceive

  if eOfferCantConvert → ePartial
  commit

  sheepSend += numSheepSend
  maxSheepSend -= numSheepSend
  wheatReceived += numWheatReceived
  maxWheatReceive -= numWheatReceived

  needMore = needMore
    AND (maxWheatReceive > 0 AND maxSheepSend > 0)
  if NOT needMore → eOK
  if eOfferPartial → ePartial

@version(<10):
  → eOK
if NOT needMore → eOK
→ ePartial
```

**Calls**: [crossOfferV10](#crossofferv10), [crossOffer](#crossoffer)

### shouldConvertWithOffers

```
if poolExchange exists:
  if bookConvert != eOK:
    → false   // use pool since book failed
  "use liquidity pool unless order book
  provides a strictly better price"
  → poolExchange.sheepSend * bookExchange.wheatReceived
    > poolExchange.wheatReceived * bookExchange.sheepSend
else:
  → true   // use book (or return book error)
```

### maybeConvertWithOffers

"returns true if converting with offers,
false otherwise"

```
--- Phase 1: Trial pool exchange (read-only) ---
poolExchange = none
result = exchangeWithPool(sheep, wheat, ...)
if success:
  poolExchange = { sheepSend, wheatReceived }
(always rollback)

--- Phase 2: Trial book exchange ---
bookExchange = convertWithOffers(...)

if shouldConvertWithOffers(poolExchange, bookExchange):
  commit book exchange
  → true (use offers)
else:
  rollback book exchange
  → false (use pool)
```

**Calls**: [exchangeWithPool (ledger variant)](#exchangewithpool-ledger-variant), [convertWithOffers](#convertwithoffers), [shouldConvertWithOffers](#shouldconvertwithoffers)

### convertWithOffersAndPools

```
ASSERT: offerTrail is empty

sheepSend = 0
wheatReceived = 0

if maybeConvertWithOffers(...) returns true:
  → convertRes

"Ensure no side effects from maybeConvertWithOffers"
clear offerTrail, sheepSend, wheatReceived

"Compute exchange from liquidity pool and
actually do the exchange"
exchangeWithPool(sheep, wheat, ...)

emit ClaimAtom(CLAIM_ATOM_TYPE_LIQUIDITY_POOL,
  poolID, wheat, wheatReceived, sheep, sheepSend)
→ eOK
```

**Calls**: [maybeConvertWithOffers](#maybeconvertwithoffers), [exchangeWithPool (ledger variant)](#exchangewithpool-ledger-variant), [getPoolID](#getpoolid)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1741  | ~380       |
| Functions     | 21     | 21         |
