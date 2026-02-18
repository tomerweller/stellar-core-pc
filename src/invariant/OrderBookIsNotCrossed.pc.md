## Pseudocode: stellar-core/src/invariant/OrderBookIsNotCrossed.cpp

Test-only invariant that maintains an in-memory order book and
verifies it is never in a crossed state (i.e., the lowest ask
is never at or below the highest bid, accounting for passive
offers).

NOTE: This file is wrapped in `#ifdef BUILD_TESTS`.

### Helper: priceAsDouble

```
priceAsDouble(price):
  → price.n / price.d (as float)
```

### Helper: extractAssetPairs

```
extractAssetPairs(ltxDelta):
  assets = {}
  for each entry in ltxDelta.entry:
    if entry.key.type == LEDGER_ENTRY
       AND entry.key.ledgerKey.type == OFFER
       AND entry.current exists:
      offer = entry.current.data.offer
      assetPair = (offer.selling < offer.buying)
        ? (selling, buying)
        : (buying, selling)
      assets.insert(assetPair)
  → assets
```

### Helper: checkCrossed

```
checkCrossed(a, b, orderBook):
  "If either side of the order book is empty,"
  "then it cannot be crossed"
  GUARD orderBook[{a,b}] not found
        OR orderBook[{b,a}] not found
    → success
  asks = orderBook[{a,b}]
  bids = orderBook[{b,a}]
  GUARD asks empty OR bids empty → success

  "check if crossed"
  lowestAsk = priceAsDouble(asks.first.price)
  highestBidInverse = bids.first.price
  highestBid = priceAsDouble(
    {highestBidInverse.d, highestBidInverse.n})

  if lowestAsk <= highestBid:
    if lowestAsk == highestBid:
      "We ordered non-passive offers before passive"
      "so that if the first offer at this price is"
      "passive, then all offers at this price are"
      "passive"
      if asks.first has PASSIVE_FLAG
         OR bids.first has PASSIVE_FLAG:
        → success

    → error "Order book is crossed"

  → success
```

**Calls**: [priceAsDouble](#helper-priceasdouble)

### OfferEntryCmp (comparator)

```
OfferEntryCmp(a, b):
  priceA = priceAsDouble(a.price)
  priceB = priceAsDouble(b.price)
  if priceA < priceB: → true
  if priceA == priceB:
    "Order non-passive offers before passive"
    if a.flags.PASSIVE != b.flags.PASSIVE:
      → a is non-passive
    → a.offerID < b.offerID
  → false
```

### updateOrderBook

```
updateOrderBook(ltxDelta):
  for each entry in ltxDelta.entry:
    if entry.key.type == LEDGER_ENTRY
       AND entry.key.ledgerKey.type == OFFER:
      if mRestoreBeforeNextUpdate:
        mOrderBook = mOrderBookSnapshot
        mRestoreBeforeNextUpdate = false
      if entry.previous exists:
        oe = entry.previous.data.offer
        mOrderBook[{oe.selling, oe.buying}]
          .erase(oe)
      if entry.current exists:
        oe = entry.current.data.offer
        mOrderBook[{oe.selling, oe.buying}]
          .insert(oe)
```

### check

```
check(assetPairs):
  ASSERT: NOT mRestoreBeforeNextUpdate
  for each assetPair in assetPairs:
    result = checkCrossed(
      assetPair.first, assetPair.second,
      mOrderBook)
    GUARD result not empty → result
  → success
```

**Calls**: [checkCrossed](#helper-checkcrossed)

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  updateOrderBook(ltxDelta)
  assetPairs = extractAssetPairs(ltxDelta)
  GUARD assetPairs not empty
    → check(assetPairs)
  → success
```

**Calls**: [updateOrderBook](#updateorderbook), [extractAssetPairs](#helper-extractassetpairs), [check](#check)

### snapshotForFuzzer

```
snapshotForFuzzer():
  mOrderBookSnapshot = mOrderBook
```

### resetForFuzzer

"This call indicates that the fuzzer has completed"
"one test and its next call to checkOnOperationApply"
"will be in the context of the order book state"
"immediately after setup. We defer copying the map"
"until we need it to be up to date."

```
resetForFuzzer():
  mOrderBook.clear()
  mRestoreBeforeNextUpdate = true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~170   | ~80        |
| Functions     | 9      | 9          |
