## Pseudocode: stellar-core/src/transactions/EventManager.cpp

Manages SAC (Stellar Asset Contract) event emission for classic and Soroban operations. Provides three manager types: DiagnosticEventManager for Soroban diagnostics, OpEventManager for per-operation contract events (transfer, mint, burn, clawback, set_authorized), and TxEventManager for transaction-level fee events.

### Helper: classicEventsEnabled

```
classicEventsEnabled(protocolVersion, config):
  @version(>=23):
    -> config.EMIT_CLASSIC_EVENTS
  @version(<23):
    -> config.BACKFILL_STELLAR_ASSET_EVENTS
```

### getAssetFromEvent

"The last topic will be the SEP-0011 asset string for the SAC"

```
getAssetFromEvent(event, networkID):
  GUARD !event.contractID          -> none
  topics = event.body.v0().topics
  GUARD topics is empty            -> none

  assetVal = topics[last]
  GUARD assetVal.type != SCV_STRING -> none

  assetStr = assetVal.str()
  if assetStr == "native":
    asset.type = ASSET_TYPE_NATIVE
  else:
    delimPos = find ':' in assetStr
    GUARD no ':' or ':' is last char -> none

    issuerStr = assetStr after ':'
    GUARD issuerStr is invalid key   -> none

    assetName = assetStr before ':'
    if assetName.length <= 4:
      asset.type = CREDIT_ALPHANUM4
      asset.code = assetName
      asset.issuer = issuer
    else if assetName.length <= 12:
      asset.type = CREDIT_ALPHANUM12
      asset.code = assetName
      asset.issuer = issuer
    else:
      -> none

    "protocol version check only used for poolShareAssets"
    GUARD !isAssetValid(asset, 0)   -> none

  hash = getAssetContractID(networkID, asset)
  GUARD hash != event.contractID    -> none

  -> asset
```

### getPossibleMuxedData

```
getPossibleMuxedData(to, amount, memo, allowMuxedIdOrMemo):
  is_to_mux = to.type is MUXED_ACCOUNT
  amountVal = makeI128SCVal(amount)
  is_to_account_with_memo =
    to.type is ACCOUNT and memo != NONE

  if !allowMuxedIdOrMemo or
     (!is_to_mux and !is_to_account_with_memo):
    -> amountVal

  data = MAP {
    "amount" -> amountVal,
    "to_muxed_id" -> (muxID if muxed, else memo)
  }
  -> data
```

### DiagnosticEventManager::createForApply

```
createForApply(metaEnabled, tx, config):
  enabled = metaEnabled
    and tx.isSoroban()
    and config.ENABLE_SOROBAN_DIAGNOSTIC_EVENTS
  -> DiagnosticEventManager(enabled)
```

### DiagnosticEventManager::createForValidation

```
createForValidation(config):
  -> DiagnosticEventManager(
       config.ENABLE_DIAGNOSTICS_FOR_TX_SUBMISSION)
```

### DiagnosticEventManager::pushEvent

```
pushEvent(event):
  if mEnabled:
    ASSERT: !mFinalized
    append event to mBuffer
```

### DiagnosticEventManager::pushError

```
pushError(ty, code, message, args):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized

  create DIAGNOSTIC ContractEvent:
    topics = [symbol("error"), error(ty, code)]
    if args is empty:
      data = SCV_STRING(message)
    else:
      data = SCV_VEC [message, ...args]

  append event to mBuffer
```

### DiagnosticEventManager::finalize

```
finalize():
  ASSERT: !mFinalized
  mFinalized = true
  -> move mBuffer
```

### OpEventManager constructor

```
OpEventManager(metaEnabled, isSoroban,
               protocolVersion, networkID,
               memo, config):
  mEnabled = metaEnabled
    and (isSoroban or classicEventsEnabled(...))
  mUpdateSACEventsToProtocol23Format =
    config.BACKFILL_STELLAR_ASSET_EVENTS
    and protocolVersion < 23
```

