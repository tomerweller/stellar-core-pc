## Pseudocode: stellar-core/src/invariant/EventsAreConsistentWithEntryDiffs.cpp

Verifies that Stellar Asset Contract (SAC) events (transfer, mint,
burn, clawback, set_authorized) are consistent with the actual ledger
entry balance diffs. Aggregates event amounts per address/asset and
checks that they match the corresponding ledger entry changes.

CONST I128ZERO = {0, 0}

### Helper: AggregatedEvents.addAssetBalance

```
addAssetBalance(addr, asset, amount):
  current = mEventAmounts[addr][asset]
  GUARD i128_add_will_overflow(current, amount)
    → false
  mEventAmounts[addr][asset] =
    i128_add(current, amount)
  → true
```

### Helper: AggregatedEvents.subtractAssetBalance

```
subtractAssetBalance(addr, asset, amount):
  current = mEventAmounts[addr][asset]
  GUARD i128_sub_will_underflow(current, amount)
    → false
  mEventAmounts[addr][asset] =
    i128_sub(current, amount)
  → true
```

### Helper: AggregatedEvents.consumeAmount

```
consumeAmount(addr, asset):
  GUARD addr not in mEventAmounts → I128ZERO
  GUARD asset not in mEventAmounts[addr]
    → I128ZERO
  res = mEventAmounts[addr][asset]
  "Remove this value from the map"
  erase asset from mEventAmounts[addr]
  if mEventAmounts[addr] empty:
    erase addr from mEventAmounts
  → res
```

### Helper: getAmountFromData

```
getAmountFromData(data):
  if data.type == I128:
    → {data.i128.hi, data.i128.lo}
  else if data.type == MAP AND map exists:
    for each entry in map:
      if entry.key.type == SYMBOL
         AND entry.key.sym == "amount"
         AND entry.val.type == I128:
        → {entry.val.i128.hi, entry.val.i128.lo}
  → I128ZERO
```

### Helper: getAddressFromBalanceKey

```
getAddressFromBalanceKey(lk):
  GUARD lk.contractData.key.type != VEC
    → null
  vec = lk.contractData.key.vec
  GUARD vec is null OR vec.size != 2 → null
  addr = vec[1]
  GUARD addr.type != ADDRESS → null
  → addr.address
```

### Helper: checkAuthorization

```
checkAuthorization(agg, trustlineOwner,
                   asset, current, previous):
  "Should only be called with trustlines"
  GUARD current or previous is null → true

  currAuth = isAuthorized(current)
  prevAuth = isAuthorized(previous)

  eventAuth = lookup agg.mIsAuthorized
    [trustlineOwner][asset]

  res = true
  "if event was seen, make sure it matches"
  "current state"
  if eventAuth has value:
    res = (eventAuth == currAuth)

  "if auth on trustline changed, make sure an"
  "event was emitted"
  if res AND currAuth != prevAuth:
    res = eventAuth has value
  → res
```

### Helper: calculateDeltaBalance

```
calculateDeltaBalance(agg, sacContractIDs,
    current, previous, app, protocolVersion):
  ASSERT: current or previous exists
  lk = LedgerEntryKey(current ?? previous)
  let = (current ?? previous).data.type

  switch let:
    case ACCOUNT:
      eventDiff = agg.consumeAmount(
        makeAccountAddress(lk.account.accountID),
        NATIVE)
      entryDiff = (current ? current.account.balance
        : 0) - (previous ? previous.account.balance
        : 0)
      GUARD i128_from_i64(entryDiff) != eventDiff
        → "Account diff does not match events"
      → success

    case TRUSTLINE:
      asset = convert trustline asset to Asset
      GUARD asset.type == POOL_SHARE → success
      GUARD asset.type == NATIVE → "Invalid asset"

      tlOwner = makeAccountAddress(trustlineOwner)
      GUARD NOT checkAuthorization(
        agg, tlOwner, asset, current, previous)
        → "trustline authorization mismatch"

      eventDiff = agg.consumeAmount(tlOwner, asset)
      entryDiff = (current ? current.trustLine.balance
        : 0) - (previous ? previous.trustLine.balance
        : 0)
      GUARD i128_from_i64(entryDiff) != eventDiff
        → "Trustline diff does not match events"
      → success

    case CLAIMABLE_BALANCE:
      asset = (current ?? previous)
        .claimableBalance.asset
      eventDiff = agg.consumeAmount(
        makeClaimableBalanceAddress(
          lk.claimableBalance.balanceID), asset)
      entryDiff =
        (current ? current.claimableBalance.amount
         : 0) - (previous
         ? previous.claimableBalance.amount : 0)
      GUARD i128_from_i64(entryDiff) != eventDiff
        → "ClaimableBalance diff mismatch"
      → success

    case LIQUIDITY_POOL:
      currentBody = current?.liquidityPool
        .body.constantProduct
      previousBody = previous?.liquidityPool
        .body.constantProduct
      assetA = (currentBody ?? previousBody)
        .params.assetA
      assetB = (currentBody ?? previousBody)
        .params.assetB
      entryADiff = (currentBody ? reserveA : 0)
        - (previousBody ? reserveA : 0)
      entryBDiff = (currentBody ? reserveB : 0)
        - (previousBody ? reserveB : 0)
      poolAddr = makeLiquidityPoolAddress(poolID)
      eventADiff = agg.consumeAmount(
        poolAddr, assetA)
      eventBDiff = agg.consumeAmount(
        poolAddr, assetB)
      GUARD entryADiff != eventADiff
            OR entryBDiff != eventBDiff
        → "LiquidityPool diff mismatch"
      → success

    case CONTRACT_DATA:
      contractData = (current ?? previous)
        .contractData
      GUARD contract.type != CONTRACT → success
      GUARD contractId not in sacContractIDs
        → success

      asset = sacContractIDs[contractId]
      maybeAddr = getAddressFromBalanceKey(lk)
      eventDiff = maybeAddr
        ? agg.consumeAmount(maybeAddr, asset)
        : I128ZERO

      getAmount(entry):
        if entry is null: → I128ZERO
        "Make sure this is the balance entry"
        "and not an allowance"
        dataKey = entry.contractData.key
        GUARD dataKey.type != VEC
              OR vec.size != 2 → I128ZERO
        name = dataKey.vec[0]
        GUARD name.type != SYMBOL
              OR name.sym != "Balance" → I128ZERO
        val = entry.contractData.val
        if val.type == MAP AND map not empty:
          → getAmountFromData(val.map[0].val)
        → I128ZERO

      entryDiff = i128_sub(
        getAmount(current), getAmount(previous))

      if entryDiff == eventDiff:
        → success

      "Before reporting an error, check if there's"
      "a reconciliation event from p23_hot_archive_bug"
      @version(==23):
        if maybeAddr exists:
          reconciler = app
            .getProtocol23CorruptionEventReconciler()
          if reconciler exists:
            diff = i128_sub(eventDiff, entryDiff)
            if reconciler.hasReconciliationAmount(
                 asset, maybeAddr, diff):
              → success

      → "ContractData diff does not match events"

    case OFFER, DATA, CONTRACT_CODE,
         CONFIG_SETTING, TTL:
      → success
```

