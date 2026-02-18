## Pseudocode: stellar-core/src/process/ProcessManagerImpl.cpp

Manages spawning, monitoring, and shutting down external subprocesses.
Supports both POSIX (posix_spawnp + SIGCHLD) and Windows (CreateProcess
+ waitable handles). Enforces a configurable concurrency limit via a
pending queue, and provides progressive shutdown (polite then forced).

STATE_MACHINE: ProcessLifecycle
  STATES: [PENDING, RUNNING, TRIED_POLITE_SHUTDOWN,
           TRIED_FORCED_SHUTDOWN, TERMINATED]
  TRANSITIONS:
    PENDING  -> RUNNING:                on run()
    RUNNING  -> TRIED_POLITE_SHUTDOWN:  on politeShutdown
    TRIED_POLITE_SHUTDOWN -> TRIED_FORCED_SHUTDOWN:
                                        on forcedShutdown
    (any running) -> TERMINATED:        on process exit
    PENDING  -> (cancelled):            on shutdown

---

### Helper: mapExitStatusToErrorCode

```
mapExitStatusToErrorCode(cmdLine, pid, status):
  @platform(Windows):
    -> error_code(status)

  @platform(POSIX):
    if WIFEXITED(status):
      @platform(Linux):
        "Linux posix_spawnp does not fault on
         file-not-found; exit 127 means likely
         missing command"
        if WEXITSTATUS(status) == 127:
          warn "likely missing command"

      "FIXME: conveys exit status in system
       category, but errno has nothing to do
       with process exit values"
      -> error_code(WEXITSTATUS(status))
    else:
      "FIXME: collapse all non-WIFEXITED exits
       into a single exit 1"
      -> error_code(1)
```

### ProcessManager::create

```
create(app):
  -> new ProcessManagerImpl(app)
```

---

### ProcessExitEvent::Impl (constructor)

```
Impl(outerTimer, outerEc, cmdLine,
     outFile, tempFile, procManager):
  mOuterTimer = outerTimer
  mOuterEc = outerEc
  mCmdLine = cmdLine
  mOutFile = outFile
  mTempFile = tempFile
  mProcManagerImpl = procManager (weak ref)
  mLifecycle = PENDING
  mProcessId = -1
```

### ProcessExitEvent::Impl::finish

```
finish():
  ASSERT: mLifecycle == TERMINATED

  if mOutFile is not empty:
    if outFile already exists:
      warn "outfile already exists"
      -> false
    else if rename(mTempFile -> mOutFile) fails:
      -> false
  -> true
```

### ProcessExitEvent::Impl::cancel

```
cancel(ec):
  mOuterEc = ec
  mOuterTimer.cancel()
```

---

### ProcessManagerImpl (constructor)

```
@platform(POSIX):
  ProcessManagerImpl(app):
    mMaxProcesses =
      app.config.MAX_CONCURRENT_SUBPROCESSES
    mIOContext = app.getClock().getIOContext()
    mSigChild = signal_set(mIOContext, SIGCHLD)
    mTmpDir = app.getTmpDirManager()
      .tmpDir("process")
    startWaitingForSignalChild()

@platform(Windows):
  ProcessManagerImpl(app):
    mMaxProcesses =
      app.config.MAX_CONCURRENT_SUBPROCESSES
    mIOContext = app.getClock().getIOContext()
    mTmpDir = app.getTmpDirManager()
      .tmpDir("process")
```

### ProcessManagerImpl (destructor)

```
~ProcessManagerImpl():
  @platform(POSIX):
    mSigChild.cancel()

  "Trigger shutdown (idempotent)"
  shutdown()

  "Race against process exits with retries"
  for i in 0..2 while mProcesses not empty:
    sleep(10ms)
    reapChildren()
    if mProcesses is empty:
      break
    "Progressively more forcible shutdown"
    tryProcessShutdownAll()
```

**Calls**: `shutdown`, `reapChildren`, `tryProcessShutdownAll`

### getNumRunningProcesses

```
getNumRunningProcesses():
  lock mProcessesMutex
  n = 0
  for each pe in mProcesses:
    if pe.mLifecycle == RUNNING:
      n++
  -> n
```

### getNumRunningOrShuttingDownProcesses

```
getNumRunningOrShuttingDownProcesses():
  lock mProcessesMutex
  -> mProcesses.size()
```

### isShutdown

```
isShutdown():
  -> mIsShutdown
```

### shutdown

```
shutdown():
  lock mProcessesMutex
  GUARD mIsShutdown    -> return

  MUTATE mIsShutdown = true

  "Cancel all pending"
  for each pending in mPending:
    pending.cancel(ABORT_ERROR_CODE)
  mPending.clear()

  tryProcessShutdownAll()
```

