## Pseudocode: stellar-core/src/transactions/ClawbackClaimableBalanceOpFrame.cpp

### isOpSupported

```
→ version ≥ 17
```

### doCheckValid

```
→ true (no validation)
```

### doApply

```
cb = loadClaimableBalance(balanceID)
GUARD !cb                     → DOES_NOT_EXIST

asset = cb.asset
GUARD asset.type == NATIVE    → NOT_ISSUER
GUARD sourceID != getIssuer(asset)
                              → NOT_ISSUER
GUARD !isClawbackEnabledOnClaimableBalance(cb)
                              → NOT_CLAWBACK_ENABLED

sourceAccount = loadSourceAccount()
removeEntryWithPossibleSponsorship(cb,
  sourceAccount)
erase cb

→ SUCCESS
```

**Calls**: [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~55 | ~20 |
| Functions | 3 | 3 |
