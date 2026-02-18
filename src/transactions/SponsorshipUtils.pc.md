## Pseudocode: stellar-core/src/transactions/SponsorshipUtils.cpp

Manages sponsorship lifecycle for ledger entries and signers: checking feasibility, establishing, removing, and transferring sponsorships with reserve and sub-entry accounting.

### Helper: isSponsoringSubentrySumIncreaseValid

```
@version(<18):
  → true
@version(≥18):
  → (numSponsoring + numSubEntries + mult) <= UINT32_MAX
```

### Helper: tooManySponsoring

```
if numSponsoring(acc) > UINT32_MAX - mult:
  → true
→ !isSponsoringSubentrySumIncreaseValid(lh, acc, mult)
```

**Calls**: [isSponsoringSubentrySumIncreaseValid](#helper-issponsoringsubentrysumin creasevalid)

### Helper: tooManyNumSubEntries

```
@version(≥FIRST_PROTOCOL_SUPPORTING_OPERATION_LIMITS):
  if acc.numSubEntries > subEntryLimit - mult:
    → true
→ !isSponsoringSubentrySumIncreaseValid(lh, acc, mult)
```

### Helper: canEstablishSponsorshipHelper

```
reserve = mult * baseReserve
GUARD getAvailableBalance(sponsoringAcc) < reserve
                              → LOW_RESERVE
GUARD tooManySponsoring(sponsoringAcc, mult)
                              → TOO_MANY_SPONSORING
GUARD sponsoredAcc exists
  AND numSponsored > UINT32_MAX - mult
                              → TOO_MANY_SPONSORED
→ SUCCESS
```

### Helper: canRemoveSponsorshipHelper

```
ASSERT: numSponsoring(sponsoringAcc) >= mult
ASSERT: if sponsoredAcc, numSponsored >= mult

reserve = mult * baseReserve
GUARD sponsoredAcc exists
  AND getAvailableBalance(sponsoredAcc) < reserve
                              → LOW_RESERVE
→ SUCCESS
```

### Helper: canTransferSponsorshipHelper

```
removeRes = canRemoveSponsorshipHelper(
  oldSponsoringAcc, null, mult)
GUARD removeRes != SUCCESS → removeRes

→ canEstablishSponsorshipHelper(
    newSponsoringAcc, null, mult)
```

**Calls**: [canRemoveSponsorshipHelper](#helper-canremovesponsorshiphelper) | [canEstablishSponsorshipHelper](#helper-canestablishsponsorshiphelper)

### Helper: accountIsSponsor

```
ASSERT: sponsoringID is set
  AND sponsoringID == sponsoringAcc.accountID
```

### getNumSponsored

```
if account has extV2:
  → extV2.numSponsored
→ 0
```

### getNumSponsoring

```
if account has extV2:
  → extV2.numSponsoring
→ 0
```

### isSignerSponsored

```
GUARD signerIt == signers.end
                              → DOES_NOT_EXIST

if account has extV2:
  n = signerIt index
  sponsoringID = extV2.signerSponsoringIDs[n]
  if sponsoringID is set:
    accountIsSponsor(sponsoringID, sponsoringAcc)
    → SPONSORED

→ NOT_SPONSORED
```

**Calls**: [accountIsSponsor](#helper-accountissponsor)

### computeMultiplier

```
switch entry type:
  ACCOUNT           → 2
  TRUSTLINE:
    if POOL_SHARE   → 2
    else            → 1
  OFFER, DATA       → 1
  CLAIMABLE_BALANCE → claimants.size
  others            → error
```

### Helper: isSubentry

```
switch entry type:
  ACCOUNT, CLAIMABLE_BALANCE → false
  TRUSTLINE, OFFER, DATA     → true
  others                      → error
```

### canEstablishEntrySponsorship

```
ASSERT: version >= 14
ASSERT: entry is not already sponsored

mult = computeMultiplier(entry)
→ canEstablishSponsorshipHelper(
    sponsoringAcc, sponsoredAcc, mult)
```

**Calls**: [computeMultiplier](#computemultiplier) | [canEstablishSponsorshipHelper](#helper-canestablishsponsorshiphelper)

### canRemoveEntrySponsorship

```
ASSERT: version >= 14
ASSERT: entry is currently sponsored
accountIsSponsor(entry.sponsoringID, sponsoringAcc)

mult = computeMultiplier(entry)
→ canRemoveSponsorshipHelper(
    sponsoringAcc, sponsoredAcc, mult)
```

**Calls**: [computeMultiplier](#computemultiplier) | [canRemoveSponsorshipHelper](#helper-canremovesponsorshiphelper)

### canTransferEntrySponsorship

```
ASSERT: version >= 14
ASSERT: entry is currently sponsored
accountIsSponsor(entry.sponsoringID, oldSponsoringAcc)

mult = computeMultiplier(entry)
→ canTransferSponsorshipHelper(
    oldSponsoringAcc, newSponsoringAcc, mult)
```

**Calls**: [computeMultiplier](#computemultiplier) | [canTransferSponsorshipHelper](#helper-cantransfersponsorshiphelper)

### canEstablishSignerSponsorship

```
ASSERT: version >= 14
ASSERT: signer is NOT_SPONSORED

→ canEstablishSponsorshipHelper(
    sponsoringAcc, sponsoredAcc, 1)
```

**Calls**: [isSignerSponsored](#issignersponsored) | [canEstablishSponsorshipHelper](#helper-canestablishsponsorshiphelper)

### canRemoveSignerSponsorship

```
ASSERT: version >= 14
ASSERT: signer is SPONSORED

→ canRemoveSponsorshipHelper(
    sponsoringAcc, sponsoredAcc, 1)
```

**Calls**: [isSignerSponsored](#issignersponsored) | [canRemoveSponsorshipHelper](#helper-canremovesponsorshiphelper)

### canTransferSignerSponsorship

```
ASSERT: version >= 14
ASSERT: signer is SPONSORED (by oldSponsoringAcc)

→ canTransferSponsorshipHelper(
    oldSponsoringAcc, newSponsoringAcc, 1)
```

**Calls**: [isSignerSponsored](#issignersponsored) | [canTransferSponsorshipHelper](#helper-cantransfersponsorshiphelper)

### establishEntrySponsorship

```
mult = computeMultiplier(entry)
MUTATE entry sponsoringID = sponsoringAcc.accountID
MUTATE sponsoringAcc numSponsoring += mult
if sponsoredAcc exists:
  MUTATE sponsoredAcc numSponsored += mult
```

**Calls**: [computeMultiplier](#computemultiplier)

### removeEntrySponsorship

```
accountIsSponsor(entry.sponsoringID, sponsoringAcc)
MUTATE entry sponsoringID = null

mult = computeMultiplier(entry)
MUTATE sponsoringAcc numSponsoring -= mult
if sponsoredAcc exists:
  MUTATE sponsoredAcc numSponsored -= mult
```

**Calls**: [accountIsSponsor](#helper-accountissponsor) | [computeMultiplier](#computemultiplier)

### transferEntrySponsorship

```
accountIsSponsor(entry.sponsoringID, oldSponsoringAcc)

mult = computeMultiplier(entry)
MUTATE entry sponsoringID = newSponsoringAcc.accountID

"This could be the first interaction with
 sponsorships for newSponsoringAcc,
 so prepare the extension"
MUTATE newSponsoringAcc numSponsoring += mult
MUTATE oldSponsoringAcc numSponsoring -= mult
```

**Calls**: [accountIsSponsor](#helper-accountissponsor) | [computeMultiplier](#computemultiplier)

### establishSignerSponsorship

```
n = signerIt index in sponsored account
MUTATE sponsoredAcc signerSponsoringIDs[n]
  = sponsoringAcc.accountID
MUTATE sponsoredAcc numSponsored += 1
MUTATE sponsoringAcc numSponsoring += 1
```

### removeSignerSponsorship

```
n = signerIt index in sponsored account
accountIsSponsor(signerSponsoringIDs[n],
  sponsoringAcc)

MUTATE sponsoredAcc signerSponsoringIDs[n] = null
MUTATE sponsoredAcc numSponsored -= 1
MUTATE sponsoringAcc numSponsoring -= 1
```

**Calls**: [accountIsSponsor](#helper-accountissponsor)

### transferSignerSponsorship

```
n = signerIt index in sponsored account
accountIsSponsor(signerSponsoringIDs[n],
  oldSponsoringAcc)

MUTATE signerSponsoringIDs[n]
  = newSponsoringAcc.accountID
"This could be the first interaction with
 sponsorships for newSponsoringAcc"
MUTATE newSponsoringAcc numSponsoring += 1
MUTATE oldSponsoringAcc numSponsoring -= 1
```

**Calls**: [accountIsSponsor](#helper-accountissponsor)

### canCreateEntryWithoutSponsorship

```
if entry type != ACCOUNT:
  mult = computeMultiplier(entry)
  GUARD tooManyNumSubEntries(acc, mult)
                              → TOO_MANY_SUBENTRIES

  @version(<9):
    "needed to handle overflow in getMinBalance
     corrected in protocol version 9"
    accCopy = copy of acc
    accCopy.numSubEntries += mult
    GUARD getAvailableBalance(accCopy) < 0
                              → LOW_RESERVE
  @version(≥9):
    reserve = mult * baseReserve
    GUARD getAvailableBalance(acc) < reserve
                              → LOW_RESERVE
else:
  GUARD entry.balance < getMinBalance(acc)
                              → LOW_RESERVE

→ SUCCESS
```

**Calls**: [computeMultiplier](#computemultiplier)

### canCreateEntryWithSponsorship

```
ASSERT: version >= 14

if sponsoredAcc exists AND entry is subentry:
  mult = computeMultiplier(entry)
  GUARD tooManyNumSubEntries(sponsoredAcc, mult)
                              → TOO_MANY_SUBENTRIES

→ canEstablishEntrySponsorship(
    entry, sponsoringAcc, sponsoredAcc)
```

**Calls**: [computeMultiplier](#computemultiplier) | [canEstablishEntrySponsorship](#canestablishentrysponsorship)

### canRemoveEntryWithoutSponsorship

```
if entry type != ACCOUNT:
  mult = computeMultiplier(entry)
  ASSERT: acc.numSubEntries >= mult
```

### canRemoveEntryWithSponsorship

```
ASSERT: version >= 14
mult = computeMultiplier(entry)
ASSERT: numSponsoring(sponsoringAcc) >= mult
ASSERT: if ACCOUNT, sponsoredAcc matches entry
ASSERT: if sponsoredAcc, valid sub-entry
  and sponsored counts
```

### canCreateSignerWithoutSponsorship

```
GUARD tooManyNumSubEntries(acc, 1)
                              → TOO_MANY_SUBENTRIES
GUARD getAvailableBalance(acc) < baseReserve
                              → LOW_RESERVE
→ SUCCESS
```

### canCreateSignerWithSponsorship

```
ASSERT: version >= 14

GUARD tooManyNumSubEntries(sponsoredAcc, 1)
                              → TOO_MANY_SUBENTRIES

→ canEstablishSignerSponsorship(
    signerIt, sponsoringAcc, sponsoredAcc)
```

**Calls**: [canEstablishSignerSponsorship](#canestablishsignersponsorship)

### canRemoveSignerWithoutSponsorship

```
ASSERT: acc.numSubEntries >= 1
```

### canRemoveSignerWithSponsorship

```
ASSERT: version >= 14
ASSERT: numSponsoring(sponsoringAcc) >= 1
ASSERT: sponsoredAcc.numSubEntries >= 1
ASSERT: numSponsored(sponsoredAcc) >= 1
```

### createEntryWithoutSponsorship

```
if entry is subentry:
  MUTATE acc numSubEntries += computeMultiplier(entry)
```

### createEntryWithSponsorship

```
if sponsoredAcc exists:
  createEntryWithoutSponsorship(entry, sponsoredAcc)
establishEntrySponsorship(entry, sponsoringAcc,
  sponsoredAcc)
```

**Calls**: [createEntryWithoutSponsorship](#createentrywithoutsponsorship) | [establishEntrySponsorship](#establishentrysponsorship)

### removeEntryWithoutSponsorship

```
if entry type != ACCOUNT:
  MUTATE acc numSubEntries -= computeMultiplier(entry)
```

### removeEntryWithSponsorship

```
if sponsoredAcc exists:
  removeEntryWithoutSponsorship(entry, sponsoredAcc)
removeEntrySponsorship(entry, sponsoringAcc,
  sponsoredAcc)
```

**Calls**: [removeEntryWithoutSponsorship](#removeentrywithoutsponsorship) | [removeEntrySponsorship](#removeentrysponsorship)

### createSignerWithoutSponsorship

```
MUTATE acc numSubEntries += 1
```

### createSignerWithSponsorship

```
createSignerWithoutSponsorship(sponsoredAcc)
establishSignerSponsorship(signerIt,
  sponsoringAcc, sponsoredAcc)
```

**Calls**: [createSignerWithoutSponsorship](#createsignerwithoutsponsorship) | [establishSignerSponsorship](#establishsignersponsorship)

### removeSignerWithoutSponsorship

```
MUTATE acc numSubEntries -= 1
if account has extV2:
  n = signerIt index
  erase signerSponsoringIDs[n]
erase signers[signerIt]
```

### removeSignerWithSponsorship

```
removeSignerSponsorship(signerIt,
  sponsoringAcc, sponsoredAcc)
removeSignerWithoutSponsorship(signerIt,
  sponsoredAcc)
```

**Calls**: [removeSignerSponsorship](#removesignersponsorship) | [removeSignerWithoutSponsorship](#removesignerwithoutsponsorship)

### createEntryWithPossibleSponsorship

```
sponsoredAcc = entry (if ACCOUNT) or acc

sponsorship = loadSponsorship(acc.accountID)

"claimable balances are not subentries, so the
 source account isn't sponsored"
if entry type == CLAIMABLE_BALANCE:
  sponsoredAcc = null

if sponsorship exists:
  sponsoringAcc = loadAccount(sponsorship.sponsoringID)
  res = canCreateEntryWithSponsorship(
    entry, sponsoringAcc, sponsoredAcc)
  if res == SUCCESS:
    createEntryWithSponsorship(
      entry, sponsoringAcc, sponsoredAcc)

else if sponsoredAcc is null:
  NOTE: Unsponsored claimable balance — source
    account pays as sponsor
  res = canCreateEntryWithSponsorship(
    entry, acc, null)
  if res == SUCCESS:
    createEntryWithSponsorship(entry, acc, null)

else:
  res = canCreateEntryWithoutSponsorship(
    entry, sponsoredAcc)
  if res == SUCCESS:
    createEntryWithoutSponsorship(entry, sponsoredAcc)

→ res
```

**Calls**: [canCreateEntryWithSponsorship](#canCreateentrywithsponsorship) | [createEntryWithSponsorship](#createentrywithsponsorship) | [canCreateEntryWithoutSponsorship](#canCreateentrywithoutsponsorship) | [createEntryWithoutSponsorship](#createentrywithoutsponsorship)

### removeEntryWithPossibleSponsorship

```
if entry is sponsored:
  sponsoredAccount = null if CLAIMABLE_BALANCE
    else acc

  if acc.accountID == entry.sponsoringID:
    ASSERT: entry type == CLAIMABLE_BALANCE
    canRemoveEntryWithSponsorship(
      entry, acc, sponsoredAccount)
    removeEntryWithSponsorship(
      entry, acc, sponsoredAccount)
  else:
    sponsoringAcc = loadAccount(sponsoringID)
    canRemoveEntryWithSponsorship(
      entry, sponsoringAcc, sponsoredAccount)
    removeEntryWithSponsorship(
      entry, sponsoringAcc, sponsoredAccount)
else:
  canRemoveEntryWithoutSponsorship(entry, acc)
  removeEntryWithoutSponsorship(entry, acc)
```

**Calls**: [canRemoveEntryWithSponsorship](#canremoveentrywithsponsorship) | [removeEntryWithSponsorship](#removeentrywithsponsorship) | [canRemoveEntryWithoutSponsorship](#canremoveentrywithoutsponsorship) | [removeEntryWithoutSponsorship](#removeentrywithoutsponsorship)

### createSignerWithPossibleSponsorship

```
sponsorship = loadSponsorship(acc.accountID)

if sponsorship exists:
  sponsoringAcc = loadAccount(sponsorship.sponsoringID)
  res = canCreateSignerWithSponsorship(
    signerIt, sponsoringAcc, acc)
  if res == SUCCESS:
    createSignerWithSponsorship(
      signerIt, sponsoringAcc, acc)
else:
  res = canCreateSignerWithoutSponsorship(acc)
  if res == SUCCESS:
    createSignerWithoutSponsorship(acc)

→ res
```

**Calls**: [canCreateSignerWithSponsorship](#cancreatesignerwithsponsorship) | [createSignerWithSponsorship](#createsignerwithsponsorship) | [canCreateSignerWithoutSponsorship](#cancreatesignerwithoutsponsorship) | [createSignerWithoutSponsorship](#createsignerwithoutsponsorship)

### removeSignerWithPossibleSponsorship

```
sponsoringID = null
if account has extV2:
  n = signerIt index
  sponsoringID = signerSponsoringIDs[n]

if sponsoringID is set:
  sponsoringAcc = loadAccount(sponsoringID)
  canRemoveSignerWithSponsorship(
    sponsoringAcc, acc)
  removeSignerWithSponsorship(
    signerIt, sponsoringAcc, acc)
else:
  canRemoveSignerWithoutSponsorship(acc)
  removeSignerWithoutSponsorship(signerIt, acc)
```

**Calls**: [canRemoveSignerWithSponsorship](#canremovesignerwithsponsorship) | [removeSignerWithSponsorship](#removesignerwithsponsorship) | [canRemoveSignerWithoutSponsorship](#canremovesignerwithoutsponsorship) | [removeSignerWithoutSponsorship](#removesignerwithoutsponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~650 | ~310 |
| Functions | 34 | 34 |
