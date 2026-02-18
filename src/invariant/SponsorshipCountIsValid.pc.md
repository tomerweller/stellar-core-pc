## Pseudocode: stellar-core/src/invariant/SponsorshipCountIsValid.cpp

Validates that changes to `numSponsoring` and `numSponsored` on
account entries correctly reflect the actual sponsorship relationships
(via `sponsoringID` extensions) across all modified entries.

### Helper: getMult

```
getMult(le):
  switch le.data.type:
    case ACCOUNT:       → 2
    case TRUSTLINE:
      if asset.type == POOL_SHARE: → 2
      else: → 1
    case OFFER:         → 1
    case DATA:          → 1
    case CLAIMABLE_BALANCE:
      → le.claimableBalance.claimants.size
    case CONTRACT_DATA, CONTRACT_CODE,
         CONFIG_SETTING, TTL, LIQUIDITY_POOL:
      → throw "invalid type"
    default: abort
```

### Helper: getAccountID

```
getAccountID(le):
  switch le.data.type:
    case ACCOUNT:   → le.account.accountID
    case TRUSTLINE: → le.trustLine.accountID
    case OFFER:     → le.offer.sellerID
    case DATA:      → le.data.accountID
    case CLAIMABLE_BALANCE, LIQUIDITY_POOL,
         CONTRACT_DATA, CONTRACT_CODE,
         CONFIG_SETTING, TTL:
      → throw "invalid type"
    default: abort
```

### Helper: updateCounters

```
updateCounters(le, numSponsoring, numSponsored,
    claimableBalanceReserve, sign):
  if le.ext.v == 1 AND le.ext.v1.sponsoringID:
    mult = sign * getMult(le)
    numSponsoring[sponsoringID] += mult
    if le.data.type != CLAIMABLE_BALANCE:
      numSponsored[getAccountID(le)] += mult
    else:
      claimableBalanceReserve += mult

  if le.data.type == ACCOUNT:
    ae = le.data.account
    if hasAccountEntryExtV2(ae):
      extV2 = ae.ext.v1.ext.v2
      for each s in extV2.signerSponsoringIDs:
        if s exists:
          numSponsoring[s] += sign
          numSponsored[ae.accountID] += sign
```

**Calls**: [getMult](#helper-getmult), [getAccountID](#helper-getaccountid)

### Helper: updateChangedSponsorshipCounts

```
updateChangedSponsorshipCounts(current, previous,
    numSponsoring, numSponsored,
    claimableBalanceReserve):
  if current AND current.type == LEDGER_ENTRY:
    updateCounters(current.ledgerEntry,
      numSponsoring, numSponsored,
      claimableBalanceReserve, +1)
  if previous AND previous.type == LEDGER_ENTRY:
    updateCounters(previous.ledgerEntry,
      numSponsoring, numSponsored,
      claimableBalanceReserve, -1)
```

**Calls**: [updateCounters](#helper-updatecounters)

### Helper: getDeltaSponsoringAndSponsored

```
getDeltaSponsoringAndSponsored(le,
    numSponsoring, numSponsored, sign):
  if le exists:
    ASSERT: le.type == LEDGER_ENTRY
            AND le.data.type == ACCOUNT
    ae = le.data.account
    if hasAccountEntryExtV2(ae):
      extV2 = ae.ext.v1.ext.v2
      numSponsoring += sign * extV2.numSponsoring
      numSponsored += sign * extV2.numSponsored
```

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  ledgerVersion = ltxDelta.header.current
    .ledgerVersion

  "No sponsorships prior to protocol 14"
  @version(<14):
    → success

  "Phase 1: get changes in numSponsoring and"
  "numSponsored based on extensions"
  numSponsoring = {}
  numSponsored = {}
  claimableBalanceReserve = 0
  for each (key, delta) in ltxDelta.entry:
    updateChangedSponsorshipCounts(
      delta.current, delta.previous,
      numSponsoring, numSponsored,
      claimableBalanceReserve)

  "Phase 2: check that changes match per account"
  for each (key, delta) in ltxDelta.entry:
    if key.type != LEDGER_ENTRY
       OR key.ledgerKey.type != ACCOUNT:
      continue

    deltaNumSponsoring = 0
    deltaNumSponsored = 0
    getDeltaSponsoringAndSponsored(
      delta.current,
      deltaNumSponsoring, deltaNumSponsored, +1)
    getDeltaSponsoringAndSponsored(
      delta.previous,
      deltaNumSponsoring, deltaNumSponsored, -1)

    accountID = key.ledgerKey.account.accountID
    GUARD numSponsoring[accountID]
          != deltaNumSponsoring
      → error "numSponsoring mismatch"
    GUARD numSponsored[accountID]
          != deltaNumSponsored
      → error "numSponsored mismatch"

    erase accountID from numSponsoring
    erase accountID from numSponsored

  "Phase 3: make sure we didn't miss any changes"
  for each (accountID, val) in numSponsoring:
    GUARD val != 0
      → error "numSponsoring mismatch (0 vs val)"
  for each (accountID, val) in numSponsored:
    GUARD val != 0
      → error "numSponsored mismatch (0 vs val)"

  → success
```

**Calls**: [updateChangedSponsorshipCounts](#helper-updatechangedsponsorshipcounts), [getDeltaSponsoringAndSponsored](#helper-getdeltasponsoringandsponsored)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~190   | ~100       |
| Functions     | 6      | 6          |
