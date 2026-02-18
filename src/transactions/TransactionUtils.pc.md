## Pseudocode: stellar-core/src/transactions/TransactionUtils.cpp

Utility functions for ledger entry construction, loading, balance/liability
management, authorization checks, flag validation, pool share revocation,
asset conversion, and Soroban value helpers.

---

### Constants

```
CONST ACCOUNT_SUBENTRY_LIMIT = 1000
CONST MAX_OFFERS_TO_CROSS = 1000
```

---

## Entry Extension Preparation

### prepareAccountEntryExtensionV1

```
if account.ext.version == 0:
  MUTATE account ext version = 1
  MUTATE account ext.v1 liabilities = {0, 0}
→ account.ext.v1
```

### prepareAccountEntryExtensionV2

```
extV1 = prepareAccountEntryExtensionV1(account)
if extV1.ext.version == 0:
  MUTATE extV1 ext version = 2
  MUTATE extV2 signerSponsoringIDs =
    resize(account.signers.size)
→ extV1.ext.v2
```

**Calls**: [prepareAccountEntryExtensionV1](#prepareaccountentryextensionv1)

### prepareAccountEntryExtensionV3

```
extV2 = prepareAccountEntryExtensionV2(account)
if extV2.ext.version == 0:
  MUTATE extV2 ext version = 3
  MUTATE extV3 seqLedger = 0
  MUTATE extV3 seqTime = 0
→ extV2.ext.v3
```

**Calls**: [prepareAccountEntryExtensionV2](#prepareaccountentryextensionv2)

### prepareTrustLineEntryExtensionV1

```
if trustline.ext.version == 0:
  MUTATE trustline ext version = 1
  MUTATE trustline ext.v1 liabilities = {0, 0}
→ trustline.ext.v1
```

### prepareTrustLineEntryExtensionV2

```
extV1 = prepareTrustLineEntryExtensionV1(trustline)
if extV1.ext.version == 0:
  MUTATE extV1 ext version = 2
  MUTATE extV1 ext.v2 liquidityPoolUseCount = 0
→ extV1.ext.v2
```

**Calls**: [prepareTrustLineEntryExtensionV1](#preparetrustlineentryextensionv1)

### prepareLedgerEntryExtensionV1

```
if entry.ext.version == 0:
  MUTATE entry ext version = 1
  MUTATE entry ext.v1 sponsoringID = none
→ entry.ext.v1
```

### setLedgerHeaderFlag

```
if header.ext.version == 0:
  MUTATE header ext version = 1
MUTATE header ext.v1 flags = flags
```

---

## Entry Extension Getters

### getAccountEntryExtensionV2

```
GUARD account.ext.v != 1 OR ext.v1.ext.v != 2
  → error "expected AccountEntry extension V2"
→ account.ext.v1.ext.v2
```

### getAccountEntryExtensionV3

```
GUARD account.ext.v != 1
  OR ext.v1.ext.v != 2
  OR ext.v1.ext.v2.ext.v != 3
  → error "expected AccountEntry extension V3"
→ account.ext.v1.ext.v2.ext.v3
```

### getTrustLineEntryExtensionV2

```
GUARD !hasTrustLineEntryExtV2(trustline)
  → error "expected TrustLineEntry extension V2"
→ trustline.ext.v1.ext.v2
```

**Calls**: [hasTrustLineEntryExtV2](#hastrustlineentryextv2)

### getLedgerEntryExtensionV1

```
GUARD entry.ext.v != 1
  → error "expected LedgerEntry extension V1"
→ entry.ext.v1
```

---

## Extension Presence Checks

### hasAccountEntryExtV2

```
→ account.ext.v == 1 AND ext.v1.ext.v == 2
```

### hasAccountEntryExtV3

```
→ account.ext.v == 1
  AND ext.v1.ext.v == 2
  AND ext.v1.ext.v2.ext.v == 3
```

### hasTrustLineEntryExtV2

```
→ trustline.ext.v == 1 AND ext.v1.ext.v == 2
```

---

## LedgerKey Constructors

### accountKey

```
→ LedgerKey(ACCOUNT, accountID)
```

### trustlineKey

```
→ LedgerKey(TRUSTLINE, accountID, asset)
```

### offerKey

```
→ LedgerKey(OFFER, sellerID, offerID)
```

### dataKey

```
→ LedgerKey(DATA, accountID, dataName)
```

### claimableBalanceKey

```
→ LedgerKey(CLAIMABLE_BALANCE, balanceID)
```

### liquidityPoolKey

```
→ LedgerKey(LIQUIDITY_POOL, poolID)
```

### poolShareTrustLineKey

```
→ LedgerKey(TRUSTLINE, accountID,
    asset(POOL_SHARE, poolID))
```

### configSettingKey

```
→ LedgerKey(CONFIG_SETTING, configSettingID)
```

### contractDataKey

```
→ LedgerKey(CONTRACT_DATA, contract, key, durability)
```

### contractCodeKey

```
→ LedgerKey(CONTRACT_CODE, hash)
```

### sponsorshipKey

```
→ InternalLedgerKey::makeSponsorshipKey(sponsoredID)
```

### sponsorshipCounterKey

```
→ InternalLedgerKey::makeSponsorshipCounterKey(
    sponsoringID)
```

### maxSeqNumToApplyKey

```
→ InternalLedgerKey::makeMaxSeqNumToApplyKey(
    sourceAccount)
```

---

## Entry Loaders

### loadAccount

```
→ ltx.load(accountKey(accountID))
```

**Calls**: [accountKey](#accountkey)

### loadAccountWithoutRecord

```
→ ltx.loadWithoutRecord(accountKey(accountID))
```

**Calls**: [accountKey](#accountkey)

### loadData

```
→ ltx.load(dataKey(accountID, dataName))
```

**Calls**: [dataKey](#datakey)

### loadOffer

```
→ ltx.load(offerKey(sellerID, offerID))
```

**Calls**: [offerKey](#offerkey)

### loadClaimableBalance

```
→ ltx.load(claimableBalanceKey(balanceID))
```

**Calls**: [claimableBalanceKey](#claimablebalancekey)

### loadTrustLine

```
→ TrustLineWrapper(ltx, accountID, asset)
```

### loadTrustLineWithoutRecord

```
→ ConstTrustLineWrapper(ltx, accountID, asset)
```

### loadTrustLineIfNotNative

```
GUARD asset.type == NATIVE → empty wrapper
→ TrustLineWrapper(ltx, accountID, asset)
```

### loadTrustLineWithoutRecordIfNotNative

```
GUARD asset.type == NATIVE → empty wrapper
→ ConstTrustLineWrapper(ltx, accountID, asset)
```

### loadSponsorship

```
→ ltx.load(sponsorshipKey(sponsoredID))
```

**Calls**: [sponsorshipKey](#sponsorshipkey)

### loadSponsorshipCounter

```
→ ltx.load(sponsorshipCounterKey(sponsoringID))
```

**Calls**: [sponsorshipCounterKey](#sponsorshipcounterkey)

### loadMaxSeqNumToApply

```
→ ltx.load(maxSeqNumToApplyKey(sourceAccount))
```

**Calls**: [maxSeqNumToApplyKey](#maxseqnumtoapplykey)

### loadPoolShareTrustLine

```
→ ltx.load(poolShareTrustLineKey(accountID, poolID))
```

**Calls**: [poolShareTrustLineKey](#poolsharetrustlinekey)

### loadLiquidityPool

```
→ ltx.load(liquidityPoolKey(poolID))
```

**Calls**: [liquidityPoolKey](#liquiditypoolkey)

### loadContractData

```
→ ltx.loadWithoutRecord(
    contractDataKey(contract, key, type))
```

**Calls**: [contractDataKey](#contractdatakey)

### loadContractCode

```
→ ltx.loadWithoutRecord(contractCodeKey(hash))
```

**Calls**: [contractCodeKey](#contractcodekey)

---

## Authorization Checks

### checkAuthorization (static)

```
@version(<10):
  GUARD !isAuthorized(entry) → false
@version(≥10):
  GUARD !isAuthorizedToMaintainLiabilities(entry)
    → error "Invalid authorization"
→ true
```

**Calls**: [isAuthorized](#isauthorized), [isAuthorizedToMaintainLiabilities](#isauthorizedtomaintainliabilities)

### isAuthorized

```
→ (trustline.flags & AUTHORIZED_FLAG) != 0
```

### isAuthorizedToMaintainLiabilitiesUnsafe

```
→ (flags & TRUSTLINE_AUTH_FLAGS) != 0
```

### isAuthorizedToMaintainLiabilities

```
if trustline.asset.type == POOL_SHARE:
  → true
→ isAuthorizedToMaintainLiabilitiesUnsafe(
    trustline.flags)
```

**Calls**: [isAuthorizedToMaintainLiabilitiesUnsafe](#isauthorizedtomaintainliabilitiesunsafe)

### isAuthRequired

```
→ (account.flags & AUTH_REQUIRED_FLAG) != 0
```

### isImmutableAuth

```
→ (account.flags & AUTH_IMMUTABLE_FLAG) != 0
```

---

## Balance Helpers

### addBalance

```
if entry is ACCOUNT:
  GUARD delta == 0 → true
  newBalance = account.balance + delta
  GUARD overflow → false
  @version(≥10):
    minBal = getMinBalance(header, account)
    GUARD delta < 0
      AND newBalance - minBal < sellingLiabilities
      → false
    GUARD newBalance > INT64_MAX - buyingLiabilities
      → false
  MUTATE account balance = newBalance
  → true

if entry is TRUSTLINE:
  GUARD delta == 0 → true
  GUARD !checkAuthorization(header, entry)
    → false
  → addBalanceSkipAuthorization(header, entry, delta)
```

**Calls**: [getMinBalance](#getminbalance), [getSellingLiabilities](#getsellingliabilities), [getBuyingLiabilities](#getbuyingliabilities), [checkAuthorization](#checkauthorization-static), [addBalanceSkipAuthorization](#addbalanceskipauthorization)

### addBalanceSkipAuthorization

```
newBalance = trustline.balance + amount
GUARD overflow or exceeds limit → false
@version(≥10):
  GUARD newBalance < sellingLiabilities → false
  GUARD newBalance > limit - buyingLiabilities
    → false
MUTATE trustline balance = newBalance
→ true
```

**Calls**: [getSellingLiabilities](#getsellingliabilities), [getBuyingLiabilities](#getbuyingliabilities)

### getAvailableBalance

```
if entry is ACCOUNT:
  avail = account.balance - getMinBalance(header, acc)
if entry is TRUSTLINE:
  "We only want to check auth starting from V10"
  checkAuthorization(header, entry)
  avail = trustline.balance

@version(≥10):
  avail -= getSellingLiabilities(header, entry)
→ avail
```

**Calls**: [getMinBalance](#getminbalance), [checkAuthorization](#checkauthorization-static), [getSellingLiabilities](#getsellingliabilities)

### getMaxAmountReceive

```
if entry is ACCOUNT:
  maxReceive = INT64_MAX
  @version(≥10):
    maxReceive -= account.balance
      + getBuyingLiabilities(header, entry)
  → maxReceive

if entry is TRUSTLINE:
  GUARD !checkAuthorization(header, entry) → 0
  amount = trustline.limit - trustline.balance
  @version(≥10):
    amount -= getBuyingLiabilities(header, entry)
  → amount
```

**Calls**: [checkAuthorization](#checkauthorization-static), [getBuyingLiabilities](#getbuyingliabilities)

### getMinBalance

```
@version(≥14):
  if hasAccountEntryExtV2(account):
    numSponsoring = account.ext.v2.numSponsoring
    numSponsored = account.ext.v2.numSponsored

→ getMinBalance(header, numSubEntries,
    numSponsoring, numSponsored)
```

**Calls**: [hasAccountEntryExtV2](#hasaccountentryextv2), [getMinBalance (overload)](#getminbalance-overload)

### getMinBalance (overload)

```
GUARD version < 14
  AND (numSponsored != 0 OR numSponsoring != 0)
  → error "unexpected sponsorship state"

@version(<9):
  → (2 + numSubEntries) * baseReserve

@version(≥9):
  effEntries = 2 + numSubEntries
    + numSponsoring - numSponsored
  GUARD effEntries < 0
    → error "unexpected account state"
  → effEntries * baseReserve
```

### getMinimumLimit

```
minLimit = trustline.balance
@version(≥10):
  minLimit += getBuyingLiabilities(header, entry)
→ minLimit
```

**Calls**: [getBuyingLiabilities](#getbuyingliabilities)

---

## Liability Helpers

### addBuyingLiabilities

```
buyingLiab = getBuyingLiabilities(header, entry)
GUARD delta == 0 → true

if entry is ACCOUNT:
  maxLiab = INT64_MAX - account.balance
  ok = addBalance(buyingLiab, delta, maxLiab)
  if ok:
    MUTATE account ext.v1 liabilities.buying
      = buyingLiab
  → ok

if entry is TRUSTLINE:
  GUARD !checkAuthorization(header, entry) → false
  maxLiab = trustline.limit - trustline.balance
  ok = addBalance(buyingLiab, delta, maxLiab)
  if ok:
    MUTATE trustline ext.v1 liabilities.buying
      = buyingLiab
  → ok
```

**Calls**: [getBuyingLiabilities](#getbuyingliabilities), [checkAuthorization](#checkauthorization-static), [prepareAccountEntryExtensionV1](#prepareaccountentryextensionv1), [prepareTrustLineEntryExtensionV1](#preparetrustlineentryextensionv1)

### addSellingLiabilities

```
sellingLiab = getSellingLiabilities(header, entry)
GUARD delta == 0 → true

if entry is ACCOUNT:
  maxLiab = account.balance
    - getMinBalance(header, account)
  GUARD maxLiab < 0 → false
  ok = addBalance(sellingLiab, delta, maxLiab)
  if ok:
    MUTATE account ext.v1 liabilities.selling
      = sellingLiab
  → ok

if entry is TRUSTLINE:
  GUARD !checkAuthorization(header, entry) → false
  maxLiab = trustline.balance
  ok = addBalance(sellingLiab, delta, maxLiab)
  if ok:
    MUTATE trustline ext.v1 liabilities.selling
      = sellingLiab
  → ok
```

**Calls**: [getSellingLiabilities](#getsellingliabilities), [getMinBalance](#getminbalance), [checkAuthorization](#checkauthorization-static), [prepareAccountEntryExtensionV1](#prepareaccountentryextensionv1), [prepareTrustLineEntryExtensionV1](#preparetrustlineentryextensionv1)

### getBuyingLiabilities

```
GUARD version < 10
  → error "Liabilities accessed before version 10"

if entry is ACCOUNT:
  → (ext.v == 0) ? 0 : ext.v1.liabilities.buying
if entry is TRUSTLINE:
  → (ext.v == 0) ? 0 : ext.v1.liabilities.buying
```

### getSellingLiabilities

```
GUARD version < 10
  → error "Liabilities accessed before version 10"

if entry is ACCOUNT:
  → (ext.v == 0) ? 0 : ext.v1.liabilities.selling
if entry is TRUSTLINE:
  → (ext.v == 0) ? 0 : ext.v1.liabilities.selling
```

### getOfferBuyingLiabilities

```
GUARD version < 10
  → error "Offer liabilities calculated before v10"
res = exchangeV10WithoutPriceErrorThresholds(
  offer.price, offer.amount,
  INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
→ res.numSheepSend
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### getOfferSellingLiabilities

```
GUARD version < 10
  → error "Offer liabilities calculated before v10"
res = exchangeV10WithoutPriceErrorThresholds(
  offer.price, offer.amount,
  INT64_MAX, INT64_MAX, INT64_MAX, NORMAL)
→ res.numWheatReceived
```

**Calls**: [exchangeV10WithoutPriceErrorThresholds](OfferExchange.pc.md#exchangev10withoutpriceerrorthresholds)

### acquireOrReleaseLiabilities (static)

```
ASSERT: offer.buying != offer.selling

sign = isAcquire ? +1 : -1

"buying side"
buyingLiab = sign * getOfferBuyingLiabilities(
  header, offer)
if offer.buying is NATIVE:
  account = loadAccount(ltx, sellerID)
  ASSERT: addBuyingLiabilities(
    header, account, buyingLiab)
else:
  buyTrust = loadTrustLine(ltx, sellerID, buying)
  ASSERT: buyTrust.addBuyingLiabilities(
    header, buyingLiab)

"selling side"
sellingLiab = sign * getOfferSellingLiabilities(
  header, offer)
if offer.selling is NATIVE:
  account = loadAccount(ltx, sellerID)
  ASSERT: addSellingLiabilities(
    header, account, sellingLiab)
else:
  sellTrust = loadTrustLine(ltx, sellerID, selling)
  ASSERT: sellTrust.addSellingLiabilities(
    header, sellingLiab)
```

**Calls**: [getOfferBuyingLiabilities](#getofferbuyingliabilities), [getOfferSellingLiabilities](#getoffersellingliabilities), [loadAccount](#loadaccount), [loadTrustLine](#loadtrustline), [addBuyingLiabilities](#addbuyingliabilities), [addSellingLiabilities](#addsellingliabilities)

### acquireLiabilities

```
→ acquireOrReleaseLiabilities(ltx, header, offer,
    isAcquire=true)
```

**Calls**: [acquireOrReleaseLiabilities](#acquireorreleaseliabilities-static)

### releaseLiabilities

```
→ acquireOrReleaseLiabilities(ltx, header, offer,
    isAcquire=false)
```

**Calls**: [acquireOrReleaseLiabilities](#acquireorreleaseliabilities-static)

---

## Miscellaneous Helpers

### generateID

```
MUTATE header idPool += 1
→ header.idPool
```

### getStartingSequenceNumber

```
GUARD ledgerSeq > INT32_MAX
  → error "overflowed"
→ ledgerSeq << 32
```

---

## Flag Validation

### trustLineFlagIsValid

```
→ trustLineFlagMaskCheckIsValid(flag, version)
  AND (version < 13
    OR trustLineFlagAuthIsValid(flag))
```

**Calls**: [trustLineFlagMaskCheckIsValid](#trustlineflagmaskcheckisvalid), [trustLineFlagAuthIsValid](#trustlineflagauthisvalid)

### trustLineFlagAuthIsValid

```
"multiple auth flags can't be set"
GUARD (flag & TRUSTLINE_AUTH_FLAGS)
    == TRUSTLINE_AUTH_FLAGS → false
→ true
```

### trustLineFlagMaskCheckIsValid

```
@version(<13):
  → (flag & ~MASK_TRUSTLINE_FLAGS) == 0
@version(≥13, <17):
  → (flag & ~MASK_TRUSTLINE_FLAGS_V13) == 0
@version(≥17):
  → (flag & ~MASK_TRUSTLINE_FLAGS_V17) == 0
```

### accountFlagIsValid

```
→ accountFlagMaskCheckIsValid(flag, version)
  AND accountFlagClawbackIsValid(flag, version)
```

**Calls**: [accountFlagMaskCheckIsValid](#accountflagmaskcheckisvalid), [accountFlagClawbackIsValid](#accountflagclawbackisvalid)

### accountFlagClawbackIsValid

```
@version(≥17):
  GUARD (flag & AUTH_CLAWBACK_ENABLED)
    AND !(flag & AUTH_REVOCABLE) → false
→ true
```

### accountFlagMaskCheckIsValid

```
@version(<17):
  → (flag & ~MASK_ACCOUNT_FLAGS) == 0
@version(≥17):
  → (flag & ~MASK_ACCOUNT_FLAGS_V17) == 0
```

### claimableBalanceFlagIsValid

```
if cb.ext.v == 1:
  → cb.ext.v1.flags == MASK_CLAIMABLE_BALANCE_FLAGS
→ true
```

---

## Clawback Checks

### isClawbackEnabledOnTrustline

```
→ (trustline.flags
    & TRUSTLINE_CLAWBACK_ENABLED_FLAG) != 0
```

### isClawbackEnabledOnClaimableBalance

```
→ cb.ext.v == 1
  AND (cb.ext.v1.flags
    & CLAIMABLE_BALANCE_CLAWBACK_ENABLED_FLAG) != 0
```

### isClawbackEnabledOnAccount

```
→ (account.flags & AUTH_CLAWBACK_ENABLED_FLAG) != 0
```

### setClaimableBalanceClawbackEnabled

```
GUARD cb.ext.v != 0
  → error "unexpected ext version"
MUTATE cb ext version = 1
MUTATE cb ext.v1 flags =
  CLAIMABLE_BALANCE_CLAWBACK_ENABLED_FLAG
```

---

## Ledger Header Flag Checks

### isLedgerHeaderFlagSet (static)

```
→ header.ext.v == 1
  AND (header.ext.v1.flags & flag) != 0
```

### isPoolDepositDisabled

```
→ isLedgerHeaderFlagSet(header,
    DISABLE_LIQUIDITY_POOL_DEPOSIT_FLAG)
```

### isPoolWithdrawalDisabled

```
→ isLedgerHeaderFlagSet(header,
    DISABLE_LIQUIDITY_POOL_WITHDRAWAL_FLAG)
```

### isPoolTradingDisabled

```
→ isLedgerHeaderFlagSet(header,
    DISABLE_LIQUIDITY_POOL_TRADING_FLAG)
```

---

## Account ID / Muxed Account Conversion

### toAccountID

```
switch muxedAccount.type:
  KEY_TYPE_ED25519:
    ret.ed25519 = m.ed25519
  KEY_TYPE_MUXED_ED25519:
    ret.ed25519 = m.med25519.ed25519
→ ret
```

### toMuxedAccount

```
if id is present:
  ret = MuxedAccount(KEY_TYPE_MUXED_ED25519)
  ret.med25519.ed25519 = a.ed25519
  ret.med25519.id = id
else:
  ret = MuxedAccount(KEY_TYPE_ED25519)
  ret.ed25519 = a.ed25519
→ ret
```

### getUpperBoundCloseTimeOffset

```
currentTime = now()
closeTimeDrift = max(0, currentTime - lastCloseTime)
→ expectedLedgerCloseTime * EXPECTED_CLOSE_TIME_MULT
  + closeTimeDrift
```

---

## Asset Helpers

### getAsset

```
if assetCode.type == CREDIT_ALPHANUM4:
  asset.alphaNum4 = {assetCode4, issuer}
else if assetCode.type == CREDIT_ALPHANUM12:
  asset.alphaNum12 = {assetCode12, issuer}
→ asset
```

### assetConversionHelper<T>

```
switch asset.type:
  NATIVE: (no-op)
  CREDIT_ALPHANUM4:
    otherAsset.alphaNum4 = asset.alphaNum4
  CREDIT_ALPHANUM12:
    otherAsset.alphaNum12 = asset.alphaNum12
  POOL_SHARE:
    → error "can't have POOL_SHARE type"
→ otherAsset
```

### assetToTrustLineAsset

```
→ assetConversionHelper<TrustLineAsset>(asset)
```

### assetToChangeTrustAsset

```
→ assetConversionHelper<ChangeTrustAsset>(asset)
```

### changeTrustAssetToTrustLineAsset

```
switch ctAsset.type:
  NATIVE: (no-op)
  CREDIT_ALPHANUM4:
    tlAsset.alphaNum4 = ctAsset.alphaNum4
  CREDIT_ALPHANUM12:
    tlAsset.alphaNum12 = ctAsset.alphaNum12
  POOL_SHARE:
    tlAsset.liquidityPoolID = sha256(
      ctAsset.liquidityPool)
→ tlAsset
```

### getPoolWithdrawalAmount

```
GUARD amountPoolShares > totalPoolShares
  → error "Invalid amountPoolShares"
→ bigDivide(amountPoolShares, reserve,
    totalPoolShares, ROUND_DOWN)
```

---

## Pool Share Revocation

### removeOffersByAccountAndAsset (static)

```
header = loadHeader()
offers = loadOffersByAccountAndAsset(
  account, asset)
for each offer in offers:
  ASSERT: offer.sellerID == account
  ASSERT: offer.buying == asset
    OR offer.selling == asset
  releaseLiabilities(ltx, header, offer)
  trustAcc = loadAccount(ltx, account)
  removeEntryWithPossibleSponsorship(
    ltx, header, offer, trustAcc)
  erase offer
commit
```

**Calls**: [releaseLiabilities](#releaseliabilities), [loadAccount](#loadaccount), [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### tryGetEntrySponsor (static)

```
if entry.ext.v == 1 AND sponsoringID is present:
  sponsor = sponsoringID
  → true
→ false
```

### getTrustLineBacker (static)

```
if tryGetEntrySponsor(trustLine, sponsor):
  → sponsor
→ trustLine.accountID
```

**Calls**: [tryGetEntrySponsor](#trygetentrysponsor-static)

### getRevokeID (static)

```
preimage = {
  type: POOL_REVOKE_OP_ID,
  sourceAccount: txSourceID,
  seqNum: txSeqNum,
  opNum: opIndex,
  liquidityPoolID: poolID,
  asset: asset
}
balanceID.type = V0
balanceID.v0 = sha256(preimage)
→ balanceID
```

### makeUnconditionalClaimant (static)

```
claimant.destination = accountID
claimant.predicate = UNCONDITIONAL
→ claimant
```

### prefetchPoolShareTrustLinesByAccountAndGetKeys (static)

"always rolls back"

```
poolShareTrustLines =
  loadPoolShareTrustLinesByAccountAndAsset(
    accountID, asset)
GUARD empty → []

prefetchForRevokeFromPoolShareTrustLines(
  ltx, accountID, poolShareTrustLines)

→ keys of each poolShareTrustLine
```

**Calls**: [prefetchForRevokeFromPoolShareTrustLines](#prefetchforrevokefrompoolvsharetrustlines-static)

### prefetchForRevokeFromPoolShareTrustLines (static)

```
"first prefetch the liquidity pools and sponsors"
for each trustLine in poolShareTrustLines:
  keys.add(liquidityPoolKey(trustLine.poolID))
  if tryGetEntrySponsor(trustLine, sponsor):
    keys.add(accountKey(sponsor))
ltx.prefetch(keys)

"now prefetch the asset trustlines"
for each trustLine in poolShareTrustLines:
  pool = loadWithoutRecord(poolKey)
  params = pool.constantProduct.params
  if assetA is not native AND not issuer:
    keys.add(trustlineKey(accountID, assetA))
  if assetB is not native AND not issuer:
    keys.add(trustlineKey(accountID, assetB))
ltx.prefetch(keys)
```

**Calls**: [tryGetEntrySponsor](#trygetentrysponsor-static), [liquidityPoolKey](#liquiditypoolkey), [accountKey](#accountkey), [trustlineKey](#trustlinekey)

### removeOffersAndPoolShareTrustLines

```
removeOffersByAccountAndAsset(
  ltx, accountID, asset)

@version(<18):
  → SUCCESS

poolTLKeys =
  prefetchPoolShareTrustLinesByAccountAndGetKeys(
    ltx, accountID, asset)
GUARD poolTLKeys empty → SUCCESS

for each poolTLKey in poolTLKeys:
  poolShareTL = loadPoolShareTrustLine(
    ltx, accountID, poolID)
  poolID = poolTL.asset.liquidityPoolID
  balance = poolTL.balance
  cbSponsor = getTrustLineBacker(poolShareTL)

  "release reserves and delete pool share TL"
  trustAcc = loadAccount(ltx, accountID)
  removeEntryWithPossibleSponsorship(
    ltx, header, poolShareTL, trustAcc)
  erase poolShareTL

  if balance != 0:
    amountA = getPoolWithdrawalAmount(
      balance, totalPoolShares, reserveA)
    result = redeemIntoClaimableBalance(
      assetA, amountA)
    GUARD result != SUCCESS → result

    amountB = getPoolWithdrawalAmount(
      balance, totalPoolShares, reserveB)
    result = redeemIntoClaimableBalance(
      assetB, amountB)
    GUARD result != SUCCESS → result

    MUTATE pool totalPoolShares -= balance
    MUTATE pool reserveA -= amountA
    MUTATE pool reserveB -= amountB

  decrementLiquidityPoolUseCount(ltx, assetA, acct)
  decrementLiquidityPoolUseCount(ltx, assetB, acct)

  pool = loadLiquidityPool(ltx, poolID)
  decrementPoolSharesTrustLineCount(pool)

commit
→ SUCCESS
```

**Calls**: [removeOffersByAccountAndAsset](#removeoffersbyaccountandasset-static), [prefetchPoolShareTrustLinesByAccountAndGetKeys](#prefetchpoolsharetrustlinesbyaccountandgetkeys-static), [loadPoolShareTrustLine](#loadpoolsharetrustline), [getTrustLineBacker](#gettrustlinebacker-static), [loadAccount](#loadaccount), [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship), [getPoolWithdrawalAmount](#getpoolwithdrawalamount), [redeemIntoClaimableBalance](#redeemintoclaimablebalance-lambda), [decrementLiquidityPoolUseCount](#decrementliquiditypooluseccount), [decrementPoolSharesTrustLineCount](#decrementpoolsharestrustlinecount), [loadLiquidityPool](#loadliquiditypool)

### redeemIntoClaimableBalance (lambda)

"if the amount is 0 or the claimant is the issuer,
then we don't create the claimable balance"

```
GUARD amount == 0 → SUCCESS
GUARD isIssuer(accountID, asset):
  emit burn event
  → SUCCESS

cb = new ClaimableBalance {
  balanceID: getRevokeID(txSourceID, txSeqNum,
    opIndex, poolID, asset),
  amount: amount,
  asset: asset,
  claimants: [unconditional(accountID)]
}

emit transfer event (pool → claimableBalance)

if asset is not native:
  assetTL = loadTrustLine(ltx, accountID, asset)
  if assetTL.isClawbackEnabled:
    setClaimableBalanceClawbackEnabled(cb)

"The account that sponsored the deleted pool share
trustline will be used for the claimable balances"
if loadSponsorship(ltx, cbSponsorAccID):
  "in a sponsorship sandwich"
  switch createEntryWithPossibleSponsorship(
    ltx, header, cb, sponsorAcc):
    SUCCESS: ok
    LOW_RESERVE: → LOW_RESERVE
    TOO_MANY_SPONSORING: → TOO_MANY_SPONSORING
    other: → error
else:
  "not in a sponsorship sandwich"
  "we are allowing this claimable balance to take
  the reserve that the pool share trustline took"
  mult = computeMultiplier(cb)
  GUARD numSponsoring > UINT32_MAX - mult
    → error "no numSponsoring available"
  establishEntrySponsorship(cb, sponsorAcc, null)

ltx.create(cb)
→ SUCCESS
```

**Calls**: [getRevokeID](#getrevokeid-static), [makeUnconditionalClaimant](#makeunconditionalclaimant-static), [setClaimableBalanceClawbackEnabled](#setclaimablebalanceclawbackenabled), [loadSponsorship](#loadsponsorship), [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship), [establishEntrySponsorship](SponsorshipUtils.pc.md#establishentrysponsorship)

### decrementPoolSharesTrustLineCount

```
MUTATE pool poolSharesTrustLineCount -= 1
if poolSharesTrustLineCount == 0:
  erase pool
GUARD poolSharesTrustLineCount < 0
  → error "poolSharesTrustLineCount is negative"
```

### decrementLiquidityPoolUseCount

```
GUARD isIssuer(accountID, asset)
  OR asset is NATIVE → no-op

assetTL = load(trustlineKey(accountID, asset))
ASSERT: assetTL exists

MUTATE assetTL ext.v2 liquidityPoolUseCount -= 1
GUARD liquidityPoolUseCount < 0
  → error "liquidityPoolUseCount is negative"
commit
```

**Calls**: [trustlineKey](#trustlinekey), [getTrustLineEntryExtensionV2](#gettrustlineentryextensionv2)

---

## Sequence / Ledger Update Helpers

### maybeUpdateAccountOnLedgerSeqUpdate

```
@version(≥19):
  v3 = prepareAccountEntryExtensionV3(account)
  MUTATE v3 seqLedger = header.ledgerSeq
  MUTATE v3 seqTime = header.scpValue.closeTime
```

**Calls**: [prepareAccountEntryExtensionV3](#prepareaccountentryextensionv3)

### getMinInclusionFee

```
effectiveBaseFee = header.baseFee
if baseFee provided:
  effectiveBaseFee = max(effectiveBaseFee, baseFee)
→ effectiveBaseFee * max(1, tx.numOperations)
```

---

## Soroban / Contract Helpers

### validateContractLedgerEntry

```
GUARD key.type == CONTRACT_CODE
  AND maxContractSizeBytes < entrySize
  → diagnostic error, false

GUARD key.type == CONTRACT_DATA
  AND maxContractDataEntrySizeBytes < entrySize
  → diagnostic error, false

→ true
```

### getLumenContractInfo

```
native = Asset(NATIVE)
lumenContractID = getAssetContractID(
  networkID, native)
balanceSymbol = SCVal(SYMBOL, "Balance")
amountSymbol = SCVal(SYMBOL, "amount")
→ {lumenContractID, balanceSymbol, amountSymbol}
```

**Calls**: [getAssetContractID](#getassetcontractid)

### getAssetContractID

```
preimage = {
  type: CONTRACT_ID,
  networkID: networkID,
  contractIDPreimage: FROM_ASSET(asset)
}
→ sha256(preimage)
```

### createEntryRentChangeWithoutModification

```
rustChange.is_persistent = !isTemporaryEntry(entry)
rustChange.is_code_entry = isContractCodeEntry(entry)
entrySizeForRent = ledgerEntrySizeForRent(
  entry, entrySize, version, config)

if entryLiveUntilLedger is present:
  rustChange.old_size_bytes = entrySizeForRent
  rustChange.old_live_until_ledger =
    entryLiveUntilLedger
else:
  rustChange.old_size_bytes = 0
  rustChange.old_live_until_ledger = 0

rustChange.new_size_bytes = entrySizeForRent
rustChange.new_live_until_ledger =
  newLiveUntilLedger
→ rustChange
```

---

## SCVal Constructors

### makeSymbolSCVal

```
→ SCVal(SCV_SYMBOL, str)
```

### makeStringSCVal

```
→ SCVal(SCV_STRING, str)
```

### makeU32SCVal

```
→ SCVal(SCV_U32, u)
```

### makeU64SCVal

```
→ SCVal(SCV_U64, u)
```

### makeAddressSCVal

```
→ SCVal(SCV_ADDRESS, address)
```

### makeI128SCVal

```
cxx128 = i128_from_i64(v)
→ SCVal(SCV_I128, {hi: cxx128.hi, lo: cxx128.lo})
```

### makeAccountIDSCVal

```
addr = SCAddress(ACCOUNT, accountID)
→ makeAddressSCVal(addr)
```

**Calls**: [makeAddressSCVal](#makeaddressscval)

---

## SCAddress Constructors

### makeMuxedAccountAddress

```
switch account.type:
  KEY_TYPE_ED25519:
    → SCAddress(ACCOUNT, ed25519)
  KEY_TYPE_MUXED_ED25519:
    → SCAddress(MUXED_ACCOUNT, id, ed25519)
```

### makeAccountAddress

```
→ SCAddress(ACCOUNT, accountID)
```

### makeClaimableBalanceAddress

```
→ SCAddress(CLAIMABLE_BALANCE, balanceID)
```

### makeLiquidityPoolAddress

```
→ SCAddress(LIQUIDITY_POOL, poolID)
```

### getAddressWithDroppedMuxedInfo

```
if addr.type == MUXED_ACCOUNT:
  → SCAddress(ACCOUNT, muxedAccount.ed25519)
→ addr
```

### isIssuer (SCAddress overload)

```
switch addr.type:
  ACCOUNT:
    → isIssuer(addr.accountId, asset)
  MUXED_ACCOUNT:
    id = AccountID(addr.muxedAccount.ed25519)
    → isIssuer(id, asset)
  default: → false
```

### makeSep0011AssetStringSCVal

```
if asset is NATIVE:
  → makeStringSCVal("native")
→ makeStringSCVal(assetToString(asset)
  + ":" + toStrKey(getIssuer(asset)))
```

**Calls**: [makeStringSCVal](#makestringscval)

---

## Memo & Muxed Helpers

### makeClassicMemoSCVal

```
switch memo.type:
  MEMO_NONE: → error "cannot be None"
  MEMO_TEXT: → makeStringSCVal(memo.text)
  MEMO_ID:   → makeU64SCVal(memo.id)
  MEMO_HASH: → makeBytesSCVal(memo.hash)
  MEMO_RETURN: → makeBytesSCVal(memo.retHash)
```

### makeMuxIDSCVal

```
→ makeU64SCVal(acc.id)
```

### hasMuxedAccount

```
"checks if any MuxedAccount in the envelope
has type with bit 0x100 set"
→ walk envelope, return true if any muxed found
```

### makeClaimAtom

```
@version(<18):
  atom.type = CLAIM_ATOM_TYPE_V0
  atom.v0 = ClaimOfferAtomV0(
    accountID.ed25519, offerID,
    wheat, numWheatReceived,
    sheep, numSheepSend)
@version(≥18):
  atom.type = CLAIM_ATOM_TYPE_ORDER_BOOK
  atom.orderBook = ClaimOfferAtom(
    accountID, offerID,
    wheat, numWheatReceived,
    sheep, numSheepSend)
→ atom
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2100  | ~620       |
| Functions     | 89     | 89         |
