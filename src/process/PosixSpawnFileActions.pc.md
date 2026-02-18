## Pseudocode: stellar-core/src/process/PosixSpawnFileActions.cpp

RAII wrapper around POSIX spawn file actions (Unix only, guarded by `#ifndef _WIN32`).

### ~PosixSpawnFileActions (destructor)

```
fn ~PosixSpawnFileActions():
  if mInitialized:
    err = posix_spawn_file_actions_destroy(mFileActions)
    if err:
      log error
```

### initialize

```
fn initialize():
  GUARD mInitialized → return (already initialized)

  err = posix_spawn_file_actions_init(mFileActions)
  if err:
    → error "posix_spawn_file_actions_init() failed"

  mInitialized = true
```

### addOpen

```
fn addOpen(fildes, fileName, oflag, mode):
  ASSERT: !fileName.empty()
  initialize()

  err = posix_spawn_file_actions_addopen(
    mFileActions, fildes, fileName, oflag, mode)
  if err:
    → error "posix_spawn_file_actions_addopen() failed"
```

### operator posix_spawn_file_actions_t*

```
fn operator posix_spawn_file_actions_t*():
  if mInitialized:
    → &mFileActions
  → nullptr
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 42     | 22         |
| Functions     | 4      | 4          |
