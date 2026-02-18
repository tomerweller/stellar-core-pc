## Pseudocode: stellar-core/src/herder/Upgrades.cpp

Ledger upgrade proposal, validation, and application logic. Handles
protocol version bumps, base fee/reserve changes, tx set size limits,
flags, Soroban config upgrades, and max Soroban tx set size. Includes
liability preparation for protocol v10 upgrades and config upgrade
set validation/application.

CONST UPGRADE_EXPIRATION_HOURS = 12

STATE_MACHINE: UpdateOfferResult
  STATES: [Unchanged, Adjusted, AdjustedToZero, Erase]

---

### Helper: readMaxSorobanTxSetSize

```
readMaxSorobanTxSetSize(ls):
  key = CONFIG_SETTING(CONTRACT_EXECUTION_LANES)
  → ls.load(key).contractExecutionLanes
      .ledgerMaxTxCount
```

---

### Helper: upgradeMaxSorobanTxSetSize

```
upgradeMaxSorobanTxSetSize(ltx, maxTxSetSize):
  key = CONFIG_SETTING(CONTRACT_EXECUTION_LANES)
  MUTATE ltx.load(key)
    .contractExecutionLanes.ledgerMaxTxCount
    = maxTxSetSize
```

---

### UpgradeParameters::toJson

```
toJson():
  → serialize(this) as JSON via cereal
```

---

### UpgradeParameters::toDebugJson

```
toDebugJson(ls):
  json = parse(toJson())

  if configUpgradeSetKey is set:
    json["configupgradeinfo"]["configupgradesetkey"]
      = json["configupgradesetkey"]
    remove json["configupgradesetkey"]

    upgradeSet = ConfigUpgradeSetFrame.makeFromKey(
      ls, configUpgradeSetKey)
    if upgradeSet exists:
      json["configupgradeinfo"]["configupgradeset"]
        = parse(upgradeSet.toJson())

  → json as styled string
```

---

### Helper: rewriteOptionalFieldKeys

"When transitioning from C++14 to C++17, we migrated
from a custom implementation of optional types, to
using std::optional."
"We do a very crude (but safe) string-level rewrite"

```
rewriteOptionalFieldKeys(s):
  replace '"has": false' → '"nullopt": true'
  replace '"has": true'  → '"nullopt": false'
  replace '"val":'       → '"data":'
  → s
```

---

### UpgradeParameters::fromJson

```
fromJson(s):
  s1 = rewriteOptionalFieldKeys(s)
  deserialize(s1) into this via cereal
```

---

### setParameters

```
setParameters(params, cfg):
  if params.protocolVersion is set
     AND params.protocolVersion > cfg.LEDGER_PROTOCOL_VERSION:
    → error "Protocol version error"
  mParams = params
```

---

### createUpgradesFor

```
createUpgradesFor(lclHeader, ls):
  result = []
  GUARD NOT timeForUpgrade(lclHeader.closeTime)
    → []

  if params.protocolVersion is set
     AND lclHeader.ledgerVersion
         != params.protocolVersion:
    result.append(UPGRADE_VERSION(
      params.protocolVersion))

  if params.baseFee is set
     AND lclHeader.baseFee != params.baseFee:
    result.append(UPGRADE_BASE_FEE(params.baseFee))

  if params.maxTxSetSize is set
     AND lclHeader.maxTxSetSize
         != params.maxTxSetSize:
    result.append(UPGRADE_MAX_TX_SET_SIZE(
      params.maxTxSetSize))

  if params.baseReserve is set
     AND lclHeader.baseReserve != params.baseReserve:
    result.append(UPGRADE_BASE_RESERVE(
      params.baseReserve))

  if params.flags is set
     AND getFlags(lclHeader) != params.flags:
    result.append(UPGRADE_FLAGS(params.flags))

  if params.maxSorobanTxSetSize is set:
    @version(>= SOROBAN_PROTOCOL_VERSION):
      if readMaxSorobanTxSetSize(ls)
         != params.maxSorobanTxSetSize:
        result.append(UPGRADE_MAX_SOROBAN_TX_SET_SIZE(
          params.maxSorobanTxSetSize))

  if params.configUpgradeSetKey is set:
    cfgUpgrade = ConfigUpgradeSetFrame.makeFromKey(
      ls, params.configUpgradeSetKey)
    if cfgUpgrade exists
       AND cfgUpgrade.isValidForApply == VALID
       AND cfgUpgrade.upgradeNeeded(ls):
      result.append(UPGRADE_CONFIG(
        cfgUpgrade.getKey()))

  → result
```