**Calls**: [consumeAmount](#helper-aggregatedeventsconsumeamount), [checkAuthorization](#helper-checkauthorization), [getAmountFromData](#helper-getamountfromdata), [getAddressFromBalanceKey](#helper-getaddressfrombalancekey)

### aggregateEventDiffs

```
aggregateEventDiffs(networkID, sacContractIDs,
                    events):
  res = new AggregatedEvents

  for each event in events:
    GUARD event.contractID is null → continue

    "Resolve asset from contract ID"
    if contractID in sacContractIDs:
      asset = sacContractIDs[contractID]
    else:
      maybeAsset = getAssetFromEvent(
        event, networkID)
      if maybeAsset:
        asset = maybeAsset
        sacContractIDs[contractID] = asset
      else:
        continue

    "at this point, verified this is an SAC event"
    eventName = event.topics[0]
    GUARD eventName.type != SYMBOL → null

    if eventName == "transfer":
      GUARD topics.size != 4 → null
      from = topics[1].address
      to = topics[2].address
      amount = getAmountFromData(event.data)
      GUARD i128_is_negative(amount) → null
      GUARD NOT res.subtractAssetBalance(
        from, asset, amount) → null
      GUARD NOT res.addAssetBalance(
        to, asset, amount) → null

    else if eventName == "mint":
      GUARD topics.size != 3 → null
      to = topics[1].address
      amount = getAmountFromData(event.data)
      GUARD i128_is_negative(amount) → null
      GUARD NOT res.addAssetBalance(
        to, asset, amount) → null

    else if eventName == "burn"
            or "clawback":
      GUARD topics.size != 3 → null
      from = topics[1].address
      amount = getAmountFromData(event.data)
      GUARD i128_is_negative(amount) → null
      GUARD NOT res.subtractAssetBalance(
        from, asset, amount) → null

    else if eventName == "set_authorized":
      GUARD topics.size != 3 → null
      id = topics[1].address
      GUARD event.data.type != BOOL → null
      "We only need the value from the last"
      "set_authorized event"
      res.mIsAuthorized[id][asset] = event.data.b

  → res
```

**Calls**: [addAssetBalance](#helper-aggregatedeventsaddassetbalance), [subtractAssetBalance](#helper-aggregatedeventssubtractassetbalance), [getAmountFromData](#helper-getamountfromdata)

### checkOnOperationApply

"Note that this invariant only verifies balance changes in the
context of an operation. The fee events should not be accounted for here."

```
checkOnOperationApply(operation, result, ltxDelta,
                      events, app):
  sacContractIDs = {}
  maybeAgg = aggregateEventDiffs(
    networkID, sacContractIDs, events)
  GUARD maybeAgg is null
    → "received invalid events"

  for each delta in ltxDelta.entry:
    res = verifyEventsDelta(
      maybeAgg, sacContractIDs,
      delta.current, delta.previous,
      app, ltxDelta.header.current.ledgerVersion)
    GUARD res not empty → res

  "Ensure all event diffs were consumed"
  for each (addr, assetMap) in maybeAgg.mEventAmounts:
    for each (asset, amount) in assetMap:
      GUARD amount != I128ZERO
        → "Some event diffs not consumed"

  → success
```

**Calls**: [aggregateEventDiffs](#aggregateeventdiffs), [calculateDeltaBalance](#helper-calculatedeltabalance)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~500   | ~230       |
| Functions     | 11     | 10         |
