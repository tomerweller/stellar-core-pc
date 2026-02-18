## Pseudocode: stellar-core/src/transactions/TrustFlagsOpFrameBase.cpp

Base class for trust flag operations ([AllowTrustOpFrame](AllowTrustOpFrame.pc.md), [SetTrustLineFlagsOpFrame](SetTrustLineFlagsOpFrame.pc.md)). Contains the shared `doApply` logic that validates authorization, calculates the new flag value, optionally removes offers, and writes the flag.

### getThresholdLevel

```
→ LOW
```

### doApply

```
ledgerVersion = loadHeader().ledgerVersion

@version(≥3):
  "Only relevant for AllowTrust; since version 3
   it is not allowed to use AllowTrust on self."
  "In SetTrustLineFlags, trust-to-self is
   explicitly disallowed in doCheckValid."
  GUARD trustor == sourceID → SELF_NOT_ALLOWED

authRevocable = true
GUARD !isAuthRevocationValid(ltx, authRevocable, res)
  → error (set by subclass)

if trustor == sourceID:
  "Only relevant for AllowTrust, possible for
   version <= 2. In SetTrustLineFlags trust-to-self
   is explicitly disallowed in doCheckValid."
  → SUCCESS

key = trustlineKey(trustor, asset)
expectedFlagValue = 0

trust = load(key)
GUARD !trust              → NO_TRUST_LINE

"Calc expected flag value of this trustline"
GUARD !calcExpectedFlagValue(trust, expectedFlagValue)
  → error (set by subclass)

"Check auth revoc valid for 2nd time, only
 needed for AllowTrust"
GUARD !isRevocationToMaintainLiabilitiesValid(
    authRevocable, trust, expectedFlagValue)
  → error (set by subclass)

shouldRemoveOffers =
  isAuthorizedToMaintainLiabilities(trust)
  AND !isAuthorizedToMaintainLiabilitiesUnsafe(
        expectedFlagValue)

"Remove offers"
@version(≥10):
  if shouldRemoveOffers:
    GUARD !removeOffers(ltx, res, opEventManager)
      → error

authorize = (expectedFlagValue & AUTHORIZED_FLAG) != 0
emit setAuthorizedEvent(asset, trustor, authorize)

"Set value"
setFlagValue(ltx, key, expectedFlagValue)
→ SUCCESS
```

**Calls**: [removeOffers](#removeoffers), subclass methods: `isAuthRevocationValid`, `calcExpectedFlagValue`, `isRevocationToMaintainLiabilitiesValid`, `setFlagValue`, `setResultSelfNotAllowed`, `setResultNoTrustLine`, `setResultSuccess`

### removeOffers

```
"Delete all offers owned by the trustor that are
 either buying or selling the asset which had
 authorization revoked. Also redeem pool share
 trustlines owned by the trustor that use this asset"
removeResult = removeOffersAndPoolShareTrustLines(
  ltx, trustor, asset, parentTx.sourceID,
  parentTx.seqNum, opIndex, opEventManager)

switch removeResult:
  SUCCESS              → true
  LOW_RESERVE          → LOW_RESERVE (subclass sets)
  TOO_MANY_SPONSORING  → opTOO_MANY_SPONSORING
  default              → abort
```

**Calls**: [removeOffersAndPoolShareTrustLines](TransactionUtils.pc.md#removeoffersandpoolsharetrustlines)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~60 |
| Functions | 3 | 3 |