**Calls**: `timeForUpgrade`, `readMaxSorobanTxSetSize`, `ConfigUpgradeSetFrame::makeFromKey`, `ConfigUpgradeSetFrame::upgradeNeeded`

---

### applyTo

```
applyTo(upgrade, app, ltx):
  switch upgrade.type:
    VERSION:
      applyVersionUpgrade(app, ltx,
        upgrade.newLedgerVersion)

    BASE_FEE:
      MUTATE ltx.header.baseFee
        = upgrade.newBaseFee

    MAX_TX_SET_SIZE:
      MUTATE ltx.header.maxTxSetSize
        = upgrade.newMaxTxSetSize

    BASE_RESERVE:
      applyReserveUpgrade(ltx,
        upgrade.newBaseReserve)

    FLAGS:
      MUTATE ltx.header.flags = upgrade.newFlags

    CONFIG:
      cfgUpgrade = ConfigUpgradeSetFrame
        .makeFromKey(ltx, upgrade.newConfig)
      GUARD cfgUpgrade is null
        → error "Failed to retrieve valid config"
      GUARD cfgUpgrade.isValidForApply != VALID
        → error "config upgrade set no longer valid"
      cfgUpgrade.applyTo(ltx, app)

    MAX_SOROBAN_TX_SET_SIZE:
      upgradeMaxSorobanTxSetSize(
        ltx, upgrade.newMaxSorobanTxSetSize)

    default:
      → error "Unknown upgrade type"
```

**Calls**: `applyVersionUpgrade`, `applyReserveUpgrade`, `ConfigUpgradeSetFrame::applyTo`, `upgradeMaxSorobanTxSetSize`

---

### removeUpgrades

"If the upgrade time has been surpassed by more than
UPGRADE_EXPIRATION_HOURS, then remove all upgrades.
This is done so nodes that come up with outdated
upgrades don't attempt to change the network"

```
removeUpgrades(beginUpdates, endUpdates,
               closeTime, out updated):
  updated = false
  res = params

  if res.upgradeTime + UPGRADE_EXPIRATION_HOURS
     <= from_time_t(closeTime):
    "reset all parameters that are set"
    resetIfSet(res.protocolVersion)
    resetIfSet(res.baseFee)
    resetIfSet(res.maxTxSetSize)
    resetIfSet(res.maxSorobanTxSetSize)
    resetIfSet(res.baseReserve)
    resetIfSet(res.flags)
    if res.configUpgradeSetKey is set:
      res.configUpgradeSetKey = null
      updated = true
    → res

  for each upgrade in [beginUpdates..endUpdates):
    lu = deserialize LedgerUpgrade from upgrade
    GUARD deserialization fails → skip

    switch lu.type:
      VERSION:
        resetIfMatches(res.protocolVersion,
                       lu.newLedgerVersion)
      BASE_FEE:
        resetIfMatches(res.baseFee, lu.newBaseFee)
      MAX_TX_SET_SIZE:
        resetIfMatches(res.maxTxSetSize,
                       lu.newMaxTxSetSize)
      BASE_RESERVE:
        resetIfMatches(res.baseReserve,
                       lu.newBaseReserve)
      FLAGS:
        resetIfMatches(res.flags, lu.newFlags)
      CONFIG:
        if res.configUpgradeSetKey is set
           AND res.configUpgradeSetKey
               == lu.newConfig:
          res.configUpgradeSetKey = null
          updated = true
      MAX_SOROBAN_TX_SET_SIZE:
        resetIfMatches(res.maxSorobanTxSetSize,
                       lu.newMaxSorobanTxSetSize)
  → res
```

---

### isValidForApply

