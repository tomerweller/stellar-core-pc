## Pseudocode: stellar-core/src/herder/RustQuorumCheckerAdaptor.cpp

Adaptor layer between stellar-core and the Rust-based quorum
intersection checker. Handles JSON serialization of quorum maps,
subprocess management, and result parsing.

### Helper: toQuorumMapJson

```
toQuorumMapJson(qmap):
  ret = { "nodes": [] }
  for each (nodeID, nodeInfo) in qmap:
    node = { "node": strKey(nodeID) }
    if nodeInfo.mQuorumSet is not null:
      node["qset"] = LocalNode.toJson(
        nodeInfo.mQuorumSet)
          REF: LocalNode::toJson
    else:
      node["qset"] = {}
    append node to ret["nodes"]
  → ret
```

### Helper: toQuorumSplitJson

```
toQuorumSplitJson(split):
  → [ [strKey for each node in split.left],
      [strKey for each node in split.right] ]
```

### Helper: fromQuorumSplitJson

```
fromQuorumSplitJson(split, value):
  GUARD not array or size != 2 or children
    not arrays → error "must be array of two arrays"
  split.first = parse each string as NodeID
  split.second = parse each string as NodeID
  GUARD any element not string → error
```

### Helper: toCriticalGroupsJson

```
toCriticalGroupsJson(criticalGroups):
  → [ [strKey(nd) for nd in group]
      for group in criticalGroups ]
```

### Helper: fromCriticalGroupsJson

```
fromCriticalGroupsJson(criticalGroups, value):
  GUARD not array → error "must be an array"
  for each groupValue in value:
    GUARD groupValue not array → error
    group = set of NodeIDs parsed from strings
    GUARD any element not string → error
    insert group into criticalGroups
```

### Helper: fromQuorumCheckerStatusJson

```
fromQuorumCheckerStatusJson(value):
  GUARD not unsigned int → error
  GUARD value > UNKNOWN → error "invalid status"
  → cast to QuorumCheckerStatus
```

### Helper: writeResults

```
writeResults(outPath, status, split,
    criticalGroups, metrics, errorMsg):
  results = {
    "status": status,
    "quorum_split": toQuorumSplitJson(split),
    "intersection_critical_groups":
      toCriticalGroupsJson(criticalGroups),
    "error": errorMsg,
    "metrics": metrics.toJson()
  }
  GUARD cannot open/write/flush file → error
  write results to outPath
```

### QuorumCheckerMetrics (constructor)

```
QuorumCheckerMetrics():
  all counters = 0

QuorumCheckerMetrics(jsonValue):
  GUARD not object → error
  GUARD each required field missing or wrong type
      → error for each
  parse: successfulRun, failedRun, abortedRun,
    resultPotentialSplit, resultUnknown,
    cumulativeTimeMs, cumulativeMemByte
```

### QuorumCheckerMetrics::toJson

```
toJson():
  → {
    "successful_run_count": mSuccessfulRun,
    "failed_run_count": mFailedRun,
    "aborted_run_count": mAbortedRun,
    "result_potential_split_count":
      mResultPotentialSplit,
    "result_unknown_count": mResultUnknown,
    "cumulative_time_ms": mCumulativeTimeMs,
    "cumulative_mem_byte": mCumulativeMemByte
  }
```

### QuorumCheckerMetrics::flush

```
flush(metricsRegistry):
  increment each counter in registry by local value
  reset all local counters to 0
```

### checkQuorumIntersectionInner

```
checkQuorumIntersectionInner(qmap, split,
    limits, metrics):
  --- Serialize qmap to XDR buffers ---
  for each (nodeID, qset) in qmap:
    if qset is not null:
      add node and qset to buffers
    else:
      skip (log debug)

  usage = { time_ms=0, mem_bytes=0 }
  try:
    status = rust_bridge::
      network_enjoys_quorum_intersection(
        nodes, quorumSets, split, limits, usage)

    MUTATE metrics cumulativeTimeMs += usage.time_ms
    MUTATE metrics cumulativeMemByte += usage.mem_bytes
    MUTATE metrics successfulRun += 1
    if status == UNKNOWN:
      MUTATE metrics resultUnknown += 1
    else if status == SAT:
      MUTATE metrics resultPotentialSplit += 1

    "Update time limit. Memory is transient."
    if limits.time_ms < usage.time_ms:
      limits.time_ms = 0
    else:
      limits.time_ms -= usage.time_ms
    → status

  on error:
    MUTATE metrics failedRun += 1
    MUTATE metrics cumulativeTimeMs += usage.time_ms
    MUTATE metrics cumulativeMemByte += usage.mem_bytes
    → rethrow as RustQuorumCheckerError
```

