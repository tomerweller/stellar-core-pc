## Pseudocode: stellar-core/src/invariant/AccountSubEntriesCountIsValid.cpp

Validates that changes to `numSubEntries` on accounts match the actual
count of sub-entries (trustlines, offers, data entries, signers) created
or removed. Also checks that deleted accounts have no remaining
non-signer sub-entries.

### Helper: isPoolShareTrustline

```
isPoolShareTrustline(entry):
  → entry.type == TRUSTLINE
    AND entry.asset.type == POOL_SHARE
```

### Helper: calculateDelta

```
calculateDelta(current, previous):
  delta = 0
  if current exists:
    if isPoolShareTrustline(current):
      delta += 2
    else:
      delta += 1
  if previous exists:
    if isPoolShareTrustline(previous):
      delta -= 2
    else:
      delta -= 1
  → delta
```

**Calls**: [isPoolShareTrustline](#helper-ispoolsharetrustline)

### Helper: updateChangedSubEntriesCount

```
updateChangedSubEntriesCount(subEntriesChange,
                             current, previous):
  valid = current ?? previous
  ASSERT: valid exists

  switch valid.type:
    case ACCOUNT:
      id = valid.account.accountID
      change = subEntriesChange[id]
      change.numSubEntries =
        (current ? current.account.numSubEntries : 0)
        - (previous ? previous.account.numSubEntries : 0)
      change.signers =
        (current ? current.account.signers.size : 0)
        - (previous ? previous.account.signers.size : 0)
      change.calculatedSubEntries += change.signers

    case TRUSTLINE:
      id = valid.trustLine.accountID
      subEntriesChange[id].calculatedSubEntries
        += calculateDelta(current, previous)

    case OFFER:
      id = valid.offer.sellerID
      subEntriesChange[id].calculatedSubEntries
        += calculateDelta(current, previous)

    case DATA:
      id = valid.data.accountID
      subEntriesChange[id].calculatedSubEntries
        += calculateDelta(current, previous)

    case CLAIMABLE_BALANCE,
         LIQUIDITY_POOL,
         CONTRACT_DATA,
         CONTRACT_CODE,
         CONFIG_SETTING,
         TTL:
      "not subentries" — skip

    default:
      abort
```

**Calls**: [calculateDelta](#helper-calculatedelta)

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  subEntriesChange = {}

  "Phase 1: accumulate sub-entry deltas"
  for each entryDelta in ltxDelta.entry:
    updateChangedSubEntriesCount(
      subEntriesChange,
      entryDelta.current, entryDelta.previous)

  "Phase 2: verify numSubEntries matches calculated"
  for each (accountID, change) in subEntriesChange:
    GUARD change.numSubEntries
          != change.calculatedSubEntries
      → error "numSubEntries mismatch"

  "Phase 3: verify deleted accounts have no"
  "non-signer sub-entries"
  for each entryDelta in ltxDelta.entry:
    if entryDelta.current exists:
      continue
    ASSERT: entryDelta.previous exists

    if previous.type != LEDGER_ENTRY:
      continue
    if previous.data.type != ACCOUNT:
      continue

    account = previous.data.account
    change = subEntriesChange[account.accountID]
    numSigners = account.numSubEntries
      + change.numSubEntries - change.signers
    GUARD numSigners
          != account.signers.size
      → error "deleted account has non-signer
               sub-entries"

  → success (empty string)
```

**Calls**: [updateChangedSubEntriesCount](#helper-updatechangedsubentriescount)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~130   | ~80        |
| Functions     | 5      | 4          |