```
isValidForApply(opaqueUpgrade, out upgrade,
                app, ls):
  upgrade = deserialize from opaqueUpgrade
  GUARD deserialization fails → XDR_INVALID

  version = ls.ledgerHeader.ledgerVersion
  res = true

  switch upgrade.type:
    VERSION:
      newVersion = upgrade.newLedgerVersion
      "only allow upgrades to a supported version"
      res = res AND newVersion
            <= config.LEDGER_PROTOCOL_VERSION
      "enforce versions strictly monotonic"
      res = res AND newVersion > version

    BASE_FEE:
      res = res AND upgrade.newBaseFee != 0

    MAX_TX_SET_SIZE:
      "any size is allowed"

    BASE_RESERVE:
      res = res AND upgrade.newBaseReserve != 0

    FLAGS:
      @version(>= 18):
        res = res AND
          (upgrade.newFlags & ~MASK_LEDGER_HEADER_FLAGS) == 0
      @version(< 18):
        res = false

    CONFIG:
      @version(< SOROBAN_PROTOCOL_VERSION):
        → INVALID
      cfgUpgrade = ConfigUpgradeSetFrame
        .makeFromKey(ls, upgrade.newConfig)
      GUARD cfgUpgrade is null → INVALID
      configValid = cfgUpgrade.isValidForApply()
      if configValid == XDR_INVALID:
        → XDR_INVALID
      res = res AND configValid == VALID

    MAX_SOROBAN_TX_SET_SIZE:
      @version(< SOROBAN_PROTOCOL_VERSION):
        → INVALID
      "Any size is valid"

    default:
      res = false

  → VALID if res, else INVALID
```

**Calls**: `ConfigUpgradeSetFrame::makeFromKey`, `ConfigUpgradeSetFrame::isValidForApply`

---

### isValidForNomination

```
isValidForNomination(upgrade, ls):
  GUARD NOT timeForUpgrade(
    ls.ledgerHeader.scpValue.closeTime)
    → false

  switch upgrade.type:
    VERSION:
      → params.protocolVersion is set
        AND upgrade.newLedgerVersion
            == params.protocolVersion
    BASE_FEE:
      → params.baseFee is set
        AND upgrade.newBaseFee == params.baseFee
    MAX_TX_SET_SIZE:
      → params.maxTxSetSize is set
        AND upgrade.newMaxTxSetSize
            == params.maxTxSetSize
    BASE_RESERVE:
      → params.baseReserve is set
        AND upgrade.newBaseReserve
            == params.baseReserve
    FLAGS:
      → params.flags is set
        AND upgrade.newFlags == params.flags
    CONFIG:
      GUARD params.configUpgradeSetKey not set
        → false
      cfgUpgrade = ConfigUpgradeSetFrame
        .makeFromKey(ls, upgrade.newConfig)
      → cfgUpgrade exists
        AND cfgUpgrade.isConsistentWith(
          ConfigUpgradeSetFrame.makeFromKey(
            ls, params.configUpgradeSetKey))
    MAX_SOROBAN_TX_SET_SIZE:
      → params.maxSorobanTxSetSize is set
        AND upgrade.newMaxSorobanTxSetSize
            == params.maxSorobanTxSetSize
    default:
      → false
```

**Calls**: `timeForUpgrade`, `ConfigUpgradeSetFrame::makeFromKey`, `ConfigUpgradeSetFrame::isConsistentWith`

---

### isValid

```
isValid(upgrade, out upgradeType, nomination, app):
  ls = LedgerSnapshot(app)
  res = isValidForApply(upgrade, lupgrade, app, ls)
        == VALID
  if nomination:
    res = res AND isValidForNomination(lupgrade, ls)
  if res:
    upgradeType = lupgrade.type
  → res
```

**Calls**: `isValidForApply`, `isValidForNomination`

---

### timeForUpgrade

```
timeForUpgrade(time):
  → params.upgradeTime <= from_time_t(time)
```

---

### Helper: addLiabilities

