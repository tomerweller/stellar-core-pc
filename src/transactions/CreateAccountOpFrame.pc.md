## Pseudocode: stellar-core/src/transactions/CreateAccountOpFrame.cpp

### doCheckValid

```
@version(≥14):
  minStartingBalance = 0
@version(<14):
  minStartingBalance = 1

GUARD startingBalance < minStartingBalance
                              → MALFORMED
GUARD destination == sourceID → MALFORMED
```

### doApply

```
GUARD loadAccount(destination) exists
                              → ALREADY_EXIST

@version(<14):
  → doApplyBeforeV14()
@version(≥14):
  → doApplyFromV14()
```

**Calls**: [doApplyBeforeV14](#doapplybeforev14) | [doApplyFromV14](#doapplyfromv14)

### doApplyBeforeV14

```
GUARD startingBalance < getMinBalance(0 subentries)
                              → LOW_RESERVE

@version(≥8):
  doesAccountExist = true
@version(<8):
  doesAccountExist = loadAccount(sourceID) exists

sourceAccount = loadSourceAccount()
GUARD getAvailableBalance(sourceAccount)
  < startingBalance           → UNDERFUNDED

ASSERT: doesAccountExist

ok = addBalance(sourceAccount, -startingBalance)
ASSERT: ok

newAccount = new ACCOUNT
  thresholds[0] = 1
  accountID = destination
  seqNum = getStartingSequenceNumber(header)
  balance = startingBalance
create(newAccount)

→ SUCCESS
```

### doApplyFromV14

```
newAccount = new ACCOUNT
  thresholds[0] = 1
  accountID = destination
  seqNum = getStartingSequenceNumber(header)
  balance = startingBalance

switch createEntryWithPossibleSponsorship(
  newAccount, empty):
    SUCCESS     → continue
    LOW_RESERVE → CREATE_ACCOUNT_LOW_RESERVE
    TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
    TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING

sourceAccount = loadAccount(sourceID)
GUARD getAvailableBalance(sourceAccount)
  < startingBalance           → UNDERFUNDED

ok = addBalance(sourceAccount, -startingBalance)
ASSERT: ok

create(newAccount)
→ SUCCESS
```

**Calls**: [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~130 | ~55 |
| Functions | 4 | 4 |
