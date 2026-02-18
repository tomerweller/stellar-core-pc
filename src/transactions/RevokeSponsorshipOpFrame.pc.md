## Pseudocode: stellar-core/src/transactions/RevokeSponsorshipOpFrame.cpp

Implements the RevokeSponsorship operation, which can transfer, establish, or remove sponsorship of ledger entries and signers. The source account must be the current sponsor (or owner if unsponsored), and a `SponsoringFutureReserves` relationship determines the new sponsor.

### isOpSupported

```
→ version ≥ 14
```

### doCheckValid

```
if op.type == REVOKE_SPONSORSHIP_LEDGER_ENTRY:
  lk = op.ledgerKey()
  switch lk.type:
    case ACCOUNT:
      pass
    case TRUSTLINE:
      GUARD !isAssetValid(tl.asset, ver)
        OR asset.type == NATIVE
        OR isIssuer(tl.accountID, tl.asset)
                                   → MALFORMED
    case OFFER:
      GUARD offerID <= 0           → MALFORMED
    case DATA:
      GUARD name.size < 1
        OR !isStringValid(name)    → MALFORMED
    case CLAIMABLE_BALANCE:
      pass
    case LIQUIDITY_POOL,
         CONTRACT_DATA, CONTRACT_CODE,
         CONFIG_SETTING, TTL:
                                   → MALFORMED

→ true
```

### doApply

```
switch op.type:
  REVOKE_SPONSORSHIP_LEDGER_ENTRY:
    → updateLedgerEntrySponsorship(ltx, res)
  REVOKE_SPONSORSHIP_SIGNER:
    → updateSignerSponsorship(ltx, res)
```