```
addLiabilities(liabilities, accountID,
               asset, delta):
  iter = liabilities.insert(asset, 0)
  "issuer for own asset has unlimited liabilities"
  GUARD asset is not native
        AND accountID == getIssuer(asset)
    → return

  if iter.value exists:
    if NOT addBalance(iter.value, delta):
      iter.value = null
      NOTE: "null indicates int64 overflow"
```

---

### Helper: getAvailableBalanceExcludingLiabilities

```
getAvailableBalanceExcludingLiabilities(
    accountID, asset, balanceAboveReserve, ltx):
  if asset is NATIVE:
    → balanceAboveReserve

  if accountID == getIssuer(asset):
    → INT64_MAX
  else:
    trust = loadTrustLine(ltx, accountID, asset)
    if trust exists
       AND trust.isAuthorizedToMaintainLiabilities:
      → trust.balance
    → 0
```

---

### Helper: getAvailableLimitExcludingLiabilities

```
getAvailableLimitExcludingLiabilities(
    accountID, asset, balance, ltx):
  if asset is NATIVE:
    → INT64_MAX - balance

  if accountID == getIssuer(asset):
    → INT64_MAX
  else:
    trust = loadTrustLine(ltx, accountID, asset)
    if trust exists
       AND isAuthorizedToMaintainLiabilities(trust):
      → trust.limit - trust.balance
    → 0
```

---

### Helper: shouldDeleteOffer

```
shouldDeleteOffer(asset, effectiveBalance,
                  liabilities, getCap):
  iter = liabilities.find(asset)
  GUARD iter not found
    → error "liabilities were not calculated"
  "Offers should be deleted if liabilities exceed
   INT64_MAX (nullptr) or if there are excess
   liabilities"
  if iter.value is null:
    → true
  → iter.value > getCap(asset, effectiveBalance)
```

---

### Helper: updateOffer

```
updateOffer(offerEntry, balance, balanceAboveReserve,
            liabilities, initialBuyingLiabilities,
            initialSellingLiabilities, ltx, header):
  offer = offerEntry.data.offer

  erase = shouldDeleteOffer(offer.selling,
    balanceAboveReserve,
    initialSellingLiabilities,
    getAvailableBalanceExcludingLiabilities)
  erase = erase OR shouldDeleteOffer(offer.buying,
    balance, initialBuyingLiabilities,
    getAvailableLimitExcludingLiabilities)
  res = Erase if erase, else Unchanged

  "If not erase, check adjustOffer threshold"
  if NOT erase AND adjustOffer(
       offer.price, offer.amount, INT64_MAX) == 0:
    erase = true
    res = AdjustedToZero

  if NOT erase:
    adjAmount = adjustOffer(
      offer.price, offer.amount, INT64_MAX)
    if adjAmount != offer.amount:
      MUTATE offer.amount = adjAmount
      res = Adjusted

    "accumulate buying liabilities"
    if offer.buying is not issuer's own:
      MUTATE liabilities[offer.buying].buying +=
        getOfferBuyingLiabilities(header, offerEntry)
    "accumulate selling liabilities"
    if offer.selling is not issuer's own:
      MUTATE liabilities[offer.selling].selling +=
        getOfferSellingLiabilities(header, offerEntry)

  → res
```

**Calls**: `shouldDeleteOffer`, `adjustOffer`, `getOfferBuyingLiabilities`, `getOfferSellingLiabilities`
REF: OfferExchange::adjustOffer

---

### Helper: getOfferAccountMinBalances

```
getOfferAccountMinBalances(ltx, header,
                           offersByAccount):
  minBalanceMap = {}
  for each (accountID, offers) in offersByAccount:
    account = loadAccount(ltx, accountID)
    GUARD account not found
      → error "account does not exist"
    minBalance = getMinBalance(header, account)
    minBalanceMap[accountID] = minBalance
  → minBalanceMap
```

---

### Helper: eraseOfferWithPossibleSponsorship

