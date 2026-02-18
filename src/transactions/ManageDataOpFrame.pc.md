## Pseudocode: stellar-core/src/transactions/ManageDataOpFrame.cpp

Implements the MANAGE_DATA operation: create, update, or delete a named
data entry attached to the source account.

### doCheckValid

```
@version(<2):
  GUARD always                → NOT_SUPPORTED_YET

GUARD dataName.size < 1
  OR dataName is not valid string
                              → INVALID_NAME
```

### doApply

```
GUARD ledgerVersion == 3
  → error "MANAGE_DATA not supported on v3"

data = loadData(sourceID, dataName)

if dataValue is present:
  if data does not exist:
    "create a new data entry"
    newData = new DATA
      accountID = sourceID
      dataName  = op.dataName
      dataValue = op.dataValue

    sourceAccount = loadSourceAccount()
    switch createEntryWithPossibleSponsorship(
      newData, sourceAccount):
        SUCCESS             → continue
        LOW_RESERVE         → LOW_RESERVE
        TOO_MANY_SUBENTRIES → opTOO_MANY_SUBENTRIES
        TOO_MANY_SPONSORING → opTOO_MANY_SPONSORING
        TOO_MANY_SPONSORED  → error (impossible)

    create(newData)
  else:
    "modify an existing entry"
    MUTATE data dataValue = op.dataValue

else:
  "delete an existing piece of data"
  GUARD data does not exist   → NAME_NOT_FOUND

  sourceAccount = loadSourceAccount()
  removeEntryWithPossibleSponsorship(
    data, sourceAccount)
  erase(data)

→ SUCCESS
```

**Calls**: [createEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#createentrywithpossiblesponsorship) | [removeEntryWithPossibleSponsorship](SponsorshipUtils.pc.md#removeentrywithpossiblesponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~40 |
| Functions | 3 | 2 |
