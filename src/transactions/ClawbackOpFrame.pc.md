## Pseudocode: stellar-core/src/transactions/ClawbackOpFrame.cpp

### isOpSupported

```
→ version ≥ 17
```

### doCheckValid

```
GUARD from == sourceID           → MALFORMED
GUARD amount < 1                 → MALFORMED
GUARD asset.type == NATIVE       → MALFORMED
GUARD !isAssetValid(asset, ver)  → MALFORMED
GUARD sourceID != getIssuer(asset)
                                 → MALFORMED
```

### doApply

```
trust = load trustlineKey(from, asset)
GUARD !trust                     → NO_TRUST
GUARD !isClawbackEnabledOnTrustline(trust)
                                 → NOT_CLAWBACK_ENABLED
GUARD !addBalanceSkipAuthorization(trust, -amount)
                                 → UNDERFUNDED

→ SUCCESS
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~65 | ~18 |
| Functions | 3 | 3 |
