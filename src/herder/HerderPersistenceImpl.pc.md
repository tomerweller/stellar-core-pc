## Pseudocode: stellar-core/src/herder/HerderPersistenceImpl.cpp

Persists SCP history (envelopes, quorum sets, quorum info) to the
database and provides retrieval/cleanup functions for SCP history
streaming.

### HerderPersistence::create

```
create(app):
  → new HerderPersistenceImpl(app)
```

### saveSCPHistory

```
saveSCPHistory(seq, envs, qmap):
  ASSERT: running on main thread
  GUARD envs is empty → return

  usedQSets = empty map<Hash, QuorumSetPtr>
  begin database transaction

  --- Phase 1: Delete old entries ---
  DELETE FROM scphistory WHERE ledgerseq = seq

  --- Phase 2: Insert SCP envelopes ---
  for each envelope in envs:
    qHash = getCompanionQuorumSetHash(
      envelope.statement)
        REF: Slot::getCompanionQuorumSetHashFromStatement
    usedQSets[qHash] = herder.getQSet(qHash)
    collect (nodeID, seq, base64(envelope))

  multi-row INSERT INTO scphistory
    (nodeid, ledgerseq, envelope)
  GUARD affected_rows != envs.size
      → error "Could not update data in SQL"

  --- Phase 3: Save quorum info ---
  for each (nodeID, nodeInfo) in qmap:
    if nodeInfo.mQuorumSet is null:
      continue
    qSetH = sha256(nodeInfo.mQuorumSet)
    usedQSets[qSetH] = nodeInfo.mQuorumSet

    try UPDATE quoruminfo SET qsethash
      WHERE nodeid = nodeID
    if affected_rows != 1:
      INSERT INTO quoruminfo (nodeid, qsethash)
      GUARD affected_rows != 1
          → error "Could not update data in SQL"

  --- Phase 4: Save quorum sets ---
  for each (hash, qset) in usedQSets:
    SELECT lastledgerseq FROM scpquorums
      WHERE qsethash = hash
    if found:
      if lastSeenSeq >= seq:
        continue
      UPDATE scpquorums SET lastledgerseq = seq
        WHERE qsethash = hash
      GUARD affected_rows != 1
          → error "Could not update data in SQL"
    else:
      INSERT INTO scpquorums
        (qsethash, lastledgerseq, qset)
      GUARD affected_rows != 1
          → error "Could not update data in SQL"

  commit transaction
```

### copySCPHistoryToStream

"Subtle: changing these queries may cause conflicts
 with main thread"

```
copySCPHistoryToStream(sess, ledgerSeq,
    ledgerCount, scpHistory):
  begin = ledgerSeq
  end = ledgerSeq + ledgerCount
  n = 0
  qSets = empty map<Hash, SCPQuorumSet>

  for curLedgerSeq in [begin, end):
    missingQSets = empty set
    hEntry = new SCPHistoryEntry(v=0)
    hEntry.ledgerMessages.ledgerSeq = curLedgerSeq

    --- Fetch SCP envelopes ---
    SELECT envelope FROM scphistory
      WHERE ledgerseq = curLedgerSeq
      ORDER BY nodeid
    for each row:
      env = deserialize(base64Decode(envelope))
      qSetHash = getCompanionQuorumSetHash(
        env.statement)
          REF: Slot::getCompanionQuorumSetHashFromStatement
      if qSetHash not in qSets:
        add qSetHash to missingQSets
      n += 1

    --- Fetch missing quorum sets ---
    for each q in missingQSets:
      qset = getQuorumSet(sess, q)
      GUARD qset is null
          → error "corrupt database state"
      add qset to hEntry.quorumSets

    if envelopes not empty:
      write hEntry to scpHistory stream

  → n
```

**Calls**: [getQuorumSet](#getquorumset)

### getNodeQuorumSet

```
getNodeQuorumSet(sess, nodeID):
  SELECT qsethash FROM quoruminfo
    WHERE nodeid = strKey(nodeID)
  if found:
    → hexToBin256(qsethash)
  → null
```

### getQuorumSet

```
getQuorumSet(sess, qSetHash):
  SELECT qset FROM scpquorums
    WHERE qsethash = hex(qSetHash)
  if found:
    → deserialize(base64Decode(qset))
  → null
```

### dropAll

```
dropAll(db):
  DROP TABLE IF EXISTS scphistory
  DROP TABLE IF EXISTS scpquorums

  CREATE TABLE scphistory (
    nodeid    CHAR(56) NOT NULL,
    ledgerseq INT NOT NULL CHECK (>= 0),
    envelope  TEXT NOT NULL
  )
  CREATE INDEX scpenvsbyseq ON scphistory(ledgerseq)

  CREATE TABLE scpquorums (
    qsethash      CHAR(64) NOT NULL PRIMARY KEY,
    lastledgerseq INT NOT NULL CHECK (>= 0),
    qset          TEXT NOT NULL
  )
  CREATE INDEX scpquorumsbyseq
    ON scpquorums(lastledgerseq)

  DROP TABLE IF EXISTS quoruminfo
  CREATE TABLE quoruminfo (
    nodeid   CHAR(56) NOT NULL PRIMARY KEY,
    qsethash CHAR(64) NOT NULL
  )
```

### deleteOldEntries

```
deleteOldEntries(sess, ledgerSeq, count):
  deleteOldEntriesHelper(sess, ledgerSeq,
    count, "scphistory", "ledgerseq")
  deleteOldEntriesHelper(sess, ledgerSeq,
    count, "scpquorums", "lastledgerseq")
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 380    | 110        |
| Functions     | 7      | 7          |
