## Pseudocode: stellar-core/src/transactions/CreateClaimableBalanceOpFrame.cpp

### isOpSupported

```
→ version ≥ 14
```

### doCheckValid

```
GUARD !isAssetValid(asset, ver)
  OR amount <= 0
  OR claimants.empty           → MALFORMED

"check for duplicates"
dests = empty set
for each claimant in claimants:
  GUARD !dests.insert(claimant.destination)
                               → MALFORMED

for each claimant in claimants:
  GUARD !validatePredicate(claimant.predicate, 1)
                               → MALFORMED
```

**Calls**: [validatePredicate](#helper-validatepredicate)

### doApply

```
sourceAccount = loadSourceAccount()
asset = op.asset
amount = op.amount

if asset.type == NATIVE:
  GUARD getAvailableBalance(sourceAccount) < amount
                               → UNDERFUNDED
  ok = addBalance(sourceAccount, -amount)
  ASSERT: ok
else:
  trustline = loadTrustLine(sourceID, asset)
  GUARD !trustline             → NO_TRUST
  GUARD !trustline.isAuthorized()
                               → NOT_AUTHORIZED
  GUARD !trustline.addBalance(-amount)
                               → UNDERFUNDED

  @version(≥17):
    if sourceID == getIssuer(asset):
      enableClawback =
        isClawbackEnabledOnAccount(sourceAccount)
    else:
      enableClawback = trustline.isClawbackEnabled()

    if enableClawback:
      setClaimableBalanceClawbackEnabled(cbEntry)

cbEntry.amount = amount
cbEntry.asset = asset
cbEntry.balanceID = getBalanceID()
cbEntry.claimants = claimants

"convert all relative predicates to absolute"
for each claimant in cbEntry.claimants:
  updatePredicatesForApply(claimant.predicate,
    header.closeTime)

switch createEntryWithPossibleSponsorship(cbEntry,
  sourceAccount):
    SUCCESS     → continue
    LOW_RESERVE → LOW_RESERVE
    TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING

create(cbEntry)
→ SUCCESS (with balanceID)
```

**Calls**: [updatePredicatesForApply](#helper-updatepredicatesforapply) | [getBalanceID](#helper-getbalanceid) | [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship)

### Helper: validatePredicate

```
GUARD depth > 4               → false

switch pred.type:
  UNCONDITIONAL:   → true
  AND:
    GUARD andPredicates.size != 2  → false
    → validatePredicate(pred[0], depth+1)
      AND validatePredicate(pred[1], depth+1)
  OR:
    GUARD orPredicates.size != 2   → false
    → validatePredicate(pred[0], depth+1)
      OR validatePredicate(pred[1], depth+1)
  NOT:
    GUARD !pred.notPredicate        → false
    → validatePredicate(*notPredicate, depth+1)
  BEFORE_ABSOLUTE_TIME:
    → pred.absBefore >= 0
  BEFORE_RELATIVE_TIME:
    → pred.relBefore >= 0
```

### Helper: updatePredicatesForApply

"convert all relative predicates to absolute predicates"

```
switch pred.type:
  AND:
    updatePredicatesForApply(pred[0], closeTime)
    updatePredicatesForApply(pred[1], closeTime)
  OR:
    updatePredicatesForApply(pred[0], closeTime)
    updatePredicatesForApply(pred[1], closeTime)
  NOT:
    updatePredicatesForApply(*notPredicate,
      closeTime)
  BEFORE_RELATIVE_TIME:
    relBefore = pred.relBefore
    MUTATE pred.type = BEFORE_ABSOLUTE_TIME
    MUTATE pred.absBefore =
      relativeToAbsolute(closeTime, relBefore)
  BEFORE_ABSOLUTE_TIME:
  UNCONDITIONAL:
    (no-op)
```

### Helper: relativeToAbsolute

```
if closeTime > INT64_MAX - relative:
  → INT64_MAX
else:
  → closeTime + relative
```

### Helper: getBalanceID

```
preimage = ENVELOPE_TYPE_OP_ID
preimage.sourceAccount = parentTx.sourceID
preimage.seqNum = parentTx.seqNum
preimage.opNum = opIndex
→ sha256(preimage)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~200 | ~90 |
| Functions | 6 | 7 |
