## Pseudocode: stellar-core/src/ledger/LedgerStateSnapshot.cpp

Abstraction layer providing read-only access to ledger state.
Supports two backends: LedgerTxn-based (SQL) and BucketSnapshot-
based (in-memory bucket list). Wrappers provide uniform access
to ledger entries and headers regardless of backend.

### LedgerEntryWrapper::current

```
current():
  switch variant index:
    case ConstLedgerTxnEntry:
      → entry.current()
    case LedgerTxnEntry:
      → entry.current()
    case shared LedgerEntry:
      ASSERT: pointer is not null
      → *pointer
    default: error "invalid index"
```

### LedgerEntryWrapper::operator bool

```
operator bool():
  switch variant index:
    case ConstLedgerTxnEntry → bool(entry)
    case LedgerTxnEntry     → bool(entry)
    case shared LedgerEntry  → bool(pointer)
    default: error "invalid index"
```

### LedgerHeaderWrapper::currentToModify

```
currentToModify():
  switch variant index:
    case LedgerTxnHeader  → header.current()
    case shared ptr       → *header
    default: error "invalid index"
```

### LedgerHeaderWrapper::current

```
current():
  switch variant index:
    case LedgerTxnHeader  → header.current()
    case shared ptr       → *header
    default: error "invalid index"
```

### LedgerTxnReadOnly::getLedgerHeader

```
getLedgerHeader():
  → LedgerHeaderWrapper(mLedgerTxn.loadHeader())
```

### LedgerTxnReadOnly::getAccount

```
getAccount(accountId):
  → loadAccountWithoutRecord(mLedgerTxn, accountId)
```

**Calls**: [loadAccountWithoutRecord](../../transactions/TransactionUtils.pc.md#loadAccountWithoutRecord)

### LedgerTxnReadOnly::getAccount (with header, tx)

```
getAccount(header, tx):
  @version(<8):
    → tx.loadSourceAccount(mLedgerTxn, header)
  @version(≥8):
    → getAccount(tx.sourceID)
```

### LedgerTxnReadOnly::getAccount (with header, tx, account)

```
getAccount(header, tx, account):
  @version(<8):
    → tx.loadAccount(mLedgerTxn, header, account)
  @version(≥8):
    → getAccount(account)
```

### LedgerTxnReadOnly::load

```
load(key):
  → mLedgerTxn.loadWithoutRecord(key)
```

### LedgerTxnReadOnly::executeWithMaybeInnerSnapshot

```
executeWithMaybeInnerSnapshot(f):
  inner = new LedgerTxn(mLedgerTxn)
  snapshot = LedgerSnapshot(inner)
  f(snapshot)
```

### BucketSnapshotState (constructor)

```
BucketSnapshotState(snapshot):
  mSnapshot = snapshot
  mLedgerHeader = LedgerHeaderWrapper(
    copy of snapshot.getLedgerHeader())
```

### BucketSnapshotState::getAccount

```
getAccount(accountId):
  → mSnapshot.load(accountKey(accountId))
```

### BucketSnapshotState::load

```
load(key):
  → mSnapshot.load(key)
```

### BucketSnapshotState::executeWithMaybeInnerSnapshot

```
executeWithMaybeInnerSnapshot(f):
  error "illegal: BucketSnapshotState has
    no nested snapshots"
```

### LedgerSnapshot (from Application)

```
LedgerSnapshot(app):
  ASSERT: threadIsMain()
  NOTE: in test mode with in-memory ledger, uses
    LedgerTxn with READ_ONLY_WITHOUT_SQL_TXN
  mGetter = BucketSnapshotState(
    app.ledgerManager.getLastClosedSnapshot())
```

### CompleteConstLedgerState::checkInvariant

```
checkInvariant():
  ASSERT: historyArchiveState.currentLedger
    == lastClosedHeader.ledgerSeq
  if lastClosedHeader.ledgerSeq > 0:
    ASSERT: bucketSnapshot.ledgerHeader
      == lastClosedHeader
```

### CompleteConstLedgerState (constructor)

```
CompleteConstLedgerState(searchableSnapshot,
    hotArchiveSnapshot, lastClosedHeader,
    historyArchiveState):
  mBucketSnapshot = searchableSnapshot
  mHotArchiveSnapshot = hotArchiveSnapshot
  if lastClosedHeader.version >= SOROBAN_PROTOCOL:
    mSorobanConfig =
      SorobanNetworkConfig.loadFromLedger(
        searchableSnapshot)
  mLastClosedLedgerHeader = lastClosedHeader
  mLastClosedHistoryArchiveState = historyArchiveState
  checkInvariant()
```

**Calls**: [SorobanNetworkConfig::loadFromLedger](NetworkConfig.pc.md#loadFromLedger)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 280    | 88         |
| Functions     | 22     | 17         |
