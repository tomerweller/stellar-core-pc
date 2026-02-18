## Pseudocode: stellar-core/src/bucket/BucketIndexUtils.cpp

Utility functions for creating and loading bucket indexes. Handles
page size configuration and deserialization with version validation.

### getPageSizeFromConfig

```
getPageSizeFromConfig(cfg):
  if cfg.BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT == 0:
    → 0
  → 1 << cfg.BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT
```

### createIndex

```
createIndex<BucketT>(bm, filename, hash,
                     ctx, hasher):
  ASSERT: filename is not empty

  try:
    → new BucketT::IndexT(bm, filename,
                           hash, ctx, hasher)
  catch runtime_error:
    "BucketIndex throws if BucketManager shuts
     down before index finishes, so return empty
     index instead of partial index"
    → null
```

### loadIndex

```
loadIndex<BucketT>(bm, filename, fileSize):
  in = open(filename, binary)
  GUARD not in → error "Error opening file"

  ar = BinaryInputArchive(in)
  DiskIndex::preLoad(ar, out version, out pageSize)

  "Page size based on current settings. These may
   have changed since the on-disk index was
   serialized."
  expectedPageSize = BucketT::IndexT::getPageSize(
    bm.config, fileSize)

  "Make sure on-disk index was built with correct
   version and config parameters before
   deserializing whole file"
  if version != BucketT::IndexT::BUCKET_INDEX_VERSION
     or pageSize != expectedPageSize:
    → null

  → new BucketT::IndexT(bm, ar, pageSize)
```

**Calls**: [DiskIndex::preLoad](DiskIndex.cpp.pc.md#preLoad)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~70    | ~35        |
| Functions     | 3      | 3          |
