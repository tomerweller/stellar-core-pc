## Pseudocode: stellar-core/src/historywork/MakeRemoteDirWork.cpp

Extends RunCommandWork. Creates a directory on a remote history archive.

### constructor

```
store dir, archive
ASSERT: archive is not null
```

### getCommand

```
if archive.hasMkdirCmd():
  cmdLine = archive.mkdirCmd(dir)
else:
  cmdLine = ""

→ CommandInfo(cmdLine, outFile="")
```

NOTE: An empty command causes RunCommandWork::onRun to return SUCCESS immediately.

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 18     | 10         |
| Functions     | 2      | 2          |