**Calls**: `tryProcessShutdownAll`

### tryProcessShutdownAll

```
tryProcessShutdownAll():
  lock mProcessesMutex
  for each pe in mProcesses:
    tryProcessShutdown(pe)
```

**Calls**: `tryProcessShutdown`

### tryProcessShutdown

```
tryProcessShutdown(pe):
  lock mProcessesMutex
  checkInvariants()

  GUARD pe is null    -> throw "invalid pointer"

  switch pe.mLifecycle:
    case PENDING:
      pendingIt = find pe in mPending
      if not found:
        -> false
      pe.cancel(ABORT_ERROR_CODE)
      mPending.erase(pendingIt)

    case TRIED_FORCED_SHUTDOWN:
    case TERMINATED:
      "Nothing more to do"

    default:
      pid = pe.getProcessId()
      GUARD pid not in mProcesses  -> false

      if pe.mLifecycle ==
         TRIED_POLITE_SHUTDOWN:
        -> forcedShutdown(pe)
      else:
        -> politeShutdown(pe)

  -> true
```

**Calls**: `checkInvariants`, `politeShutdown`, `forcedShutdown`

### handleProcessTermination

```
handleProcessTermination(pid, status):
  lock mProcessesMutex
  checkInvariants()

  pair = mProcesses.find(pid)
  GUARD pair not found
    -> mapExitStatusToErrorCode("", pid, status)

  impl = pair.second.mImpl
  ASSERT: impl.mLifecycle != TERMINATED
  MUTATE impl.mLifecycle = TERMINATED

  ec = mapExitStatusToErrorCode(
    impl.mCmdLine, pid, status)

  if not impl.finish():
    "If no error yet, set try_again error"
    if ec is success:
      ec = error_code(try_again)

  mProcesses.erase(pair)

  "Fire off new processes before callback"
  maybeRunPendingProcesses()

  impl.cancel(ec)
  -> ec
```

**Calls**: `mapExitStatusToErrorCode`, `finish`, `maybeRunPendingProcesses`

---

### startWaitingForSignalChild

```
@platform(POSIX):
  startWaitingForSignalChild():
    lock mProcessesMutex
    mSigChild.async_wait(handleSignalChild)

@platform(Windows):
  startWaitingForSignalChild():
    "No-op: uses waitable object handles"
```

### handleSignalChild

```
@platform(POSIX):
  handleSignalChild():
    GUARD isShutdown()    -> return
    startWaitingForSignalChild()
    reapChildren()

@platform(Windows):
  handleSignalChild():
    "No-op"
```

**Calls**: `startWaitingForSignalChild`, `reapChildren`

### reapChildren

```
@platform(POSIX):
  reapChildren():
    signaledChildren = []
    lock mProcessesMutex

    for each (pid, _) in mProcesses:
      status = 0
      if waitpid(pid, status, WNOHANG) > 0:
        signaledChildren.append((pid, status))

    for each (pid, status) in signaledChildren:
      handleProcessTermination(pid, status)

@platform(Windows):
  reapChildren():
    "No-op: uses waitable object handles"
```

**Calls**: `handleProcessTermination`

---

### politeShutdown

```
@platform(POSIX):
  politeShutdown(pe):
    checkInvariants()
    GUARD pe.mLifecycle >=
      TRIED_POLITE_SHUTDOWN    -> true
    MUTATE pe.mLifecycle = TRIED_POLITE_SHUTDOWN
    pe.cancel(ABORT_ERROR_CODE)
    if kill(pid, SIGTERM) != 0:
      -> false
    -> true

@platform(Windows):
  politeShutdown(pe):
    checkInvariants()
    GUARD pe.mLifecycle >=
      TRIED_POLITE_SHUTDOWN    -> true
    MUTATE pe.mLifecycle = TRIED_POLITE_SHUTDOWN
    pe.cancel(ABORT_ERROR_CODE)
    if not GenerateConsoleCtrlEvent(
        CTRL_C_EVENT, pid):
      -> false
    -> true
```

### forcedShutdown

```
@platform(POSIX):
  forcedShutdown(pe):
    checkInvariants()
    GUARD pe.mLifecycle >=
      TRIED_FORCED_SHUTDOWN    -> true
    MUTATE pe.mLifecycle = TRIED_FORCED_SHUTDOWN
    if kill(pid, SIGKILL) != 0:
      -> false
    -> true

@platform(Windows):
  forcedShutdown(pe):
    checkInvariants()
    GUARD pe.mLifecycle >=
      TRIED_FORCED_SHUTDOWN    -> true
    MUTATE pe.mLifecycle = TRIED_FORCED_SHUTDOWN
    if not TerminateProcess(handle, 1):
      -> false
    pe.mProcessHandle.cancel()
    -> true
```