```
eraseOfferWithPossibleSponsorship(ltx, header,
    offerEntry, accountEntry, changedAccounts):
  isSponsored = offerEntry.ext.v == 1
    AND offerEntry.ext.v1.sponsoringID is set
  if isSponsored:
    changedAccounts.insert(sponsoringAccount)

  "This function can't throw here because -
   If offer is sponsored -
   1. ledger version >= 14 is guaranteed
   2. numSponsoring for the sponsoring account will
      be at least 1
   3. The sponsored account will have 1 subEntry
      and 1 numSponsored because of this offer"
  removeEntryWithPossibleSponsorship(
    ltx, header, offerEntry, accountEntry)
  offerEntry.erase()
```

REF: SponsorshipUtils::removeEntryWithPossibleSponsorship

---

### Helper: prepareLiabilities

"This function is used to bring offers and liabilities
into a valid state."
"For every account that has offers:
  1. Calculate total liabilities for each asset
  2. For every asset with excess liabilities, erase
     all offers for that asset
  3. Update liabilities to reflect remaining offers"
"It is essential to note that excess liabilities are
determined only using the initial result of step (1),
so it does not matter what order the offers are
processed."

```
prepareLiabilities(ltx, header):
  offersByAccount = ltx.loadAllOffers()
  changedAccounts = {}
  nChangedTrustLines = 0

  "Keep track of original minBalances before
   sponsorship changes from deleted offers"
  minBalanceMap = getOfferAccountMinBalances(
    ltx, header, offersByAccount)

  for each (accountID, offers) in offersByAccount:
    "nullptr indicates int64 overflow"
    initialBuyingLiabilities = {}
    initialSellingLiabilities = {}
    for each offerEntry in offers:
      addLiabilities(initialBuyingLiabilities,
        offer.sellerID, offer.buying,
        getOfferBuyingLiabilities(header, offerEntry))
      addLiabilities(initialSellingLiabilities,
        offer.sellerID, offer.selling,
        getOfferSellingLiabilities(header, offerEntry))

    account = loadAccount(ltx, accountID)
    GUARD account not found
      → error "account does not exist"
    accountBefore = snapshot(account)

    balance = account.balance
    minBalance = minBalanceMap[accountID]
    "balanceAboveReserve must exclude native selling
     liabilities, since these are being recalculated"
    balanceAboveReserve = balance - minBalance

    liabilities = {}
    for each offerEntry in offers:
      res = updateOffer(offerEntry, balance,
        balanceAboveReserve, liabilities,
        initialBuyingLiabilities,
        initialSellingLiabilities, ltx, header)
      if res == AdjustedToZero OR res == Erase:
        eraseOfferWithPossibleSponsorship(
          ltx, header, offerEntry,
          account, changedAccounts)
      count[res]++

    "Update liabilities on accounts/trustlines"
    for each (asset, liab) in liabilities:
      if asset is NATIVE:
        deltaSelling = liab.selling
          - getSellingLiabilities(header, account)
        deltaBuying = liab.buying
          - getBuyingLiabilities(header, account)
        MUTATE account selling liabilities
          += deltaSelling
        MUTATE account buying liabilities
          += deltaBuying
      else:
        trustEntry = loadTrustLine(
          ltx, accountID, asset)
        deltaSelling = liab.selling
          - trustEntry.getSellingLiabilities
        deltaBuying = liab.buying
          - trustEntry.getBuyingLiabilities

        "The deltas could be negative when liabilities
         were introduced in ledgerVersion 10. This was
         fixed in ledgerVersion 11"
        @version(>= 11):
          GUARD deltaSelling > 0 OR deltaBuying > 0
            → error "invalid liabilities delta"

        MUTATE trustEntry selling liabilities
          += deltaSelling
        MUTATE trustEntry buying liabilities
          += deltaBuying

    if account changed from accountBefore:
      changedAccounts.insert(accountID)
```

**Calls**: `getOfferAccountMinBalances`, `updateOffer`, `eraseOfferWithPossibleSponsorship`, `addLiabilities`

---

### Helper: needUpgradeToVersion

```
needUpgradeToVersion(targetVersion,
                     prevVersion, newVersion):
  → prevVersion < targetVersion
    AND newVersion >= targetVersion
```

---

### Helper: upgradeFromProtocol15To16

