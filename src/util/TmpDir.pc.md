## Pseudocode: stellar-core/src/util/TmpDir.cpp

Temporary directory management with automatic cleanup.
TmpDir creates a uniquely-named directory and deletes it on
destruction; TmpDirManager manages a root directory for
creating multiple temporary subdirectories.

### TmpDir (constructor)

```
attempts = 0
loop:
  hex = random_bytes(8) as hex string
  name = prefix + "-" + hex
  if mkpath(name) succeeds:
    mPath = name
    break
  attempts += 1
  GUARD attempts > 100
    → error "failed to create TmpDir"
```

### TmpDir::getName

```
→ *mPath
```

### TmpDir::~TmpDir

```
GUARD mPath is null            → return
if path exists:
  deltree(path)
reset mPath
```

### TmpDirManager (constructor)

```
clean()
if not mkpath(root):
  → error "Could not create directory"
```

**Calls**: [`clean`](#tmpdirmanagerclean)

### TmpDirManager::~TmpDirManager

```
clean()
```

**Calls**: [`clean`](#tmpdirmanagerclean)

### TmpDirManager::clean

```
if root exists:
  deltree(root)
```

### TmpDirManager::tmpDir

```
→ new TmpDir(root + "/" + prefix)
```

**Calls**: [`TmpDir (constructor)`](#tmpdir-constructor)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~70    | ~30        |
| Functions     | 7      | 7          |
