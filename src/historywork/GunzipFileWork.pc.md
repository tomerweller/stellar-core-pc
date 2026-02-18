## Pseudocode: stellar-core/src/historywork/GunzipFileWork.cpp

Extends RunCommandWork. Decompresses a .gz file via `gzip -d`.

### constructor

```
store filenameGz, keepExisting
checkGzipSuffix(filenameGz)
```

### getCommand

```
cmdLine = "gzip -d "
if keepExisting:
  cmdLine += "-c "
  outFile = filenameGz without ".gz" suffix
cmdLine += filenameGz

→ CommandInfo(cmdLine, outFile)
```

### onReset

```
filenameNoGz = filenameGz without ".gz" suffix
remove filenameNoGz
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 25     | 15         |
| Functions     | 3      | 3          |