### networkEnjoysQuorumIntersection

```
networkEnjoysQuorumIntersection(inJsonPath,
    timeLimitMs, memoryLimitBytes,
    analyzeCriticalGroups, outResultJsonPath):
  qmap = parseQuorumMapFromJson(inJsonPath)
      REF: HerderUtils::parseQuorumMapFromJson
  status = UNKNOWN

  try:
    limits = { timeLimitMs, memoryLimitBytes }
    status = checkQuorumIntersectionInner(
      qmap, split, limits, metrics)

    "only run critical analysis if UNSAT"
    if status == UNSAT and analyzeCriticalGroups:
      cb = lambda(qmap, _cfg):
        → checkQuorumIntersectionInner(
            qmap, _, limits, metrics) == UNSAT
      criticalGroups =
        getIntersectionCriticalGroups(qmap, cb)
          REF: QuorumIntersectionChecker::
               getIntersectionCriticalGroups

    writeResults(outPath, status, split,
      criticalGroups, metrics, "")

  on error:
    writeResults(outPath, status, split,
      criticalGroups, metrics, error.message)

  → status
```

**Calls**: [checkQuorumIntersectionInner](#checkquorumintersectioninner), [Helper: writeResults](#helper-writeresults)

### runQuorumIntersectionCheckAsync

```
runQuorumIntersectionCheckAsync(app, currHash,
    ledger, tmpDirName, qmap, hState, pm,
    timeLimitMs, memoryLimitBytes,
    analyzeCriticalGroups):
  quorumMapFile = "{tmpDir}/quorum_map.json"
  qicOutFile = "{tmpDir}/out.txt"
  qicResultJson = "{tmpDir}/result.json"

  --- Write quorum map to file ---
  qmapJson = toQuorumMapJson(qmap)
  GUARD cannot open/write/flush/close file
      → log error, reset hState, return

  --- Launch subprocess ---
  "propagate SCP logging level to subprocess"
  cmdline = "{exe} check-quorum-intersection
    {quorumMapFile} --ll {logLevel}
    --result-json {qicResultJson}
    --time-limit-ms {timeLimitMs}
    --memory-limit-bytes {memoryLimitBytes}
    [--analyze-critical-groups]"

  evt = pm.runProcess(cmdline, qicOutFile)
  GUARD evt is null
      → log error, reset hState, return

  --- Async callback on completion ---
  on evt complete(ec):
    hStateSP = hState.lock()
    GUARD hStateSP is null → return
        NOTE: "herder shutdown in progress"

    ecode = ec.value
    NOTE: "ecode=1 for aborts due to memory limit;
     see mapExitStatusToErrorCode"

    if ecode in {UNSAT, SAT, UNKNOWN}:
      try:
        res = parseResultsJson(qicResultJson)
        hStateSP.mStatus =
          fromQuorumCheckerStatusJson(res["status"])
        metrics = QuorumCheckerMetrics(res["metrics"])
        metrics.flush(hStateSP.mMetrics)

        if ecode in {UNSAT, SAT}:
          "only update on complete run"
          MUTATE hStateSP numNodes = numNodes
          MUTATE hStateSP lastCheckLedger = ledger
          MUTATE hStateSP lastCheckQuorumMapHash =
            currHash
          parse split from res["quorum_split"]
          parse criticalGroups from res
          if status == UNSAT:
            MUTATE hStateSP lastGoodLedger = ledger

      on RustQuorumCheckerError:
        log error

    else:
      increment aborted-run counter
      log error "command failed, rc = {ecode}"

    hStateSP.reset(app)
```

**Calls**: [Helper: toQuorumMapJson](#helper-toquorummapjson), [Helper: fromQuorumSplitJson](#helper-fromquorumsplitjson), [Helper: fromCriticalGroupsJson](#helper-fromcriticalgroupsjson), [Helper: fromQuorumCheckerStatusJson](#helper-fromquorumcheckerstatusjson)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 580    | 175        |
| Functions     | 14     | 14         |
