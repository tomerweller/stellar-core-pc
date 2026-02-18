## Pseudocode: stellar-core/src/historywork/PutRemoteFileWork.cpp

Extends RunCommandWork. Uploads a local file to a remote history archive.

### constructor

```
store local, remote, archive
ASSERT: archive is not null
ASSERT: archive.hasPutCmd()
```

### getCommand

```
cmdLine = archive.putFileCmd(local, remote)
→ CommandInfo(cmdLine, outFile="")
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 15     | 8          |
| Functions     | 2      | 2          |
