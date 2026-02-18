## Pseudocode: stellar-core/src/transactions/ClaimClaimableBalanceOpFrame.cpp

### isOpSupported

```
→ version ≥ 14
```

### getThresholdLevel

```
→ LOW
```

### doCheckValid

```
→ true (no validation)
```

### doApply

```
cb = loadClaimableBalance(balanceID)
GUARD !cb                     → DOES_NOT_EXIST

claimant = find claimants where
  destination == sourceID
GUARD claimant not found
  OR !validatePredicate(claimant.predicate,
       header.closeTime)      → CANNOT_CLAIM

asset = cb.asset
amount = cb.amount

if asset.type == NATIVE:
  sourceAccount = loadSourceAccount()
  GUARD !addBalance(sourceAccount, amount)
                              → LINE_FULL
else:
  trustline = loadTrustLine(sourceID, asset)
  GUARD !trustline            → NO_TRUST
  GUARD !trustline.isAuthorized()
                              → NOT_AUTHORIZED
  GUARD !trustline.addBalance(amount)
                              → LINE_FULL

sourceAccount = loadSourceAccount()
removeEntryWithPossibleSponsorship(cb,
  sourceAccount)
erase cb

→ SUCCESS
```

**Calls**: [validatePredicate](#helper-validatepredicate) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### Helper: validatePredicate

```
switch pred.type:
  UNCONDITIONAL:
    → true
  AND:
    → validatePredicate(pred[0], closeTime)
      AND validatePredicate(pred[1], closeTime)
  OR:
    → validatePredicate(pred[0], closeTime)
      OR validatePredicate(pred[1], closeTime)
  NOT:
    → !validatePredicate(pred.not, closeTime)
  BEFORE_ABSOLUTE_TIME:
    → pred.absBefore > closeTime
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~45 |
| Functions | 5 | 5 |
