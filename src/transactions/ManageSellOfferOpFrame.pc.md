## Pseudocode: stellar-core/src/transactions/ManageSellOfferOpFrame.cpp

ManageSellOfferOpFrame is the sell-side offer operation. It delegates all core
logic to [ManageOfferOpFrameBase](ManageOfferOpFrameBase.pc.md), overriding
amount/liability methods to express limits in terms of the selling asset.

### constructor

```
NOTE: passes price directly (no inversion)
  selling = op.selling
  buying  = op.buying
  offerID = op.offerID
  price   = op.price
  setPassiveOnCreate = passive (default false)
```

### isAmountValid

```
→ amount ≥ 0
```

### isDeleteOffer

```
→ amount == 0
```

### getOfferBuyingLiabilities

```
res = exchangeV10WithoutPriceErrorThresholds(
  price, amount,
  INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
→ res.numSheepSend
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### getOfferSellingLiabilities

```
res = exchangeV10WithoutPriceErrorThresholds(
  price, amount,
  INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
→ res.numWheatReceived
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### applyOperationSpecificLimits

```
NOTE: caps the sheep (selling) side, not wheat
maxSheepSend = min(
  amount - sheepSent,
  maxSheepSend)
```

### getExchangeParametersBeforeV10

```
maxSheepBasedOnWheat = bigDivide(
  maxWheatReceive, price.d, price.n, ROUND_DOWN)
if overflow:
  maxSheepBasedOnWheat = INT64_MAX

maxSheepSend = min(
  maxSheepSend,
  maxSheepBasedOnWheat,
  amount)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~95 | ~35 |
| Functions | 7 | 7 |