**Calls**: [classicEventsEnabled](#helper-classiceventsEnabled)

### eventsForClaimAtoms

```
eventsForClaimAtoms(source, claimAtoms):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized

  sourceSCAddress = makeMuxedAccountAddress(source)
  for each atom in claimAtoms:
    switch atom.type:
      CLAIM_ATOM_TYPE_V0:
        seller = atom.v0.sellerEd25519
        emit transfer(assetBought, source->seller)
        emit transfer(assetSold, seller->source)

      CLAIM_ATOM_TYPE_ORDER_BOOK:
        seller = atom.orderBook.sellerID
        emit transfer(assetBought, source->seller)
        emit transfer(assetSold, seller->source)

      CLAIM_ATOM_TYPE_LIQUIDITY_POOL:
        poolID = atom.liquidityPool.poolID
        emit transfer(assetBought, source->pool)
        emit transfer(assetSold, pool->source)
```

**Calls**: [eventForTransferWithIssuerCheck](#eventfortransferwithissuercheck)

### eventForTransferWithIssuerCheck

```
eventForTransferWithIssuerCheck(asset, from, to,
                                amount, allowMuxedIdOrMemo):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized

  fromIsIssuer = isIssuer(from, asset)
  toIsIssuer = isIssuer(to, asset)

  if fromIsIssuer and toIsIssuer:
    newTransferEvent(...)
  else if fromIsIssuer:
    newMintEvent(asset, to, amount, ...)
  else if toIsIssuer:
    newBurnEvent(asset, from, amount)
  else:
    newTransferEvent(...)
```

**Calls**: [newTransferEvent](#newtransferevent), [newMintEvent](#newmintevent), [newBurnEvent](#newburnevent)

### newTransferEvent

```
newTransferEvent(asset, from, to, amount,
                 allowMuxedIdOrMemo):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized

  ev.type = CONTRACT
  ev.contractID = getAssetContractID(networkID, asset)
  topics = ["transfer",
            dropMuxedInfo(from),
            dropMuxedInfo(to),
            sep0011AssetString(asset)]
  ev.data = getPossibleMuxedData(to, amount,
              memo, allowMuxedIdOrMemo)
  append ev to mContractEvents
```

**Calls**: [getPossibleMuxedData](#getpossiblemuxeddata)

### makeMintEvent

```
makeMintEvent(asset, to, amount, allowMuxedIdOrMemo):
  ASSERT: !mFinalized
  ev.type = CONTRACT
  ev.contractID = getAssetContractID(networkID, asset)
  topics = ["mint",
            dropMuxedInfo(to),
            sep0011AssetString(asset)]
  ev.data = getPossibleMuxedData(to, amount,
              memo, allowMuxedIdOrMemo)
  -> ev
```

**Calls**: [getPossibleMuxedData](#getpossiblemuxeddata)

### makeBurnEvent

```
makeBurnEvent(asset, from, amount):
  ASSERT: !mFinalized
  ev.type = CONTRACT
  ev.contractID = getAssetContractID(networkID, asset)
  topics = ["burn",
            dropMuxedInfo(from),
            sep0011AssetString(asset)]
  ev.data = makeI128SCVal(amount)
  -> ev
```

### newMintEvent

```
newMintEvent(asset, to, amount,
             allowMuxedIdOrMemo, insertAtBeginning):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized

  ev = makeMintEvent(asset, to, amount, ...)

  if insertAtBeginning:
    "only called pre protocol 8 in rare scenarios
     where XLM was minted"
    insert ev at front of mContractEvents
  else:
    append ev to mContractEvents
```

**Calls**: [makeMintEvent](#makemintevent)

### newBurnEvent

```
newBurnEvent(asset, from, amount):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized
  ev = makeBurnEvent(asset, from, amount)
  append ev to mContractEvents
```

**Calls**: [makeBurnEvent](#makeburnevent)

### newClawbackEvent

```
newClawbackEvent(asset, from, amount):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized
  ev.type = CONTRACT
  ev.contractID = getAssetContractID(networkID, asset)
  topics = ["clawback",
            dropMuxedInfo(from),
            sep0011AssetString(asset)]
  ev.data = makeI128SCVal(amount)
  append ev to mContractEvents
```

### newSetAuthorizedEvent

```
newSetAuthorizedEvent(asset, id, authorize):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized
  ev.type = CONTRACT
  ev.contractID = getAssetContractID(networkID, asset)
  topics = ["set_authorized", accountID(id),
            sep0011AssetString(asset)]
  ev.data = BOOL(authorize)
  append ev to mContractEvents
```

### setEvents

```
setEvents(events):
  GUARD !mEnabled -> return
  ASSERT: !mFinalized
  ASSERT: mContractEvents is empty
  mContractEvents = events

  GUARD !mUpdateSACEventsToProtocol23Format -> return

  "Modify backfilled SAC events to match V23 format"
  for each event in mContractEvents:
    asset = getAssetFromEvent(event, networkID)
    if no asset: continue

    eventName = topics[0].sym
    if eventName == "transfer":
      ASSERT: topics.size == 4
      fromIsIssuer = isIssuer(topics[1], asset)
      toIsIssuer = isIssuer(topics[2], asset)

      if (both issuer) or (neither issuer):
        continue

      "Exactly one of from or to is the issuer"
      if fromIsIssuer:
        topics[0] = "mint"
        remove topics[1]  (issuer/from)
      else:
        topics[0] = "burn"
        remove topics[2]  (issuer/to)

    else if eventName in ["mint","clawback",
                          "set_authorized"]:
      ASSERT: topics.size == 4
      "The admin should be the second topic"
      remove topics[1]
```

**Calls**: [getAssetFromEvent](#getassetfromevent)

### OpEventManager::finalize

```
finalize():
  ASSERT: !mFinalized
  mFinalized = true
  -> move mContractEvents
```

### TxEventManager constructor

```
TxEventManager(metaEnabled, protocolVersion,
               networkID, config):
  mEnabled = metaEnabled
    and classicEventsEnabled(protocolVersion, config)
```

**Calls**: [classicEventsEnabled](#helper-classiceventsEnabled)

### TxEventManager::newFeeEvent

```
newFeeEvent(feeSource, amount, stage):
  "We don't emit 0 fee events"
  GUARD !mEnabled or amount == 0 -> return
  ASSERT: !mFinalized

  ev.type = CONTRACT
  ev.contractID = lumenContractID(networkID)
  topics = ["fee", accountID(feeSource)]
  ev.data = makeI128SCVal(amount)
  append (stage, ev) to mTxEvents
```

### TxEventManager::finalize

```
finalize():
  ASSERT: !mFinalized
  mFinalized = true
  -> move mTxEvents
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~530   | ~260       |
| Functions     | 24     | 24         |
