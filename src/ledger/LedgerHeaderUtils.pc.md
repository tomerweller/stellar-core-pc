## Pseudocode: stellar-core/src/ledger/LedgerHeaderUtils.cpp

SQL persistence and utility functions for ledger headers.
Handles storage, retrieval, validation, streaming to
checkpoint files, and schema management.

### getFlags

```
getFlags(ledgerHeader):
  if ledgerHeader.ext.version == 1:
    → ledgerHeader.ext.v1.flags
  → 0
```

### isValid

```
isValid(ledgerHeader):
  → ledgerHeader.ledgerSeq <= INT32_MAX
    AND ledgerHeader.closeTime <= INT64_MAX
    AND ledgerHeader.feePool >= 0
    AND ledgerHeader.idPool <= INT64_MAX
```

### storeInDatabase

```
storeInDatabase(db, header, session):
  GUARD NOT isValid(header) → error "invalid"

  headerBytes = xdr_serialize(header)
  hash = sha256(headerBytes) as hex
  prevHash = header.previousLedgerHash as hex
  bucketListHash = header.bucketListHash as hex
  headerEncoded = base64_encode(headerBytes)

  INSERT INTO ledgerheaders
    (ledgerhash, prevhash, bucketlisthash,
     ledgerseq, closetime, data)
  VALUES (hash, prevHash, bucketListHash,
    header.ledgerSeq, header.closeTime,
    headerEncoded)

  GUARD affected_rows != 1
    → error "Could not update data"
```

### decodeFromData

```
decodeFromData(base64Data):
  decoded = base64_decode(base64Data)
  ledgerHeader = xdr_deserialize(decoded)
  GUARD NOT isValid(ledgerHeader)
    → error "invalid ledger header (load)"
  → ledgerHeader
```

### loadByHash

```
loadByHash(db, hash):
  SELECT data FROM ledgerheaders
    WHERE ledgerhash = hex(hash)

  if no data found → null

  lh = decodeFromData(data)
  computedHash = sha256(xdr_serialize(lh))
  GUARD computedHash != hash
    → error "Wrong hash in ledger header database"
  → lh
```

### loadMaxLedgerSeq

```
loadMaxLedgerSeq(db):
  SELECT MAX(ledgerseq) FROM ledgerheaders
  if result is valid → result
  → 0
```

### loadBySequence

```
loadBySequence(db, session, seq):
  SELECT data FROM ledgerheaders
    WHERE ledgerseq = seq

  if no data found → null

  lh = decodeFromData(data)
  GUARD lh.ledgerSeq != seq
    → error "Wrong sequence number"
  → lh
```

### deleteOldEntries

```
deleteOldEntries(session, ledgerSeq, count):
  → deleteOldEntriesHelper(
      session, ledgerSeq, count,
      "ledgerheaders", "ledgerseq")
```

**Calls**: [DatabaseUtils::deleteOldEntriesHelper](../../database/DatabaseUtils.pc.md#deleteOldEntriesHelper)

### copyToStream

```
copyToStream(session, ledgerSeq, ledgerCount,
             checkpointBuilder):
  begin = ledgerSeq
  end = ledgerSeq + ledgerCount
  ASSERT: begin <= end

  SELECT data FROM ledgerheaders
    WHERE ledgerseq >= begin AND < end
    ORDER BY ledgerseq ASC

  n = 0
  for each row:
    lhe.header = decodeFromData(row.data)
    lhe.hash = sha256(xdr_serialize(lhe.header))
    checkpointBuilder.appendLedgerHeader(
      lhe.header, skipStartupCheck=true)
    n += 1
  → n
```

**Calls**: [CheckpointBuilder::appendLedgerHeader](../../history/CheckpointBuilder.pc.md#appendLedgerHeader)

### dropAll

```
dropAll(db):
  DROP TABLE IF EXISTS ledgerheaders
  CREATE TABLE ledgerheaders (
    ledgerhash      CHAR(64) PRIMARY KEY,
    prevhash        CHAR(64) NOT NULL,
    bucketlisthash  CHAR(64) NOT NULL,
    ledgerseq       INT UNIQUE CHECK (>= 0),
    closetime       BIGINT NOT NULL CHECK (>= 0),
    data            TEXT NOT NULL
  )
  CREATE INDEX ledgersbyseq
    ON ledgerheaders (ledgerseq)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 200    | 80         |
| Functions     | 9      | 9          |
