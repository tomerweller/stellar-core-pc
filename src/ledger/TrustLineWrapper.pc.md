## Pseudocode: stellar-core/src/ledger/TrustLineWrapper.cpp

Strategy-pattern wrappers for trust line access. Two strategies:
NonIssuerImpl (backed by a real ledger entry) and IssuerImpl
(virtual — issuers have infinite balance/capacity). Both mutable
(TrustLineWrapper) and read-only (ConstTrustLineWrapper) variants.

### TrustLineWrapper (constructor from ltx)

```
TrustLineWrapper(ltx, accountID, asset):
  GUARD asset is NATIVE → error

  if accountID is NOT issuer of asset:
    key = trustlineKey(accountID, asset)
    entry = ltx.load(key)
    if entry exists:
      mImpl = NonIssuerImpl(entry)
  else:
    mImpl = IssuerImpl(accountID, asset)
```

### NonIssuerImpl — delegates to ledger entry

```
getBalance():
  → entry.trustLine.balance

addBalance(header, delta):
  → stellar::addBalance(header, entry, delta)

getBuyingLiabilities(header):
  → stellar::getBuyingLiabilities(header, entry)

getSellingLiabilities(header):
  → stellar::getSellingLiabilities(header, entry)

addBuyingLiabilities(header, delta):
  → stellar::addBuyingLiabilities(header, entry, delta)

addSellingLiabilities(header, delta):
  → stellar::addSellingLiabilities(header, entry, delta)

isAuthorized():
  → stellar::isAuthorized(entry)

isAuthorizedToMaintainLiabilities():
  → stellar::isAuthorizedToMaintainLiabilities(entry)

isClawbackEnabled():
  → stellar::isClawbackEnabledOnTrustline(entry)

getAvailableBalance(header):
  → stellar::getAvailableBalance(header, entry)

getMaxAmountReceive(header):
  → stellar::getMaxAmountReceive(header, entry)
```

**Calls**: [TransactionUtils::addBalance](../../transactions/TransactionUtils.pc.md#addBalance), [TransactionUtils::getBuyingLiabilities](../../transactions/TransactionUtils.pc.md#getBuyingLiabilities), [TransactionUtils::getSellingLiabilities](../../transactions/TransactionUtils.pc.md#getSellingLiabilities), [TransactionUtils::isAuthorized](../../transactions/TransactionUtils.pc.md#isAuthorized)

### IssuerImpl — virtual unlimited trust line

```
operator bool():    → true
getBalance():       → INT64_MAX
addBalance(_, _):   → true   (no-op)
getBuyingLiabilities(_):   → 0
getSellingLiabilities(_):  → 0
addBuyingLiabilities(_, _):  → true (no-op)
addSellingLiabilities(_, _): → true (no-op)
isAuthorized():     → true
isAuthorizedToMaintainLiabilities(): → true
isClawbackEnabled():
  error "issuer cannot clawback from itself"
getAvailableBalance(_):  → INT64_MAX
getMaxAmountReceive(_):  → INT64_MAX
```

---

### ConstTrustLineWrapper (constructor from ltx)

```
ConstTrustLineWrapper(ltx, accountID, asset):
  if accountID is NOT issuer of asset:
    key = trustlineKey(accountID, asset)
    entry = ltx.loadWithoutRecord(key)
    if entry exists:
      mImpl = NonIssuerImpl(entry)
  else:
    mImpl = IssuerImpl()
```

### Const NonIssuerImpl — read-only delegates

```
getBalance():
  → entry.trustLine.balance

isAuthorized():
  → stellar::isAuthorized(entry)

isAuthorizedToMaintainLiabilities():
  → stellar::isAuthorizedToMaintainLiabilities(entry)

getAvailableBalance(header):
  → stellar::getAvailableBalance(header, entry)

getMaxAmountReceive(header):
  → stellar::getMaxAmountReceive(header, entry)
```

### Const IssuerImpl — virtual unlimited

```
operator bool():    → true
getBalance():       → INT64_MAX
isAuthorized():     → true
isAuthorizedToMaintainLiabilities(): → true
getAvailableBalance(_):  → INT64_MAX
getMaxAmountReceive(_):  → INT64_MAX
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 450    | 68         |
| Functions     | 36     | 28         |
