## Pseudocode: stellar-core/src/transactions/ManageBuyOfferOpFrame.cpp

ManageBuyOfferOpFrame is the buy-side offer operation. It delegates all core logic
to [ManageOfferOpFrameBase](ManageOfferOpFrameBase.pc.md) with an inverted price,
overriding amount/liability methods to express limits in terms of the buying asset.

### Helper: getInversePrice

```
→ Price { d: price.n, n: price.d }
```

### constructor

```
NOTE: passes inverted price to ManageOfferOpFrameBase
  selling = op.selling
  buying  = op.buying
  offerID = op.offerID
  price   = getInversePrice(op.price)
  setPassiveOnCreate = false
```

**Calls**: [getInversePrice](#helper-getinverseprice) | [ManageOfferOpFrameBase](ManageOfferOpFrameBase.pc.md)

### isOpSupported

```
@version(≥11):
  → true
@version(<11):
  → false
```

### isAmountValid

```
→ buyAmount ≥ 0
```

### isDeleteOffer

```
→ buyAmount == 0
```

### getOfferBuyingLiabilities

```
res = exchangeV10WithoutPriceErrorThresholds(
  getInversePrice(price),
  INT64_MAX, INT64_MAX, INT64_MAX,
  buyAmount, NORMAL)
→ res.numSheepSend
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### getOfferSellingLiabilities

```
res = exchangeV10WithoutPriceErrorThresholds(
  getInversePrice(price),
  INT64_MAX, INT64_MAX, INT64_MAX,
  buyAmount, NORMAL)
→ res.numWheatReceived
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### applyOperationSpecificLimits

```
NOTE: caps the wheat (buying) side, not sheep
maxWheatReceive = min(
  buyAmount - wheatReceived,
  maxWheatReceive)
```

### getExchangeParametersBeforeV10

```
NOTE: ManageBuyOffer not supported before v10
→ error "ManageBuyOffer used before protocol v10"
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~85 | ~40 |
| Functions | 9 | 9 |