**Calls**: [updateLedgerEntrySponsorship](#updateledgerentrysponsorship), [updateSignerSponsorship](#updatesignersponsorship)

### Helper: getAccountID

```
getAccountID(le):
  switch le.type:
    ACCOUNT           → le.account.accountID
    TRUSTLINE         → le.trustLine.accountID
    OFFER             → le.offer.sellerID
    DATA              → le.data.accountID
    CLAIMABLE_BALANCE → le.ext.v1.sponsoringID
    default           → abort
```

### processSponsorshipResult

```
processSponsorshipResult(sr):
  switch sr:
    SUCCESS            → true
    LOW_RESERVE        → REVOKE_SPONSORSHIP_LOW_RESERVE
    TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING
    TOO_MANY_SPONSORED → abort
      "impossible due to sub entry limit"
```

### updateLedgerEntrySponsorship

```
le = load(op.ledgerKey)
GUARD !le                → DOES_NOT_EXIST

"Determine if entry is currently sponsored"
wasEntrySponsored = false
if le.ext.v == 1:
  if le.ext.v1.sponsoringID exists:
    GUARD sponsoringID != sourceID
                         → NOT_SPONSOR
    wasEntrySponsored = true
  else:
    GUARD getAccountID(le) != sourceID
                         → NOT_SPONSOR
else:
  GUARD getAccountID(le) != sourceID
                         → NOT_SPONSOR

"Determine new sponsor"
"getSourceID() = A, getAccountID(le) = B"
"SponsoringFutureReserves(A) = <null> -> Sponsor = B"
"SponsoringFutureReserves(A) = B      -> Sponsor = B"
"SponsoringFutureReserves(A) = C != B -> Sponsor = C"
willEntryBeSponsored = false
sponsorship = loadSponsorship(ltx, sourceID)
if sponsorship exists:
  if sponsorship.sponsoringID != getAccountID(le):
    willEntryBeSponsored = true

GUARD !willEntryBeSponsored
  AND le.type == CLAIMABLE_BALANCE
                         → ONLY_TRANSFERABLE

if wasSponsored AND willBeSponsored:
  "Transfer sponsorship"
  oldSponsor = load(le.ext.v1.sponsoringID)
  newSponsor = load(sponsorship.sponsoringID)
  sr = canTransferEntrySponsorship(...)
  GUARD !processSponsorshipResult(sr) → error
  transferEntrySponsorship(le, oldSponsor, newSponsor)

else if wasSponsored AND !willBeSponsored:
  "Remove sponsorship"
  oldSponsor = load(le.ext.v1.sponsoringID)
  if le.type == ACCOUNT:
    tryRemoveEntrySponsorship(le, oldSponsor, le)
  else:
    sponsoredAcc = load(getAccountID(le))
    tryRemoveEntrySponsorship(le, oldSponsor,
      sponsoredAcc)

else if !wasSponsored AND willBeSponsored:
  "Establish sponsorship"
  sponsoringAcc = load(sponsorship.sponsoringID)
  if le.type == ACCOUNT:
    tryEstablishEntrySponsorship(le, sponsoringAcc, le)
  else:
    sponsoredAcc = load(getAccountID(le))
    tryEstablishEntrySponsorship(le, sponsoringAcc,
      sponsoredAcc)

else:
  "No-op"

→ REVOKE_SPONSORSHIP_SUCCESS
```

**Calls**: [getAccountID](#helper-getaccountid), [processSponsorshipResult](#processsponsorshipresult), [tryRemoveEntrySponsorship](#tryremoveentrysponsorship), [tryEstablishEntrySponsorship](#tryestablishentrysponsorship)

### tryRemoveEntrySponsorship

```
sr = canRemoveEntrySponsorship(header, le,
  sponsoringAcc, sponsoredAcc)
GUARD !processSponsorshipResult(sr) → error
removeEntrySponsorship(le, sponsoringAcc, sponsoredAcc)
→ true
```

**Calls**: [processSponsorshipResult](#processsponsorshipresult)

### tryEstablishEntrySponsorship

```
sr = canEstablishEntrySponsorship(header, le,
  sponsoringAcc, sponsoredAcc)
GUARD !processSponsorshipResult(sr) → error
establishEntrySponsorship(le, sponsoringAcc,
  sponsoredAcc)
→ true
```

**Calls**: [processSponsorshipResult](#processsponsorshipresult)

### updateSignerSponsorship

```
accountID = op.signer.accountID
sponsoredAcc = loadAccount(accountID)
GUARD !sponsoredAcc          → DOES_NOT_EXIST

signers = sponsoredAcc.account.signers
findRes = findSignerByKey(signers, op.signer.signerKey)
GUARD !findRes.found         → DOES_NOT_EXIST
index = findRes.position

"Determine if signer is currently sponsored"
wasSignerSponsored = false
if hasAccountEntryExtV2(account):
  extV2 = account.ext.v1.ext.v2
  ASSERT: index < extV2.signerSponsoringIDs.size
    (else abort "bad signer sponsorships")
  sid = extV2.signerSponsoringIDs[index]
  if sid exists:
    GUARD sid != sourceID    → NOT_SPONSOR
    wasSignerSponsored = true
  else:
    GUARD accountID != sourceID → NOT_SPONSOR
else:
  GUARD accountID != sourceID   → NOT_SPONSOR

"Determine new sponsor"
"SponsoringFutureReserves(A) = <null> -> Sponsor = B"
"SponsoringFutureReserves(A) = B      -> Sponsor = B"
"SponsoringFutureResreves(A) = C != B -> Sponsor = C"
willSignerBeSponsored = false
sponsorship = loadSponsorship(ltx, sourceID)
if sponsorship exists:
  if sponsorship.sponsoringID != accountID:
    willSignerBeSponsored = true

if wasSponsored AND willBeSponsored:
  "Transfer sponsorship"
  oldSponsor = load(ssIDs[index])
  newSponsor = load(sponsorship.sponsoringID)
  sr = canTransferSignerSponsorship(...)
  GUARD !processSponsorshipResult(sr) → error
  transferSignerSponsorship(it, oldSponsor,
    newSponsor, sponsoredAcc)

else if wasSponsored AND !willBeSponsored:
  "Remove sponsorship"
  oldSponsor = load(ssIDs[index])
  sr = canRemoveSignerSponsorship(...)
  GUARD !processSponsorshipResult(sr) → error
  removeSignerSponsorship(it, oldSponsor, sponsoredAcc)

else if !wasSponsored AND willBeSponsored:
  "Establish sponsorship"
  sponsoringAcc = load(sponsorship.sponsoringID)
  sr = canEstablishSignerSponsorship(...)
  GUARD !processSponsorshipResult(sr) → error
  establishSignerSponsorship(it, sponsoringAcc,
    sponsoredAcc)

else:
  "No-op"

→ REVOKE_SPONSORSHIP_SUCCESS
```

**Calls**: [processSponsorshipResult](#processsponsorshipresult)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~350 | ~160 |
| Functions | 8 | 8 |
