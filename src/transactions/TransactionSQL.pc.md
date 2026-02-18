## Pseudocode: stellar-core/src/transactions/TransactionSQL.cpp

Database-backed serialization of transaction sets, results,
and meta into checkpoint files. Includes a custom XDR
unpacker that reconstructs generalized tx sets by replacing
hash stubs with actual transaction envelopes.

### Helper: GeneralizedTxSetUnpacker

NOTE: Custom XDR un-marshaller that reads a trimmed
generalized tx set buffer. When it encounters a
`TransactionEnvelope` field, it reads a hash instead
and looks up the actual envelope from a provided map.

```
on deserialize(TransactionEnvelope):
  read hash from buffer
  GUARD hash not found in txs map
    → error "Could not find transaction
      corresponding to hash"
  tx = txs[hash].getEnvelope()

on deserialize(integer/bytes/class):
  standard XDR deserialization
```

### Helper: readEncodedTxSets

```
ASSERT: begin ≤ end

query = "SELECT ledgerseq, txset
         FROM txsethistory
         WHERE ledgerseq >= begin
         AND ledgerseq < end
         ORDER BY ledgerseq ASC"

result = []
for each row:
  decode base64 txset → raw bytes
  result.push((ledgerSeq, rawBytes))
→ result
```

### Helper: writeNonGeneralizedTxSetToStream

```
lh = loadLedgerHeaderBySequence(ledgerSeq)
GUARD lh not found
  → error "Could not find ledger"

txSet = TxSetXDRFrame.makeFromHistoryTransactions(
  lh.previousLedgerHash, txs)

hist.ledgerSeq = ledgerSeq
txSet.toXDR(hist.txSet)
checkpointBuilder.appendTransactionSet(
  ledgerSeq, hist, results.txResultSet,
  skipStartupCheck=true)
```

**Calls**: [loadBySequence](../ledger/LedgerHeaderUtils.pc.md#loadBySequence), [makeFromHistoryTransactions](../herder/TxSetFrame.pc.md#makeFromHistoryTransactions)

### Helper: checkEncodedGeneralizedTxSetIsEmpty

```
unpacker = GeneralizedTxSetUnpacker(
  encodedTxSet, emptyTxMap)
deserialize GeneralizedTransactionSet via unpacker
NOTE: unpacker throws if any tx envelope is
encountered, so this only succeeds for empty sets.
```

### Helper: writeGeneralizedTxSetToStream

```
txByHash = {}
for each tx in txs:
  txByHash[tx.getFullHash()] = tx

unpacker = GeneralizedTxSetUnpacker(
  encodedTxSet, txByHash)

hist.ledgerSeq = ledgerSeq
hist.ext.v(1)
deserialize hist.ext.generalizedTxSet via unpacker

checkpointBuilder.appendTransactionSet(
  ledgerSeq, hist, results.txResultSet,
  skipStartupCheck=true)
```

### Helper: writeTxSetToStream

```
"encodedTxSets may only contain generalized tx sets.
 Starting with the first generalized tx set, all the
 tx sets will be considered generalized."

if encodedTxSets is empty
   OR ledgerSeq < encodedTxSets.first.ledgerSeq:
  writeNonGeneralizedTxSetToStream(
    db, sess, ledgerSeq, txs, results,
    checkpointBuilder)
else:
  "Currently there can be gaps when there are
   no transactions in the set"
  while encodedTxSetIt != end
        AND ledgerSeq != encodedTxSetIt.ledgerSeq:
    checkEncodedGeneralizedTxSetIsEmpty(
      encodedTxSetIt.data)
    advance encodedTxSetIt

  GUARD encodedTxSetIt == end
    → error "Could not find tx set
      corresponding to the ledger"

  writeGeneralizedTxSetToStream(
    ledgerSeq, encodedTxSetIt.data, txs,
    results, checkpointBuilder)
  advance encodedTxSetIt
```

**Calls**: [writeNonGeneralizedTxSetToStream](#writeNonGeneralizedTxSetToStream), [checkEncodedGeneralizedTxSetIsEmpty](#checkEncodedGeneralizedTxSetIsEmpty), [writeGeneralizedTxSetToStream](#writeGeneralizedTxSetToStream)

---

### populateCheckpointFilesFromDB

```
encodedTxSets = readEncodedTxSets(
  app, sess, ledgerSeq, ledgerCount)
encodedTxSetIt = encodedTxSets.begin()

ASSERT: begin ≤ end

query = "SELECT ledgerseq, txbody, txresult
         FROM txhistory
         WHERE ledgerseq >= begin
         AND ledgerseq < end
         ORDER BY ledgerseq ASC, txindex ASC"

lh = loadLedgerHeaderBySequence(ledgerSeq)
GUARD lh not found
  → error "Could not find ledger"

txs = []
results.ledgerSeq = first curLedgerSeq
lastLedgerSeq = curLedgerSeq
n = 0

for each row (curLedgerSeq, txBody, txResult):
  if curLedgerSeq != lastLedgerSeq:
    writeTxSetToStream(db, sess, lastLedgerSeq,
      encodedTxSets, encodedTxSetIt,
      txs, results, checkpointBuilder)
    txs.clear()
    results.ledgerSeq = curLedgerSeq
    results.txResultSet.results.clear()
    lastLedgerSeq = curLedgerSeq

  body = decode_b64(txBody)
  result = decode_b64(txResult)

  tx = deserialize TransactionEnvelope from body
  txFrame = makeTransactionFromWire(networkID, tx)
  txs.push(txFrame)

  p = deserialize TransactionResultPair from result
  results.txResultSet.results.push(p)

  GUARD p.transactionHash != txFrame.contentsHash
    → error "transaction mismatch"

  n += 1

if n != 0:
  writeTxSetToStream(db, sess, lastLedgerSeq,
    encodedTxSets, encodedTxSetIt,
    txs, results, checkpointBuilder)

→ n
```

**Calls**: [readEncodedTxSets](#readEncodedTxSets), [writeTxSetToStream](#writeTxSetToStream), [makeTransactionFromWire](TransactionFrameBase.pc.md#makeTransactionFromWire)

### dropSupportTransactionFeeHistory

```
ASSERT: thread is main
DROP TABLE IF EXISTS txfeehistory
```

### dropSupportTxSetHistory

```
ASSERT: thread is main
DROP TABLE IF EXISTS txsethistory
```

### dropSupportTxHistory

```
ASSERT: thread is main
DROP TABLE IF EXISTS txhistory
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 250    | 125        |
| Functions     | 10     | 10         |

NOTE: The `GeneralizedTxSetUnpacker` class is counted
as one logical unit. Its internal helper methods
(`check`, `getBytes`) are omitted as mechanical.
