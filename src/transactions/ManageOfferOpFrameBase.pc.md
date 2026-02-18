## Pseudocode: stellar-core/src/transactions/ManageOfferOpFrameBase.cpp

Base class for ManageSellOffer, ManageBuyOffer, and CreatePassiveSellOffer.
Contains all shared offer validation, exchange, and ledger-update logic.
Subclasses override amount checks, liability calculations, and result setters.

### doCheckValid

```
"makes sure the currencies are different"
GUARD selling or buying asset invalid
                              → MALFORMED
GUARD selling == buying       → MALFORMED
GUARD amount invalid
  OR price.d ≤ 0
  OR price.n ≤ 0              → MALFORMED

if offerID == 0 AND isDeleteOffer:
  @version(≥11):
    GUARD always              → MALFORMED
  @version(≥3, <11):
    GUARD always              → NOT_FOUND
  @version(<3):
    NOTE: was not invalid before v3

@version(≥15):
  GUARD offerID < 0           → MALFORMED
```

**Calls**: [isAmountValid](#isamountvalid) | [isDeleteOffer](#isdeleteofffer)

### checkOfferValid

```
NOTE: runs in a child transaction (always rolled back)

if isDeleteOffer:
  → true (skip trustline checks)

if selling is not native:
  @version(<13):
    GUARD selling issuer not found
                              → SELL_NO_ISSUER
  sheepLine = loadTrustLine(sourceID, selling)
  GUARD sheepLine not found   → SELL_NO_TRUST
  GUARD sheepLine.balance == 0
                              → UNDERFUNDED
  GUARD sheepLine not authorized
                              → SELL_NOT_AUTHORIZED

if buying is not native:
  @version(<13):
    GUARD buying issuer not found
                              → BUY_NO_ISSUER
  wheatLine = loadTrustLine(sourceID, buying)
  GUARD wheatLine not found   → BUY_NO_TRUST
  GUARD wheatLine not authorized
                              → BUY_NOT_AUTHORIZED

→ true
```

### computeOfferExchangeParameters

```
NOTE: runs in a child transaction (always rolled back)

sourceAccount = loadSourceAccount()

@version(<14):
  if creatingNewOffer AND
     (@version(≥10) OR
      (selling is native AND @version(≥9))):
    "compute maxSheepSend based on updated reserve
     to avoid selling too many and falling below
     reserve when creating the offer later"
    le = buildOffer(amount=0, flags=0)
    switch canCreateEntryWithoutSponsorship(
      le, sourceAccount):
        SUCCESS             → continue
        LOW_RESERVE         → LOW_RESERVE
        TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
        default             → error (unexpected)
    createEntryWithoutSponsorship(le, sourceAccount)

maxWheatReceive = canBuyAtMost(sourceAccount,
  buying, wheatLine)
maxSheepSend = canSellAtMost(sourceAccount,
  selling, sheepLine)

@version(≥10):
  "availableLimit may be negative; using it
   instead of maxWheatReceive lets us return
   LINE_FULL when limit is negative"
  availableLimit =
    if buying is native:
      getMaxAmountReceive(sourceAccount)
    else:
      wheatLine.getMaxAmountReceive()
  GUARD availableLimit < getOfferBuyingLiabilities()
                              → LINE_FULL

  "negative availableBalance is possible for
   native after reserve raised"
  availableBalance =
    if selling is native:
      getAvailableBalance(sourceAccount)
    else:
      sheepLine.getAvailableBalance()
  GUARD availableBalance
    < getOfferSellingLiabilities()
                              → UNDERFUNDED

  applyOperationSpecificLimits(
    maxSheepSend, 0,
    maxWheatReceive, 0)

@version(<10):
  getExchangeParametersBeforeV10(
    maxSheepSend, maxWheatReceive)

→ true
```

**Calls**: [buildOffer](#buildoffer) | [applyOperationSpecificLimits](#applyoperationspecificlimits) | [getOfferBuyingLiabilities](#getofferbuyingliabilities) | [getOfferSellingLiabilities](#getoffersellingliabilities) | [getExchangeParametersBeforeV10](#getexchangeparametersbeforev10)

### doApply

```
GUARD checkOfferValid fails   → (propagated)

--- Phase 1: Load or prepare existing offer ---

if offerID != 0:
  "modifying an old offer"
  sellSheepOffer = loadOffer(sourceID, offerID)
  GUARD sellSheepOffer not found → NOT_FOUND

  "releasing liabilities to produce available
   balance for the offer to be executed"
  @version(≥10):
    releaseLiabilities(sellSheepOffer)

  flags = sellSheepOffer.flags
  passive = flags & PASSIVE_FLAG
  extension = sellSheepOffer.ext

  "WARNING: sellSheepOffer is deleted but
   sourceAccount is not updated to reflect
   numSubEntries change. This allows the entire
   operation to be applied after accounting for
   retaining this entry."
  erase(sellSheepOffer)

else:
  "creating a new offer"
  creatingNewOffer = true
  passive = setPassiveOnCreate
  flags = PASSIVE_FLAG if passive else 0

  @version(≥14):
    "WARNING: no offer is actually created here.
     Just establishing numSubEntries and
     sponsorship changes."
    le = buildOffer(amount=0, flags=0)
    sourceAccount = loadAccount(sourceID)
    switch createEntryWithPossibleSponsorship(
      le, sourceAccount):
        SUCCESS             → continue
        LOW_RESERVE         → LOW_RESERVE
        TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
        TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING
        TOO_MANY_SPONSORED  → error (impossible)
    extension = le.ext

set result = SUCCESS

--- Phase 2: Execute exchange (if not deleting) ---

if not isDeleteOffer:
  ok = computeOfferExchangeParameters(
    creatingNewOffer,
    maxSheepSend, maxWheatReceive)
  GUARD not ok                → (propagated)

  GUARD maxWheatReceive == 0  → LINE_FULL

  @version(≥FIRST_PROTOCOL_SUPPORTING_OPERATION_LIMITS):
    maxOffersToCross = getMaxOffersToCross()
  else:
    maxOffersToCross = INT64_MAX

  result = convertWithOffersAndPools(
    selling, maxSheepSend, sheepSent,
    buying, maxWheatReceive, wheatReceived,
    NORMAL, offerFilter, offerTrail,
    maxOffersToCross)

  NOTE: offerFilter logic:
    ASSERT: crossed offer ID ≠ our offerID
    if passive AND crossPrice ≥ maxWheatPrice:
      → StopBadPrice
    if crossPrice > maxWheatPrice:
      → StopBadPrice
    if crossSeller == sourceID:
      → StopCrossSelf
    → Keep

  ASSERT: sheepSent ≥ 0

  switch result:
    eOK           → sheepStays = false
    ePartial      → sheepStays = true
    eFilterStopBadPrice → sheepStays = true
    eFilterStopCrossSelf → CROSS_SELF
    eCrossedTooMany → opEXCEEDED_WORK_LIMIT

  record offersClaimed in result

  --- Phase 2a: Settle balances ---
  if wheatReceived > 0:
    if buying is native:
      MUTATE sourceAccount balance
        += wheatReceived
    else:
      MUTATE wheatTrustLine balance
        += wheatReceived

    if selling is native:
      MUTATE sourceAccount balance
        -= sheepSent
    else:
      MUTATE sheepTrustLine balance
        -= sheepSent

  --- Phase 2b: Compute residual amount ---
  @version(≥10):
    if sheepStays:
      sheepSendLimit = canSellAtMost(...)
      wheatReceiveLimit = canBuyAtMost(...)
      applyOperationSpecificLimits(
        sheepSendLimit, sheepSent,
        wheatReceiveLimit, wheatReceived)
      amount = adjustOffer(price,
        sheepSendLimit, wheatReceiveLimit)
    else:
      amount = 0
  @version(<10):
    amount = maxSheepSend - sheepSent

--- Phase 3: Create, update, or delete offer ---

if amount > 0:
  newOffer = buildOffer(amount, flags, extension)
  if creatingNewOffer:
    @version(<14):
      switch canCreateEntryWithoutSponsorship(
        newOffer, sourceAccount):
          SUCCESS             → continue
          LOW_RESERVE         → LOW_RESERVE
          TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
          default             → error
      createEntryWithoutSponsorship(
        newOffer, sourceAccount)
    @version(≥14):
      NOTE: numSubEntries already updated above

    newOffer.offerID = generateNewOfferID()
    effect = MANAGE_OFFER_CREATED
  else:
    effect = MANAGE_OFFER_UPDATED

  sellSheepOffer = create(newOffer)
  record offer in result

  @version(≥10):
    acquireLiabilities(sellSheepOffer)

else:
  effect = MANAGE_OFFER_DELETED
  if not creatingNewOffer OR @version(≥14):
    le = buildOffer(0, 0, extension)
    removeEntryWithPossibleSponsorship(
      le, sourceAccount)

commit()
→ true
```

**Calls**: [checkOfferValid](#checkoffervalid) | [computeOfferExchangeParameters](#computeofferexchangeparameters) | [buildOffer](#buildoffer) | [convertWithOffersAndPools](OfferExchange.pc.md#convertwithoffersandpools) | [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### buildOffer

```
offer = new OFFER
  sellerID = sourceID
  amount   = amount
  price    = mPrice
  offerID  = mOfferID
  selling  = sheep
  buying   = wheat
  flags    = flags
  ext      = extension
→ offer
```

### isDexOperation

```
→ not isDeleteOffer
```

### generateNewOfferID

```
→ generateID(header)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~500 | ~190 |
| Functions | 8 | 8 |
