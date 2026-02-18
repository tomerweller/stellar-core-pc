## Pseudocode: stellar-core/src/ledger/SorobanMetrics.cpp

Metrics collector for Soroban smart contract operations.
Accumulates per-ledger counters and publishes them as
histograms at ledger close, then resets for the next ledger.

### SorobanMetrics (constructor)

```
SorobanMetrics(metricsRegistry):
  "Initialize all histogram, meter, timer, and counter
   metric handles from the registry"

  Ledger-wide histograms:
    tx-count, cpu-insn, txs-size-byte,
    read-entry, read-ledger-byte,
    write-entry, write-ledger-byte,
    host-fn cpu-insns-ratio,
    host-fn cpu-insns-ratio-excl-vm

  Per-tx histograms:
    tx size-byte

  InvokeHostFunctionOp meters:
    read-entry, write-entry,
    read/write key-byte, ledger-byte,
    data-byte, code-byte,
    emit-event, emit-event-byte,
    cpu-insn, mem-byte,
    invoke-time-nsecs,
    cpu-insn-excl-vm,
    invoke-time-nsecs-excl-vm,
    declared-cpu-insns-usage-ratio,
    max-rw-key/data/code-byte,
    max-emit-event-byte,
    success, failure, exec timer

  ExtendFootprintTTLOp meters:
    read-ledger-byte, exec timer

  RestoreFootprintOp meters:
    read-ledger-byte, write-ledger-byte, exec timer

  Config counters:
    contract max key/data/code byte,
    tx max size/cpu/mem/read/write limits,
    tx max emit-event-byte,
    ledger max tx-count/insns/size/read/write,
    bucket-list-target-size, fee-write-1kb

  Module cache metrics:
    num-entries, compilation-time,
    rebuild-time, rebuild-bytes,
    contract-code-size, contract-data-size,
    contract-code-entries, contract-data-entries
```

### accumulateModelledCpuInsns

```
accumulateModelledCpuInsns(insnsCount,
    insnsExclVmCount, hostFnExecTimeNsecs):
  MUTATE mLedgerInsnsCount += insnsCount
  MUTATE mLedgerInsnsExclVmCount += insnsExclVmCount
  MUTATE mLedgerHostFnExecTimeNsecs +=
    hostFnExecTimeNsecs
```

### accumulateLedgerTxCount

```
accumulateLedgerTxCount(txCount):
  MUTATE mCounterLedgerTxCount += txCount
```

### accumulateLedgerCpuInsn

```
accumulateLedgerCpuInsn(cpuInsn):
  MUTATE mCounterLedgerCpuInsn += cpuInsn
```

### accumulateLedgerTxsSizeByte

```
accumulateLedgerTxsSizeByte(txsSizeByte):
  MUTATE mCounterLedgerTxsSizeByte += txsSizeByte
```

### accumulateLedgerReadEntry

```
accumulateLedgerReadEntry(readEntry):
  MUTATE mCounterLedgerReadEntry += readEntry
```

### accumulateLedgerReadByte

```
accumulateLedgerReadByte(readByte):
  MUTATE mCounterLedgerReadByte += readByte
```

### accumulateLedgerWriteEntry

```
accumulateLedgerWriteEntry(writeEntry):
  MUTATE mCounterLedgerWriteEntry += writeEntry
```

### accumulateLedgerWriteByte

```
accumulateLedgerWriteByte(writeByte):
  MUTATE mCounterLedgerWriteByte += writeByte
```

### publishAndResetLedgerWideMetrics

```
publishAndResetLedgerWideMetrics():
  publish mCounterLedgerTxCount → mLedgerTxCount
  publish mCounterLedgerCpuInsn → mLedgerCpuInsn
  publish mCounterLedgerTxsSizeByte
    → mLedgerTxsSizeByte
  publish mCounterLedgerReadEntry → mLedgerReadEntry
  publish mCounterLedgerReadByte
    → mLedgerReadLedgerByte
  publish mCounterLedgerWriteEntry
    → mLedgerWriteEntry
  publish mCounterLedgerWriteByte
    → mLedgerWriteLedgerByte

  "Compute femtosecond-per-instruction ratio"
  ratio = mLedgerHostFnExecTimeNsecs * 1_000_000
    / max(mLedgerInsnsCount, 1)
  publish ratio → mLedgerHostFnCpuInsnsRatio

  ratioExclVm = mLedgerHostFnExecTimeNsecs * 1_000_000
    / max(mLedgerInsnsExclVmCount, 1)
  publish ratioExclVm
    → mLedgerHostFnCpuInsnsRatioExclVm

  "Reset all accumulators to zero"
  reset all mCounter* and mLedger* to 0
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 180    | 75         |
| Functions     | 10     | 10         |
