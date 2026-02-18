## Pseudocode: stellar-core/src/main/Diagnostics.cpp

Reads a bucket file and prints statistics about entry
types, sizes, and optionally per-account aggregates.

### bucketStats

```
function bucketStats(filename, aggregateAccounts):
  stream = openXDRInput(filename)

  ledgerEntriesSizeBytes = map<EntryType, int>
  ledgerEntriesCount     = map<EntryType, int>
  deadEntryCount         = map<EntryType, int>
  bucketEntriesCount     = map<BucketEntryType, int>
  perAccountBytes        = map<AccountID, int>
  perAccountCount        = map<AccountID, int>

  while stream.readOne(entry):
    ++bucketEntriesCount[entry.type]

    switch entry.type:
      case LIVEENTRY, INITENTRY:
        le = entry.liveEntry.data
        t = le.type
        bytes = xdr_serialize_size(entry)
        ledgerEntriesSizeBytes[t] += bytes
        ++ledgerEntriesCount[t]

        if aggregateAccounts:
          k = null
          switch t:
            case ACCOUNT:
              k = le.account.accountID
            case TRUSTLINE:
              k = le.trustLine.accountID
            case OFFER:
              k = le.offer.sellerID
            case DATA:
              k = le.data.accountID
          if k != null:
            perAccountBytes[k] += bytes
            ++perAccountCount[k]

      case DEADENTRY:
        ++deadEntryCount[entry.deadEntry.type]

      case METAENTRY:
        root["LEDGER_VERSION"] =
          entry.metaEntry.ledgerVersion

  "Emit bucket entry counts"
  for each (type, count) in bucketEntriesCount:
    root["BUCKET_ENTRIES"][type.name] = count

  "Emit ledger entry stats"
  for each (type, count) in ledgerEntriesCount:
    totalBytes = ledgerEntriesSizeBytes[type]
    avgBytes = totalBytes / count
    deadCount = deadEntryCount.get(type, 0)
    root["LEDGER_ENTRIES"][type.name] =
      { count, dead_count, avg: avgBytes }

  if aggregateAccounts:
    "compute per account stats"
    collect bytes and entries into sorted vectors
    addStats(root["AGG_ACCOUNT"]["BYTES"],
      bytesSorted, totalBytes)
    addStats(root["AGG_ACCOUNT"]["ENTRIES"],
      entriesSorted, totalEntries)

  print root as styled JSON
```

**Calls**: `addStats` (inline lambda computing count, total, min, max, avg, P50, P99)

### Helper: addStats

```
function addStats(output, sorted_values, total):
  output["count"] = sorted_values.size
  output["total"] = total
  output["min"]   = sorted_values[0]
  output["max"]   = sorted_values[last]
  output["avg"]   = total / sorted_values.size
  output["P50"]   = sorted_values[size / 2]
  output["P99"]   = sorted_values[size * 99 / 100]
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 133    | 64         |
| Functions     | 2      | 2          |
