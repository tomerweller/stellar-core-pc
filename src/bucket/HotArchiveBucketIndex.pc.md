## Pseudocode: stellar-core/src/bucket/HotArchiveBucketIndex.cpp

Index for HotArchiveBucket entries. Always uses a DiskIndex (no
in-memory index variant). Default page size is 16 KB.

### HotArchiveBucketIndex (constructor, from file)

```
HotArchiveBucketIndex(bm, filename, hash,
    ctx, hasher):
  ASSERT: filename is not empty
  pageSize = getPageSize(bm.config, 0)
  mDiskIndex = DiskIndex(bm, filename,
    pageSize, hash, ctx, hasher)
```

### getPageSize

```
getPageSize(cfg, bucketSize):
  ret = getPageSizeFromConfig(cfg)
  if ret == 0:
    "HotArchive doesn't support individual
     indexes, use default 16 KB"
    → 16384
  → ret
```

**Calls**: [getPageSizeFromConfig](BucketIndexUtils.pc.md#getpagesizefromconfig)

### HotArchiveBucketIndex (constructor, from archive)

```
HotArchiveBucketIndex(bm, archive, pageSize):
  "HotArchive only supports disk indexes"
  ASSERT: pageSize != 0
  mDiskIndex = DiskIndex(archive, bm, pageSize)
```

### scan

```
scan(start, key):
  → mDiskIndex.scan(start, key)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~45    | ~25        |
| Functions     | 4      | 4          |
