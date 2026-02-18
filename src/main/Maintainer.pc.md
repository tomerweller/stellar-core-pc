## Pseudocode: stellar-core/src/main/Maintainer.cpp

Periodic maintenance: trims old SCP and ledger header
entries from the database.

### start

```
function start():
  ASSERT: threadIsMain()
  c = app.config

  GUARD maintenance_period <= 0
    or maintenance_count <= 0 → return

  "compare number of ledgers deleted per
   maintenance cycle with actual number"
  ledgersPerPeriod = bigDivide(
    maintenance_period, 1,
    expectedLedgerCloseTime, ROUND_UP)

  if maintenance_count <= ledgersPerPeriod:
    warn "Maintenance may not be able to keep up"

  scheduleMaintenance()
```

### scheduleMaintenance

```
function scheduleMaintenance():
  ASSERT: threadIsMain()
  timer.expires_from_now(
    config.AUTOMATIC_MAINTENANCE_PERIOD)
  timer.async_wait(→ tick())
```

### tick

```
function tick():
  ASSERT: threadIsMain()
  performMaintenance(
    config.AUTOMATIC_MAINTENANCE_COUNT)
  scheduleMaintenance()
```

### performMaintenance

```
function performMaintenance(count):
  ASSERT: threadIsMain()

  "Calculate the minimum of the LCL and/or
   any queued checkpoint"
  lcl = ledgerManager.lastClosedLedgerNum
  ql = HistoryManager.getMinLedgerQueuedToPublish()
  qmin = (ql == 0) ? lcl : min(ql, lcl)

  "Next calculate, given qmin, the first ledger
   it'd be safe to delete while still keeping
   everything required to publish"
  freq = checkpointFrequency
  lmin = (qmin >= freq) ? qmin - freq : 0

  "Cleanup SCP history, always from main"
  HerderPersistence.deleteOldEntries(
    lmin, count)
    REF: HerderPersistenceImpl::deleteOldEntries

  if config.parallelLedgerClose():
    "Cleanup headers from background, to avoid
     conflicts with closing ledgers"
    postOnLedgerCloseThread(→
      LedgerHeaderUtils.deleteOldEntries(
        lmin, count))
  else:
    LedgerHeaderUtils.deleteOldEntries(
      lmin, count)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 100    | 52         |
| Functions     | 4      | 4          |
