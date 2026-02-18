## Pseudocode: stellar-core/src/catchup/VerifyLedgerChainWork.cpp

Verifies a range of ledger headers by walking checkpoints
from highest to lowest, checking hash chains link correctly
and agree with trusted SCP hashes and local LCL state.

### verifyLedgerHistoryEntry

```
calculated = sha256(serialize(hhe.header))
GUARD calculated != hhe.hash
  → VERIFY_STATUS_ERR_BAD_HASH
→ VERIFY_STATUS_OK
```

### verifyLedgerHistoryLink

```
entryResult = verifyLedgerHistoryEntry(curr)
GUARD entryResult != VERIFY_STATUS_OK
  → entryResult
GUARD prev != curr.header.previousLedgerHash
  → VERIFY_STATUS_ERR_BAD_HASH
→ VERIFY_STATUS_OK
```

**Calls**: [verifyLedgerHistoryEntry](#verifyledgerhistoryentry)

### verifyLastLedgerInCheckpoint

```
"When max ledger in the checkpoint is reached,
 verify its hash against the numerically-greater
 checkpoint (that we should have an incoming
 hash-link from)."

ASSERT: ledger.header.ledgerSeq == verifiedAhead.first

trustedHash = verifiedAhead.second
if trustedHash is absent:
  "No trusted hash provided to verify against."
  → VERIFY_STATUS_OK
if ledger.hash != trustedHash:
  → VERIFY_STATUS_ERR_BAD_HASH
→ VERIFY_STATUS_OK
```

### Helper: trySetFuture

```
try:
  promise.set_value(value)
catch future_error:
  "If promise value has already been set, ignore
   exception from attempting to set it twice.
   This will happen if we're reset and re-run."
  GUARD error != promise_already_satisfied → rethrow
```

### VerifyLedgerChainWork (constructor)

```
store downloadDir, range, lastClosed,
  maxPrevVerified, trustedMaxLedger,
  fatalFailurePromise, outputStream

mCurrCheckpoint =
  if range.count == 0: 0
  else: checkpointContainingLedger(range.last())

mVerifiedMinLedgerPrevFuture =
  share(mVerifiedMinLedgerPrev.get_future())

"LCL should be at-or-after genesis and we should
 have a hash."
ASSERT: lastClosed.first >= GENESIS_LEDGER_SEQ
ASSERT: lastClosed.second is present
```

### onReset

```
mVerifiedAhead = (0, none)
mMaxVerifiedLedgerOfMinCheckpoint = {}
mVerifiedLedgers.clear()
mCurrCheckpoint =
  if range.count == 0: 0
  else: checkpointContainingLedger(range.last())
mChainDisagreesWithLocalState = none
mHasTrustedHash = false
```

### verifyHistoryOfSingleCheckpoint

"When verifying a checkpoint, we rely on the fact
that the next checkpoint has been verified (unless
there's 1 checkpoint). Once the end of the range is
reached, ensure that the chain agrees with trusted
hash passed in. If LCL is reached, verify that it
agrees with the chain."

```
open ledger history file for mCurrCheckpoint
beginCheckpoint = true
declare curr, first, prev

while stream has data:
  try:
    if not readOne(curr): break
  catch xdr_bad_message_size:
    → VERIFY_STATUS_ERR_BAD_LEDGER_VERSION

  --- Protocol version check ---
  if curr.header.ledgerVersion > config.MAX_VERSION:
    "local state does not agree with the archives"
    mChainDisagreesWithLocalState =
      VERIFY_STATUS_ERR_BAD_LEDGER_VERSION

  --- LCL agreement checks ---
  if curr.header.ledgerSeq == mLastClosed.first:
    if sha256(serialize(curr.header))
        != mLastClosed.second:
      mChainDisagreesWithLocalState =
        VERIFY_STATUS_ERR_BAD_HASH

  else if curr.header.ledgerSeq
      == mLastClosed.first + 1:
    lclResult = verifyLedgerHistoryLink(
      mLastClosed.second, curr)
    if lclResult != VERIFY_STATUS_OK:
      mChainDisagreesWithLocalState = lclResult

  --- Max-prev-verified agreement check ---
  if mMaxPrevVerified is present
      AND curr.header.ledgerSeq
          == mMaxPrevVerified.first
      AND curr.hash != mMaxPrevVerified.second:
    → VERIFY_STATUS_ERR_BAD_HASH

  --- First-in-checkpoint vs mid-checkpoint ---
  if beginCheckpoint:
    GUARD not isFirstLedgerInCheckpoint(
        curr.header.ledgerSeq)
      → VERIFY_STATUS_ERR_MISSING_ENTRIES

    "At the beginning of checkpoint, we can't
     verify the link with previous ledger, so
     at least verify that header content hashes
     to correct value"
    hashResult = verifyLedgerHistoryEntry(curr)
    GUARD hashResult != VERIFY_STATUS_OK
      → hashResult

    first = curr
    beginCheckpoint = false
  else:
    expectedSeq = prev.header.ledgerSeq + 1
    GUARD curr.header.ledgerSeq < expectedSeq
      → VERIFY_STATUS_ERR_UNDERSHOT
    GUARD curr.header.ledgerSeq > expectedSeq
      → VERIFY_STATUS_ERR_OVERSHOT

    linkResult = verifyLedgerHistoryLink(
      prev.hash, curr)
    GUARD linkResult != VERIFY_STATUS_OK
      → linkResult

  ledgersVerified()
  prev = curr

  if curr.header.ledgerSeq == range.last():
    break

--- End-of-file validation ---
GUARD curr.header.ledgerSeq != mCurrCheckpoint
    AND curr.header.ledgerSeq != range.last()
  → VERIFY_STATUS_ERR_MISSING_ENTRIES

--- Grab incoming hash-link ---
incoming = mVerifiedAhead

--- Write outgoing hash-link ---
"We now write back (to mVerifiedAhead) the outgoing
 hash-link and expected sequence number of the
 next-lowest ledger number before this checkpoint"
hash = first.header.previousLedgerHash
mVerifiedAhead = (first.header.ledgerSeq - 1, hash)

--- First-call vs subsequent-call trust source ---
if curr.header.ledgerSeq == range.last():
  "First call: highest checkpoint in range"
  ASSERT: incoming.first == 0
  ASSERT: incoming.second is absent
  ASSERT: mTrustedMaxLedger future is ready

  incoming = mTrustedMaxLedger.get()
  mHasTrustedHash = incoming.second is present
  ASSERT: incoming.first == curr.header.ledgerSeq
else:
  "Subsequent call: have saved incoming link"
  ASSERT: incoming.second is present
  ASSERT: incoming.first != 0

--- Verify last ledger against incoming link ---
verifyTrustedHash = verifyLastLedgerInCheckpoint(
  curr, incoming)
GUARD verifyTrustedHash != VERIFY_STATUS_OK:
  ASSERT: incoming.second is present
  → verifyTrustedHash

--- Min-checkpoint outgoing trust link ---
if mCurrCheckpoint == checkpointContainingLedger(
    range.first):
  outgoing = (first.header.ledgerSeq - 1,
              first.header.previousLedgerHash)
  trySetFuture(mVerifiedMinLedgerPrev, outgoing)

  "Also write the max ledger in this min-valued
   checkpoint, as it will be read by catchup as
   the ledger number for bucket-apply."
  mMaxVerifiedLedgerOfMinCheckpoint = curr

mVerifiedLedgers.append(
  (curr.header.ledgerSeq, curr.hash))
→ VERIFY_STATUS_OK
```

**Calls**: [verifyLedgerHistoryEntry](#verifyledgerhistoryentry), [verifyLedgerHistoryLink](#verifyledgerhistorylink), [verifyLastLedgerInCheckpoint](#verifylastledgerincheckpoint), [trySetFuture](#helper-trysetfuture), [ledgersVerified](../ledger/LedgerApplyManagerImpl.pc.md#ledgersverified)

### onSuccess

```
trySetFuture(mFatalFailurePromise,
  mChainDisagreesWithLocalState is present
  AND mHasTrustedHash)

if mOutputStream is present:
  for each (seq, hash) in mVerifiedLedgers:
    if mMaxPrevVerified is present
        AND mMaxPrevVerified.first == seq:
      "Skip writing the trusted hash to output"
      continue
    write to stream: [seq, "hash_hex"]
```

**Calls**: [trySetFuture](#helper-trysetfuture)

### onFailureRaise

```
trySetFuture(mFatalFailurePromise,
  mChainDisagreesWithLocalState is present
  AND mHasTrustedHash)
```

**Calls**: [trySetFuture](#helper-trysetfuture)

### onRun

```
GUARD range.count == 0
  → WORK_SUCCESS

GUARD mCurrCheckpoint < checkpointContainingLedger(
    range.first)
  → error "Verification undershot first ledger"

try:
  result = verifyHistoryOfSingleCheckpoint()
catch FileSystemException:
  ledgerChainsVerificationFailed()
  → WORK_FAILURE

--- Surface deferred local-state disagreement ---
"If we verified ledger chain against trusted SCP
 hash, but observed a failure related to local
 state (bad LCL, bad local ledger version, etc),
 then there is no point retrying catchup"
if result == VERIFY_STATUS_OK
    AND mCurrCheckpoint
        == checkpointContainingLedger(range.first):
  if mChainDisagreesWithLocalState is present:
    result = mChainDisagreesWithLocalState

--- Dispatch on result ---
case VERIFY_STATUS_OK:
  if mCurrCheckpoint
      == checkpointContainingLedger(range.first):
    → WORK_SUCCESS
  mCurrCheckpoint -= checkpointFrequency
  → WORK_RUNNING

case VERIFY_STATUS_ERR_BAD_LEDGER_VERSION:
  ledgerChainsVerificationFailed()
  → WORK_FAILURE

case VERIFY_STATUS_ERR_BAD_HASH:
  ledgerChainsVerificationFailed()
  → WORK_FAILURE

case VERIFY_STATUS_ERR_OVERSHOT:
  ledgerChainsVerificationFailed()
  → WORK_FAILURE

case VERIFY_STATUS_ERR_UNDERSHOT:
  ledgerChainsVerificationFailed()
  → WORK_FAILURE

default:
  ASSERT: false
```

**Calls**: [verifyHistoryOfSingleCheckpoint](#verifyhistoryofsinglecheckpoint), [ledgerChainsVerificationFailed](../ledger/LedgerApplyManagerImpl.pc.md#ledgerchainsverificationfailed)

### getStatus

```
if not done AND not aborting AND range.count != 0:
  progress = range.last() - mCurrCheckpoint
  → formatProgress("verifying checkpoint",
      range, progress)
→ BasicWork.getStatus()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~530   | ~220       |
| Functions     | 10     | 10         |
