## Pseudocode: stellar-core/src/historywork/GzipFileWork.cpp

Extends RunCommandWork. Compresses a file via `gzip`.

### constructor

```
store filenameNoGz, keepExisting
checkNoGzipSuffix(filenameNoGz)
```

### onReset

```
filenameGz = filenameNoGz + ".gz"
remove filenameGz
```

### getCommand

```
cmdLine = "gzip "
if keepExisting:
  cmdLine += "-c "
  outFile = filenameNoGz + ".gz"
cmdLine += filenameNoGz

→ CommandInfo(cmdLine, outFile)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 25     | 15         |
| Functions     | 3      | 3          |
