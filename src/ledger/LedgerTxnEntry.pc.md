## Pseudocode: stellar-core/src/ledger/LedgerTxnEntry.cpp

RAII handles for mutable (LedgerTxnEntry) and read-only
(ConstLedgerTxnEntry) ledger entries within a LedgerTxn.
Uses weak-pointer semantics to auto-deactivate when the
owning transaction is destroyed.

### LedgerTxnEntry::operator bool

"If we get here, we know we had an initialized entry,
but the entry was either deleted or deactivated."

```
operator bool():
  if mImpl is alive → true
  if NOT mIsInitialized → false
  error "Accessed deactivated entry"
```

### LedgerTxnEntry::current

```
current():
  → getImpl().mCurrent.ledgerEntry()
```

### LedgerTxnEntry::currentGeneralized

```
currentGeneralized():
  → getImpl().mCurrent
```

### LedgerTxnEntry::deactivate

```
deactivate():
  key = mCurrent.toKey()
  mLedgerTxn.deactivate(key)
```

**Calls**: [AbstractLedgerTxn::deactivate](LedgerTxn.pc.md#deactivate)

### LedgerTxnEntry::erase

```
erase():
  key = mCurrent.toKey()
  mLedgerTxn.erase(key)
```

**Calls**: [AbstractLedgerTxn::erase](LedgerTxn.pc.md#erase)

### LedgerTxnEntry::getImpl

```
getImpl():
  impl = mImpl.lock()
  GUARD impl is null → error "not active"
  → impl
```

### LedgerTxnEntry destructor

```
~LedgerTxnEntry():
  if mImpl is still alive:
    impl.deactivate()
```

### LedgerTxnEntry::operator= (move)

"Copy-and-swap implementation ensures that *this is
properly destructed (and deactivated)"

```
operator=(other):
  if this != other:
    otherCopy = LedgerTxnEntry(other.mImpl)
    swap(this, otherCopy)
    other.mImpl.reset()
    mIsInitialized = other.mIsInitialized
  → this
```

---

### ConstLedgerTxnEntry::operator bool

```
operator bool():
  if mImpl is alive → true
  if NOT mIsInitialized → false
  error "Accessed deactivated entry"
```

### ConstLedgerTxnEntry::current

```
current():
  → getImpl().mCurrent.ledgerEntry()
```

### ConstLedgerTxnEntry::currentGeneralized

```
currentGeneralized():
  → getImpl().mCurrent
```

### ConstLedgerTxnEntry::deactivate

```
deactivate():
  key = mCurrent.toKey()
  mLedgerTxn.deactivate(key)
```

**Calls**: [AbstractLedgerTxn::deactivate](LedgerTxn.pc.md#deactivate)

### ConstLedgerTxnEntry::getImpl

```
getImpl():
  impl = mImpl.lock()
  GUARD impl is null → error "not active"
  → impl
```

### ConstLedgerTxnEntry destructor

```
~ConstLedgerTxnEntry():
  if mImpl is still alive:
    impl.deactivate()
```

### ConstLedgerTxnEntry::operator= (move)

```
operator=(other):
  if this != other:
    otherCopy = ConstLedgerTxnEntry(other.mImpl)
    swap(this, otherCopy)
    other.mImpl.reset()
    mIsInitialized = other.mIsInitialized
  → this
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 320    | 72         |
| Functions     | 24     | 14         |