```
upgradeFromProtocol15To16(ltx):
  GUARD NOT isProductionNetwork → return

  sellerID = "GBGP52..."
  offerID = 289733046
  offer = loadOffer(ltx, sellerID, offerID)

  if offer exists:
    "Seller exists if offer exists"
    GUARD account has ExtensionV2
      → return (cannot complete upgrade)

    sponsorID = "GAS3CQ..."
    if offer is sponsored by sponsorID:
      MUTATE offer.ext.v = 0
        NOTE: "Sponsorship removed from offer"
      → return
```

---

### applyVersionUpgrade

```
applyVersionUpgrade(app, ltx, newVersion):
  prevVersion = ltx.header.ledgerVersion
  MUTATE ltx.header.ledgerVersion = newVersion

  if needUpgradeToVersion(V_10, prevVersion,
                          newVersion):
    prepareLiabilities(ltx, header)

  if prevVersion == V_15 AND newVersion == V_16:
    upgradeFromProtocol15To16(ltx)

  if needUpgradeToVersion(SOROBAN_PROTOCOL_VERSION,
                          prevVersion, newVersion):
    SorobanNetworkConfig
      .createLedgerEntriesForV20(ltx, app)

  if needUpgradeToVersion(V_21, prevVersion,
                          newVersion):
    SorobanNetworkConfig
      .createCostTypesForV21(ltx, app)

  if needUpgradeToVersion(V_22, prevVersion,
                          newVersion):
    SorobanNetworkConfig
      .createCostTypesForV22(ltx, app)

  if needUpgradeToVersion(V_23, prevVersion,
                          newVersion):
    SorobanNetworkConfig
      .createAndUpdateLedgerEntriesForV23(ltx, app)

  if needUpgradeToVersion(V_25, prevVersion,
                          newVersion):
    enableRustDalekVerify()
    SorobanNetworkConfig
      .createCostTypesForV25(ltx, app)

  "Starting from protocol 23 we need to fully
   override the Soroban in-memory state size
   on upgrade"
  @version(>= 23):
    app.ledgerManager
      .handleUpgradeAffectingSorobanInMemoryStateSize(
        ltx)

  if prevVersion == V_23 AND newVersion == V_24
     AND isProductionNetwork:
    "Reflect the 3.1879035 XLM burn in p23
     in the fee pool for p24"
    MUTATE ltx.header.feePool += 31879035
```

**Calls**: `prepareLiabilities`, `upgradeFromProtocol15To16`, `SorobanNetworkConfig::createLedgerEntriesForV20`, `SorobanNetworkConfig::createCostTypesForV21`, `SorobanNetworkConfig::createCostTypesForV22`, `SorobanNetworkConfig::createAndUpdateLedgerEntriesForV23`, `SorobanNetworkConfig::createCostTypesForV25`

---

### applyReserveUpgrade

```
applyReserveUpgrade(ltx, newReserve):
  didReserveIncrease =
    newReserve > ltx.header.baseReserve
  MUTATE ltx.header.baseReserve = newReserve

  @version(>= 10):
    if didReserveIncrease:
      prepareLiabilities(ltx, header)
```

**Calls**: `prepareLiabilities`

---

### ConfigUpgradeSetFrame::makeFromKey

```
makeFromKey(ls, key):
  lk = getLedgerKey(key)
  entry = ls.load(lk)
  GUARD entry is null → null

  ttlEntry = ls.load(getTTLKey(lk))
  ASSERT: ttlEntry exists
  GUARD NOT isLive(ttlEntry, currentLedgerSeq)
    → null

  contractData = entry.data.contractData
  GUARD contractData.val.type != SCV_BYTES
        OR contractData.durability != TEMPORARY
    → null

  upgradeSet = deserialize ConfigUpgradeSet
    from contractData.val.bytes
  GUARD deserialization fails → null

  → new ConfigUpgradeSetFrame(
      upgradeSet, key, ledgerVersion)
```

---

### ConfigUpgradeSetFrame::isValidXDR

```
isValidXDR(upgradeSet, key):
  GUARD key.contentHash
        != sha256(serialize(upgradeSet))
    → false

  GUARD upgradeSet.updatedEntry is empty
    → false

  GUARD entries are NOT sorted by configSettingID
    → false

  GUARD entries have duplicates by configSettingID
    → false

  → true
```