---

### ProcessExitEvent::Impl::run

```
@platform(POSIX):
  run():
    manager = mProcManagerImpl.lock()
    ASSERT: manager exists and not shutdown
    ASSERT: mLifecycle == PENDING

    args = split(mCmdLine) on whitespace
    argv = args as null-terminated array

    fileActions = PosixSpawnFileActions()
    if mOutFile is not empty:
      fileActions.addOpen(
        stdout, mTempFile, O_RDWR|O_CREAT, 0600)

    "Close inherited file descriptors"
    CONST maxGAP = 512
    for fd in 3..maxFds while gap < maxGAP:
      flags = fcntl(fd, F_GETFD)
      if flags valid:
        if FD_CLOEXEC not set:
          fcntl(fd, F_SETFD, flags | FD_CLOEXEC)
        lastFd = fd

    err = posix_spawnp(mProcessId, argv[0],
      fileActions, null, argv, environ)
    if err:
      throw "posix_spawn() failed"

    MUTATE mLifecycle = RUNNING

@platform(Windows):
  run():
    manager = mProcManagerImpl.lock()
    ASSERT: manager exists and not shutdown
    ASSERT: mLifecycle == PENDING

    if mOutFile is not empty:
      si.hStdOutput = CreateFile(
        mTempFile, GENERIC_WRITE,
        FILE_SHARE_WRITE|FILE_SHARE_READ,
        CREATE_ALWAYS)
      if invalid handle:
        throw "CreateFile() failed"

    prepare startup info with handle list

    if not CreateProcess(mCmdLine,
        CREATE_NEW_PROCESS_GROUP |
        EXTENDED_STARTUPINFO_PRESENT):
      throw "CreateProcess() failed"

    mProcessHandle = pi.hProcess
    mProcessId = pi.dwProcessId

    "Async wait on process handle"
    mProcessHandle.async_wait(callback):
      if ec (error on handle):
        manager.handleProcessTermination(pid, 1)
      else:
        exitCode = GetExitCodeProcess(handle)
        manager.handleProcessTermination(
          pid, exitCode)

    MUTATE mLifecycle = RUNNING
```

**Calls**: `handleProcessTermination`  
REF: PosixSpawnFileActions::addOpen

---

### runProcess

```
runProcess(cmdLine, outFile):
  lock mProcessesMutex
  pe = new ProcessExitEvent(mIOContext)
  weakSelf = weak_ptr to self

  tempFile = mTmpDir + "/temp-" +
    mTempFileCount++
  pe.mImpl = new Impl(
    pe.mTimer, pe.mEc, cmdLine,
    outFile, tempFile, weakSelf)
  mPending.push_back(pe)

  maybeRunPendingProcesses()
  -> weak_ptr(pe)
```

**Calls**: `maybeRunPendingProcesses`

### maybeRunPendingProcesses

```
maybeRunPendingProcesses():
  checkInvariants()
  GUARD mIsShutdown    -> return

  lock mProcessesMutex
  while mPending is not empty
    and numRunningOrShuttingDown < mMaxProcesses:

    i = mPending.pop_front()
    try:
      if i.mOutFile not empty
         and outFile already exists:
        throw "output file already exists"

      i.mImpl.run()
      pid = i.mImpl.getProcessId()
      if pid already in mProcesses:
        throw "process already exists"
      mProcesses[pid] = i
    catch error:
      i.cancel(io_error)
```

**Calls**: `checkInvariants`, `getNumRunningOrShuttingDownProcesses`, `run`

### checkInvariants

```
checkInvariants():
  lock mProcessesMutex

  if mIsShutdown:
    ASSERT: mPending is empty

  for each pe in mPending:
    ASSERT: pe.mLifecycle == PENDING

  for each (pid, pe) in mProcesses:
    ASSERT: pe.mLifecycle != PENDING
    ASSERT: pe.getProcessId() == pid
```

---

### ProcessExitEvent (constructor)

```
ProcessExitEvent(io_context):
  mTimer = new RealTimer(io_context)
  mImpl = null
  mEc = new error_code
  mTimer.expires_from_now(duration::max())
```

### ProcessExitEvent::async_wait

"When you cancel a timer, asio delivers
 operation_aborted to all waiters, even with a
 different error_code. So route the actual
 process-exit condition through a shared variable."

```
async_wait(handler):
  ec = mEc
  mTimer.async_wait(callback):
    handler(ec)
```

---

### Helper: split (POSIX only)

```
split(s):
  -> split s on whitespace using regex
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~952   | ~330       |
| Functions     | 24     | 24         |
