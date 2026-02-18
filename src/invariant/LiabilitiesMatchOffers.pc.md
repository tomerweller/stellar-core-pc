## Pseudocode: stellar-core/src/invariant/LiabilitiesMatchOffers.cpp

Verifies that changes in account/trustline liabilities match changes
in offer-implied liabilities, that unauthorized trustlines don't gain
liabilities, and that balances support the recorded liabilities.

### Helper: getOfferBuyingLiabilities

```
getOfferBuyingLiabilities(le):
  oe = le.data.offer
  res = exchangeV10WithoutPriceErrorThresholds(
    oe.price, oe.amount,
    INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
  → res.numSheepSend
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](../transactions/OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### Helper: getOfferSellingLiabilities

```
getOfferSellingLiabilities(le):
  oe = le.data.offer
  res = exchangeV10WithoutPriceErrorThresholds(
    oe.price, oe.amount,
    INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
  → res.numWheatReceived
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](../transactions/OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### Helper: getBuyingLiabilities

```
getBuyingLiabilities(le):
  if le.data.type == ACCOUNT:
    → (ext.v == 0) ? 0
      : ext.v1.liabilities.buying
  else if le.data.type == TRUSTLINE:
    → (ext.v == 0) ? 0
      : ext.v1.liabilities.buying
  else:
    → throw "Unknown type"
```

### Helper: getSellingLiabilities

```
getSellingLiabilities(le):
  if le.data.type == ACCOUNT:
    → (ext.v == 0) ? 0
      : ext.v1.liabilities.selling
  else if le.data.type == TRUSTLINE:
    → (ext.v == 0) ? 0
      : ext.v1.liabilities.selling
  else:
    → throw "Unknown type"
```

### Helper: checkAuthorized

```
checkAuthorized(current, previous):
  GUARD current is null → success

  if current.data.type == TRUSTLINE:
    if NOT isAuthorized(current):
      if isAuthorizedToMaintainLiabilities(current):
        curSelling = getSellingLiabilities(current)
        curBuying = getBuyingLiabilities(current)
        sellingInc = previous
          ? curSelling > getSellingLiabilities(
              previous)
          : curSelling > 0
        buyingInc = previous
          ? curBuying > getBuyingLiabilities(
              previous)
          : curBuying > 0
        GUARD sellingInc OR buyingInc
          → "Liabilities increased on"
            " unauthorized trust line"
      else:
        GUARD getSellingLiabilities(current) > 0
              OR getBuyingLiabilities(current) > 0
          → "Unauthorized trust line"
            " has liabilities"
  → success
```

**Calls**: [getSellingLiabilities](#helper-getsellingliabilities), [getBuyingLiabilities](#helper-getbuyingliabilities)

### Helper: addOrSubtractLiabilities

```
addOrSubtractLiabilities(deltaLiabilities,
    entry, isAdd):
  GUARD entry is null → return
  sign = isAdd ? 1 : -1

  if entry.type == ACCOUNT:
    id = entry.account.accountID
    deltaLiabilities[id][NATIVE].selling
      -= sign * getSellingLiabilities(entry)
    deltaLiabilities[id][NATIVE].buying
      -= sign * getBuyingLiabilities(entry)

  else if entry.type == TRUSTLINE:
    id = entry.trustLine.accountID
    asset = entry.trustLine.asset
    deltaLiabilities[id][asset].selling
      -= sign * getSellingLiabilities(entry)
    deltaLiabilities[id][asset].buying
      -= sign * getBuyingLiabilities(entry)

  else if entry.type == OFFER:
    offer = entry.data.offer
    if NOT isIssuer(offer.sellerID,
                    offer.selling):
      deltaLiabilities[offer.sellerID]
        [offer.selling].selling
        += sign * getOfferSellingLiabilities(entry)
    if NOT isIssuer(offer.sellerID,
                    offer.buying):
      deltaLiabilities[offer.sellerID]
        [offer.buying].buying
        += sign * getOfferBuyingLiabilities(entry)
```

**Calls**: [getSellingLiabilities](#helper-getsellingliabilities), [getBuyingLiabilities](#helper-getbuyingliabilities), [getOfferSellingLiabilities](#helper-getoffersellingliabilities), [getOfferBuyingLiabilities](#helper-getofferbuyingliabilities)

### Helper: accumulateLiabilities

```
accumulateLiabilities(deltaLiabilities,
    current, previous):
  addOrSubtractLiabilities(deltaLiabilities,
    current, true)
  addOrSubtractLiabilities(deltaLiabilities,
    previous, false)
```

**Calls**: [addOrSubtractLiabilities](#helper-addorsubtractliabilities)

### Helper: shouldCheckAccount

```
shouldCheckAccount(current, previous,
    ledgerVersion):
  GUARD previous is null → true

  didBalanceDecrease =
    current.account.balance < previous.account.balance

  @version(>=10):
    sellingInc = getSellingLiabilities(current)
      > getSellingLiabilities(previous)
    buyingInc = getBuyingLiabilities(current)
      > getBuyingLiabilities(previous)
    → didBalanceDecrease OR sellingInc OR buyingInc

  @version(<10):
    → didBalanceDecrease
```

**Calls**: [getSellingLiabilities](#helper-getsellingliabilities), [getBuyingLiabilities](#helper-getbuyingliabilities)

### Helper: checkBalanceAndLimit

```
checkBalanceAndLimit(header, current, previous,
    ledgerVersion):
  GUARD current is null → success

  if current.data.type == ACCOUNT:
    if shouldCheckAccount(current, previous,
                          ledgerVersion):
      liabilities = {selling: 0, buying: 0}
      @version(>=10):
        liabilities.selling =
          getSellingLiabilities(current)
        liabilities.buying =
          getBuyingLiabilities(current)

      minBalance = getMinBalance(header,
        current.account)
      GUARD account.balance
            < minBalance + liabilities.selling
            OR INT64_MAX - account.balance
            < liabilities.buying
        → "Balance not compatible with"
          " liabilities"

  else if current.data.type == TRUSTLINE:
    liabilities = {selling: 0, buying: 0}
    @version(>=10):
      liabilities.selling =
        getSellingLiabilities(current)
      liabilities.buying =
        getBuyingLiabilities(current)

    GUARD trust.balance < liabilities.selling
          OR trust.limit - trust.balance
          < liabilities.buying
      → "Balance not compatible with"
        " liabilities"

  → success
```

**Calls**: [shouldCheckAccount](#helper-shouldcheckaccount), [getSellingLiabilities](#helper-getsellingliabilities), [getBuyingLiabilities](#helper-getbuyingliabilities)

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  ledgerVersion = ltxDelta.header.current
    .ledgerVersion

  @version(>=10):
    "Phase 1: check authorization and accumulate"
    "liability deltas"
    deltaLiabilities = {}
    for each entryDelta in ltxDelta.entry:
      checkAuthStr = checkAuthorized(
        entryDelta.current, entryDelta.previous)
      GUARD checkAuthStr not empty
        → checkAuthStr
      accumulateLiabilities(deltaLiabilities,
        entryDelta.current, entryDelta.previous)

    "Phase 2: verify all liability deltas are zero"
    for each (account, assets) in deltaLiabilities:
      for each (asset, liab) in assets:
        GUARD liab.buying != 0
          → error "buying liabilities mismatch"
        GUARD liab.selling != 0
          → error "selling liabilities mismatch"

  "Phase 3: check balance supports liabilities"
  for each entryDelta in ltxDelta.entry:
    msg = checkBalanceAndLimit(
      ltxDelta.header.current,
      entryDelta.current, entryDelta.previous,
      ledgerVersion)
    GUARD msg not empty → msg

  → success
```

**Calls**: [checkAuthorized](#helper-checkauthorized), [accumulateLiabilities](#helper-accumulateliabilities), [checkBalanceAndLimit](#helper-checkbalanceandlimit)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~300   | ~170       |
| Functions     | 11     | 11         |
