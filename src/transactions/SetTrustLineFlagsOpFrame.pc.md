## Pseudocode: stellar-core/src/transactions/SetTrustLineFlagsOpFrame.cpp

Inherits from [TrustFlagsOpFrameBase](TrustFlagsOpFrameBase.pc.md). Implements SetTrustLineFlags, which allows an issuer to set or clear authorization and clawback flags on a trustline.

### isOpSupported

```
→ version ≥ 17
```

### doCheckValid

```
GUARD asset.type == NATIVE          → MALFORMED
GUARD !isAssetValid(asset, ver)     → MALFORMED
GUARD sourceID != getIssuer(asset)  → MALFORMED
GUARD trustor == sourceID           → MALFORMED
GUARD (setFlags & clearFlags) != 0  → MALFORMED

"setFlags has the same restrictions as trustline flags"
GUARD !trustLineFlagIsValid(setFlags, ver)
  OR (setFlags & CLAWBACK_ENABLED_FLAG) != 0
                                    → MALFORMED

GUARD !trustLineFlagMaskCheckIsValid(clearFlags, ver)
                                    → MALFORMED
```

### calcExpectedFlagValue

```
expectedVal = trust.flags
expectedVal &= ~clearFlags
expectedVal |= setFlags

GUARD !trustLineFlagAuthIsValid(expectedVal)
                                    → INVALID_STATE
→ true
```

### setFlagValue

```
trust = load(key)
MUTATE trust flags = flagVal
```

### isAuthRevocationValid

```
sourceAccount = loadSourceAccount()

if sourceAccount.flags & AUTH_REVOCABLE_FLAG:
  → true

"AUTH_REVOCABLE_FLAG is not set on the account"
"Three transitions not allowed:"
"1. AUTHORIZED -> AUTHORIZED_TO_MAINTAIN_LIABILITIES"
"2. AUTHORIZED -> 0"
"3. AUTHORIZED_TO_MAINTAIN_LIABILITIES -> 0"

clearingAnyAuth =
  (clearFlags & TRUSTLINE_AUTH_FLAGS) != 0
settingAuthorized =
  (setFlags & AUTHORIZED_FLAG) != 0

isValid = !clearingAnyAuth OR settingAuthorized

GUARD !isValid            → CANT_REVOKE
→ true
```

### isRevocationToMaintainLiabilitiesValid

```
"Already checked in isAuthRevocationValid"
→ true
```

### insertLedgerKeysToPrefetch

```
keys += trustlineKey(trustor, asset)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~140 | ~50 |
| Functions | 8 | 7 |