---

### ConfigUpgradeSetFrame::getLedgerKey

```
getLedgerKey(upgradeKey):
  v = SCV_BYTES(upgradeKey.contentHash)

  lk = LedgerKey(CONTRACT_DATA)
  lk.contract = SC_ADDRESS_TYPE_CONTRACT(
    upgradeKey.contractID)
  lk.key = v
  lk.durability = TEMPORARY
  → lk
```

---

### ConfigUpgradeSetFrame::upgradeNeeded

```
upgradeNeeded(ls):
  @version(< SOROBAN_PROTOCOL_VERSION):
    → false

  for each updatedEntry in configUpgradeSet.updatedEntry:
    key = CONFIG_SETTING(updatedEntry.configSettingID)
    current = ls.load(key).data.configSetting
    if current != updatedEntry:
      → true
  → false
```

---

### ConfigUpgradeSetFrame::applyTo

```
applyTo(ltx, app):
  writeLiveSorobanStateSizeWindow = false
  hasMemorySettingsUpgrade = false

  for each updatedEntry in configUpgradeSet.updatedEntry:
    key = CONFIG_SETTING(updatedEntry.configSettingID)
    currentEntry = ltx.load(key).data.configSetting

    if updatedEntry.id == STATE_ARCHIVAL
       AND currentEntry.stateArchivalSettings
           .liveSorobanStateSizeWindowSampleSize
         != updatedEntry.stateArchivalSettings
           .liveSorobanStateSizeWindowSampleSize:
      writeLiveSorobanStateSizeWindow = true

    if updatedEntry.id
       == CONTRACT_COST_PARAMS_MEMORY_BYTES:
      hasMemorySettingsUpgrade = true

    MUTATE currentEntry = updatedEntry

  "If there was an upgrade for the Soroban state
   size window, truncate or increase the snapshot
   window"
  if writeLiveSorobanStateSizeWindow:
    SorobanNetworkConfig
      .maybeUpdateSorobanStateSizeWindowSize(ltx)

  "If there was an upgrade for memory cost settings,
   recompute current state size"
  if hasMemorySettingsUpgrade:
    app.ledgerManager
      .handleUpgradeAffectingSorobanInMemoryStateSize(
        ltx)
```

**Calls**: `SorobanNetworkConfig::maybeUpdateSorobanStateSizeWindowSize`, `LedgerManager::handleUpgradeAffectingSorobanInMemoryStateSize`

---

### ConfigUpgradeSetFrame::isConsistentWith

```
isConsistentWith(scheduledUpgrade):
  GUARD scheduledUpgrade is null → false
  → key == scheduledUpgrade.getKey()
```

---

### ConfigUpgradeSetFrame::isValidForApply

```
isValidForApply():
  GUARD NOT validXDR → XDR_INVALID

  for each cfg in configUpgradeSet.updatedEntry:
    if NOT SorobanNetworkConfig
           .isValidConfigSettingEntry(cfg,
             ledgerVersion)
       OR SorobanNetworkConfig
           .isNonUpgradeableConfigSettingEntry(cfg):
      → INVALID

  → VALID
```

**Calls**: `SorobanNetworkConfig::isValidConfigSettingEntry`, `SorobanNetworkConfig::isNonUpgradeableConfigSettingEntry`

---

### dropAll

```
dropAll(db):
  DROP TABLE IF EXISTS upgradehistory
  CREATE TABLE upgradehistory (
    ledgerseq INT NOT NULL,
    upgradeindex INT NOT NULL,
    upgrade TEXT NOT NULL,
    changes TEXT NOT NULL,
    PRIMARY KEY (ledgerseq, upgradeindex))
  CREATE INDEX upgradehistbyseq
    ON upgradehistory (ledgerseq)
```

---

### dropSupportUpgradeHistory

```
dropSupportUpgradeHistory(db):
  DROP TABLE IF EXISTS upgradehistory
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1350  | ~490       |
| Functions     | 30     | 30         |
