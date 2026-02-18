## Pseudocode: stellar-core/src/ledger/LedgerTxnHeader.cpp

RAII handle to the active ledger header within a LedgerTxn.
Uses weak-pointer semantics so the handle auto-deactivates
when the transaction is destroyed.

### LedgerTxnHeader (constructor)

```
LedgerTxnHeader(impl):
  mImpl = weak_ref(impl)
```

### ~LedgerTxnHeader (destructor)

```
~LedgerTxnHeader():
  if mImpl is still alive:
    impl.deactivate()
```

### current

```
current():
  → getImpl().mCurrent
```

### deactivate

```
deactivate():
  getImpl().deactivate()
```

### Impl::deactivate

```
Impl::deactivate():
  mLedgerTxn.deactivateHeader()
```

**Calls**: [AbstractLedgerTxn::deactivateHeader](LedgerTxn.pc.md#deactivateHeader)

### getImpl

```
getImpl():
  impl = mImpl.lock()
  GUARD impl is null → error "not active"
  → impl
```

### operator bool

```
operator bool():
  → mImpl is not expired
```

### operator= (move)

"Copy-and-swap implementation ensures that *this is
properly destructed (and deactivated)"

```
operator=(other):
  if this != other:
    otherCopy = LedgerTxnHeader(other.mImpl)
    swap(this, otherCopy)
    other.mImpl.reset()
  → this
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 100    | 28         |
| Functions     | 9      | 8          |
