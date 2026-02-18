## Pseudocode: stellar-core/src/transactions/AllowTrustOpFrame.cpp

Inherits from [TrustFlagsOpFrameBase](TrustFlagsOpFrameBase.pc.md).

### doCheckValid

```
GUARD asset.type == NATIVE              → MALFORMED
GUARD authorize > AUTHORIZED_TO_MAINTAIN_LIABILITIES
                                        → MALFORMED
GUARD !trustLineFlagIsValid(authorize,
         ledgerVersion)                 → MALFORMED
GUARD !isAssetValid(asset, ledgerVersion)
                                        → MALFORMED
@version(≥16):
  GUARD trustor == sourceID             → MALFORMED
```

### calcExpectedFlagValue

```
expectedVal = trust.flags
expectedVal &= ~TRUSTLINE_AUTH_FLAGS
expectedVal |= authorize
→ true
```

### setFlagValue

```
ASSERT: trustLineFlagIsValid(authorize, header)
ASSERT: (authorize & ~TRUSTLINE_AUTH_FLAGS) == 0

trust = load(key)
MUTATE trust flags = flagVal
```

### isAuthRevocationValid

```
sourceAccount = loadSourceAccount()

"Check if source account doesn't require authorization"
"Only valid for earlier versions."
@version(<16):
  GUARD !(sourceAccount.flags & AUTH_REQUIRED_FLAG)
                                        → TRUST_NOT_REQUIRED

authRevocable = sourceAccount.flags & AUTH_REVOCABLE_FLAG
GUARD !authRevocable AND authorize == 0
                                        → CANT_REVOKE
→ true
```

### isRevocationToMaintainLiabilitiesValid

"There are two cases where we set ALLOW_TRUST_CANT_REVOKE:
1. Revoke authorization when AUTH_REVOCABLE_FLAG not set
   (handled in isAuthRevocationValid)
2. Go from AUTHORIZED to AUTHORIZED_TO_MAINTAIN_LIABILITIES
   when AUTH_REVOCABLE_FLAG not set (handled here)."

```
GUARD !authRevocable
  AND isAuthorized(trust)
  AND (flags & AUTHORIZED_TO_MAINTAIN_LIABILITIES)
                                        → CANT_REVOKE
→ true
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~40 |
| Functions | 8 | 5 |
