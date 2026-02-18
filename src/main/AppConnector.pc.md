## Pseudocode: stellar-core/src/main/AppConnector.cpp

Thin facade that delegates Application subsystem access
to overlay and other threads. Most accessors assert
main-thread affinity before forwarding.

### Constructor

```
function AppConnector(app):
  mApp = app
  mConfig = app.config
```

### Main-thread-only accessors

```
function getHerder():
  ASSERT: threadIsMain()
  → app.getHerder()

function getLedgerManager():
  ASSERT: threadIsMain()
  → app.getLedgerManager()

function getOverlayManager():
  ASSERT: threadIsMain()
  → app.getOverlayManager()

function getBanManager():
  ASSERT: threadIsMain()
  → app.getBanManager()

function getLastClosedSorobanNetworkConfig():
  ASSERT: threadIsMain()
  → app.ledgerManager
       .lastClosedSorobanNetworkConfig

function shouldYield():
  ASSERT: threadIsMain()
  → app.clock.shouldYield()
```

### Thread-safe accessors

```
function getMetrics():
  → app.getMetrics()

function getSorobanMetrics():
  → app.ledgerManager.sorobanMetrics

function getNetworkID():
  "NetworkID is a const"
  → app.networkID

function getConfig():
  → mConfig

function overlayShuttingDown():
  → app.overlayManager.isShuttingDown()

function now():
  → app.clock.now()

function getOverlayMetrics():
  "OverlayMetrics class is thread-safe"
  → app.overlayManager.overlayMetrics

function threadIsType(type):
  → app.threadIsType(type)
```

### Cross-thread dispatch

```
function postOnMainThread(f, message, type):
  → delegate app.postOnMainThread(f, message, type)

function postOnOverlayThread(f, message):
  → delegate app.postOnOverlayThread(f, message)

function postOnBackgroundThread(f, jobName):
  → delegate app.postOnBackgroundThread(f, jobName)

function postOnEvictionBackgroundThread(f, jobName):
  → delegate app.postOnEvictionBackgroundThread(
      f, jobName)
```

### Invariant checking

```
function checkOnOperationApply(operation,
    opres, ltxDelta, events):
  app.invariantManager.checkOnOperationApply(
    operation, opres, ltxDelta, events, self)
    REF: InvariantManager::checkOnOperationApply
```

### Bucket list snapshot accessors

```
function copySearchableHotArchiveBucketListSnapshot():
  → app.bucketManager.bucketSnapshotManager
       .copySearchableHotArchiveBucketListSnapshot()

function copySearchableLiveBucketListSnapshot():
  → app.bucketManager.bucketSnapshotManager
       .copySearchableLiveBucketListSnapshot()

function maybeCopySearchableBucketListSnapshot(
    snapshot):
  app.bucketManager.bucketSnapshotManager
    .maybeCopySearchableBucketListSnapshot(snapshot)

function getOverlayThreadSnapshot():
  → app.overlayManager.overlayThreadSnapshot
```

### Module cache

```
function getModuleCache():
  → app.ledgerManager.getModuleCache()

function checkScheduledAndCache(msgTracker):
  → app.overlayManager
       .checkScheduledAndCache(msgTracker)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 195    | 82         |
| Functions     | 23     | 23         |
