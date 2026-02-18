# Pseudocode: stellar-core/src/util/DebugMetaUtils.cpp

## Module: Debug meta file path helpers and rotation logic

---

### getMetaDebugDirPath

```
→ bucketDir / META_DEBUG_DIRNAME
```

### getMetaDebugFilePath

```
file = format(META_DEBUG_FILE_FMT_STR, seqNum, randomHex(8))
→ getMetaDebugDirPath(bucketDir) / file
```

**Calls**: [getMetaDebugDirPath](#getMetaDebugDirPath)

### getLatestTxSetFilePath

```
dir = getMetaDebugDirPath(bucketDir)
→ dir / DEBUG_TX_SET_FILENAME
```

**Calls**: [getMetaDebugDirPath](#getMetaDebugDirPath)

### listMetaDebugFiles

```
dir = getMetaDebugDirPath(bucketDir)
files = findfiles(dir, name matches META_DEBUG_FILE_REGEX)
sort(files)
→ files
```

**Calls**: [getMetaDebugDirPath](#getMetaDebugDirPath) | [findfiles](Fs.pc.md#findfiles)

### isDebugSegmentBoundary

```
→ ledgerSeq % META_DEBUG_LEDGER_SEGMENT_SIZE == 0
```

### getNumberOfDebugFilesToKeep

"Always keep an extra older file in case the newest file just got rotated,
to preserve METADATA_DEBUG_LEDGERS at all times."

```
segLen = META_DEBUG_LEDGER_SEGMENT_SIZE
→ ceil_div(numLedgers, segLen) + 1
```

### getDebugMetaRegexForLedger

```
regexStr = format("meta-debug-{seqNum:08x}-[hex]+\\.xdr(\\.gz)?")
→ regex(regexStr)
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~55    | ~25        |
| Functions    | 7      | 7          |
