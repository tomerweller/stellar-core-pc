## Pseudocode: stellar-core/src/transactions/MergeOpFrame.cpp

Implements the ACCOUNT_MERGE operation: deletes the source account and
transfers its entire XLM balance to a destination account.

### getThresholdLevel

```
→ HIGH
```

### doCheckValid

```
"makes sure not merging into self"
GUARD sourceID == destination → MALFORMED
```

### isSeqnumTooFar

```
"don't allow merge if recreating account
 would cause it to jump backwards"
maxSeq = getStartingSequenceNumber(header)

@version(≥19):
  entry = loadMaxSeqNumToApply(sourceID)
  if entry exists AND entry.maxSeqNum ≥ maxSeq:
    → true

→ sourceAccount.seqNum ≥ maxSeq
```

### doApply

```
@version(<16):
  → doApplyBeforeV16()
@version(≥16):
  → doApplyFromV16()
```

**Calls**: [doApplyBeforeV16](#doapplybeforev16) | [doApplyFromV16](#doapplyfromv16)

### doApplyBeforeV16

```
otherAccount = loadAccount(destination)
GUARD otherAccount not found  → NO_ACCOUNT

sourceBalance = 0

@version(≥5, <8):
  "merge could be called with a stale account"
  thisAccount = loadWithoutRecord(sourceID)
  GUARD thisAccount not found → NO_ACCOUNT
  @version(≥6):
    sourceBalance = thisAccount.balance

sourceAccountEntry = loadSourceAccount()

@version(<6):
  sourceBalance = sourceAccount.balance
@version(≥8):
  sourceBalance = sourceAccount.balance

GUARD isImmutableAuth(sourceAccountEntry)
                              → IMMUTABLE_SET

GUARD numSubEntries ≠ signers.size
                              → HAS_SUB_ENTRIES

@version(≥10):
  GUARD isSeqnumTooFar(sourceAccount)
                              → SEQNUM_TOO_FAR

@version(≥14):
  GUARD loadSponsorshipCounter(sourceID) exists
                              → IS_SPONSOR
  GUARD numSponsoring > 0     → IS_SPONSOR

  while signers not empty:
    removeSignerWithPossibleSponsorship(
      last signer, sourceAccountEntry)

"success path starts"
GUARD addBalance(otherAccount, sourceBalance)
  fails                       → DEST_FULL

removeEntryWithPossibleSponsorship(
  sourceAccountEntry, sourceAccountEntry)
erase(sourceAccountEntry)

→ SUCCESS (sourceAccountBalance = sourceBalance)
```

**Calls**: [isSeqnumTooFar](#isseqnumtoofar) | [removeSignerWithPossibleSponsorship](SponsorshipUtils.pc.md#removesignerwithpossiblesponsorship) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

### doApplyFromV16

```
GUARD loadAccount(destination) not found
                              → NO_ACCOUNT

sourceAccountEntry = loadSourceAccount()

GUARD isImmutableAuth(sourceAccountEntry)
                              → IMMUTABLE_SET

GUARD numSubEntries ≠ signers.size
                              → HAS_SUB_ENTRIES

GUARD isSeqnumTooFar(sourceAccount)
                              → SEQNUM_TOO_FAR

GUARD loadSponsorshipCounter(sourceID) exists
                              → IS_SPONSOR

GUARD numSponsoring > 0       → IS_SPONSOR

while signers not empty:
  removeSignerWithPossibleSponsorship(
    last signer, sourceAccountEntry)

"success path starts"
sourceBalance = sourceAccount.balance
otherAccount = loadAccount(destination)
GUARD addBalance(otherAccount, sourceBalance)
  fails                       → DEST_FULL

removeEntryWithPossibleSponsorship(
  sourceAccountEntry, sourceAccountEntry)
erase(sourceAccountEntry)

→ SUCCESS (sourceAccountBalance = sourceBalance)
```

**Calls**: [isSeqnumTooFar](#isseqnumtoofar) | [removeSignerWithPossibleSponsorship](SponsorshipUtils.pc.md#removesignerwithpossiblesponsorship) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~220 | ~75 |
| Functions | 6 | 6 |
