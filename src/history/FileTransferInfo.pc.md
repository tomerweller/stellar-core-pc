## Pseudocode: stellar-core/src/history/FileTransferInfo.cpp

Utilities for history file paths, type strings, and directory creation.

### createPath

```
fn createPath(path):
  GUARD fs::exists(path) → return

  retries = 5
  "Similarly to TmpDir, retry in case there were
   OS-related errors (e.g. out of memory)
   or race conditions"
  while !fs::mkpath(path):
    retries -= 1
    if retries == 0:
      → error "Unable to make a path " + path
    sleep(100ms)
```

### getLocalDir

```
fn getLocalDir(localRoot):
  localDir = localRoot.getName()
  localDir += "/" + fs::remoteDir(
    typeString(mType), mHexDigits)
  createPath(localDir)
  → localDir
```

### typeString

```
fn typeString(type):
  switch type:
    HISTORY_FILE_TYPE_BUCKET       → "bucket"
    HISTORY_FILE_TYPE_LEDGER       → "ledger"
    HISTORY_FILE_TYPE_TRANSACTIONS → "transactions"
    HISTORY_FILE_TYPE_RESULTS      → "results"
    HISTORY_FILE_TYPE_SCP          → "scp"
```

### createPublishDir

```
fn createPublishDir(type, cfg):
  path = getPublishHistoryDir(type, cfg)
  createPath(path)
  → path
```

### getPublishHistoryDir

```
fn getPublishHistoryDir(type, cfg):
  root = cfg.BUCKET_DIR_PATH
  → root / HISTORY_LOCAL_DIR_NAME / typeString(type)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 50     | 30         |
| Functions     | 5      | 5          |
