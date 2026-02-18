# Pseudocode: stellar-core/src/util/Fs.cpp

## Module: Filesystem operations — locking, renaming, path helpers

---

### lockFile

```
GUARD path already in lockMap → ERROR "already locked"

(POSIX):
  fd = open(path, RDWR | CREAT)
  GUARD fd == -1 → ERROR "unable to open"
  r = flock(fd, EXCLUSIVE | NONBLOCK)
  GUARD r != 0 → close(fd), ERROR "unable to flock"
  lockMap[path] = fd

(Windows):
  h = CreateFile(path, exclusive, DELETE_ON_CLOSE)
  GUARD h == INVALID → ERROR "unable to create lock"
  lockMap[path] = h
```

### unlockFile

```
it = lockMap.find(path)
GUARD it not found → ERROR "file was not locked"
close handle / fd at it
lockMap.erase(it)
```

---

### flushFileChanges

```
(POSIX):
  while fsync(fd) == -1:
    if errno == EINTR: continue
    → ERROR

(Windows):
  GUARD FlushFileBuffers fails → ERROR
```

### openFileToWrite

```
(POSIX):
  while open(path, CREAT | WRONLY | APPEND) == -1:
    if errno == EINTR: continue
    → ERROR
  → fd

(Windows):
  h = CreateFile(path, READ|WRITE, CREATE_ALWAYS)
  GUARD h == INVALID → ERROR
  → h
```

### durableRename

```
(POSIX):
  filesystem::rename(src, dst)
  GUARD error → return false
  dfd = open(dir, RDONLY)          // retry on EINTR
  fsync(dfd)                        // retry on EINTR
  close(dfd)                        // retry on EINTR
  → true

(Windows):
  MoveFileEx(src, dst, WRITE_THROUGH | REPLACE_EXISTING)
  GUARD fails → ERROR
  → true
```

---

### exists

```
→ filesystem::exists(name)
```

### mkdir

```
→ filesystem::create_directory(name)
```

### deltree

```
filesystem::remove_all(d)
```

### findfiles

```
result = []
for each entry in directory(p):
  if is_regular_file(entry):
    n = entry.filename
    if predicate(n):
      result.push(n)
→ result
```

### mkpath

```
filesystem::create_directories(path)
→ exists(path) AND is_directory(path)
```

---

### hexStr

```
→ format("{checkpointNum:08x}")
```

### hexDir

```
ASSERT: hexStr matches regex /([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{2}).*/
→ "{byte1}/{byte2}/{byte3}"
```

### baseName

```
→ type + "-" + hexStr + "." + suffix
```

### remoteDir

```
→ type + "/" + hexDir(hexStr)
```

**Calls**: [hexDir](#hexDir)

### remoteName

```
→ remoteDir(type, hexStr) + "/" + baseName(type, hexStr, suffix)
```

**Calls**: [remoteDir](#remoteDir) | [baseName](#baseName)

### checkGzipSuffix

```
GUARD filename extension != ".gz" → ERROR
```

### checkNoGzipSuffix

```
GUARD filename extension == ".gz" → ERROR
```

---

### size (stream)

```
ASSERT: ifs is open
seek to end
result = tell position
seek to beginning
→ max(0, result)
```

### size (filename)

```
→ filesystem::file_size(filename)
```

---

### getMaxHandles

```
(POSIX):
  if getrlimit(NOFILE) succeeds:
    → (rlim_cur * 3) / 4       // leave buffer
  → 64                          // safe default

(Windows):
  → 32000
```

### getOpenHandleCount

```
(Linux):  count entries in /proc/self/fd
(macOS):  count entries in /dev/fd
(Windows): GetProcessHandleCount
(other):  → 0
```

---

### removeWithLog

```
if remove(path) succeeds:
  → true
if ignoreEnoent AND errno == ENOENT:
  → true
→ false
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~400   | ~120       |
| Functions    | 21     | 21         |
