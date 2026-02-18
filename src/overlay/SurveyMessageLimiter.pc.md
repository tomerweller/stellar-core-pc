## Pseudocode: stellar-core/src/overlay/SurveyMessageLimiter.cpp

Rate-limits survey messages by tracking requests and
responses in a ledger → surveyor → surveyed nested map.
Enforces per-surveyor request limits and rejects duplicate
or expired messages.

### constructor

```
SurveyMessageLimiter(app, numLedgersBeforeIgnore,
                     maxRequestLimit):
  mNumLedgersBeforeIgnore = numLedgersBeforeIgnore
  mMaxRequestLimit = maxRequestLimit
  mApp = app
```

### addAndValidateRequest

```
addAndValidateRequest(request, onSuccessValidation):
  GUARD request.commandType
       != TIME_SLICED_SURVEY_TOPOLOGY    → false

  GUARD not surveyLedgerNumValid(
    request.ledgerNum)                   → false

  ledgerEntry = mRecordMap.find(request.ledgerNum)

  if ledgerEntry not found:
    GUARD not onSuccessValidation()      → false
    surveyorMap = {
      request.surveyorPeerID: {
        request.surveyedPeerID: false
      }
    }
    mRecordMap[request.ledgerNum] = surveyorMap
    → true

  surveyorIsSelf =
    request.surveyorPeerID == config.NODE_SEED.pubKey

  surveyorEntry = ledgerEntry.find(
    request.surveyorPeerID)

  if surveyorEntry not found:
    "The number of unique surveyors is at limit, toss"
    "Allow self even if surveyor map is at capacity"
    GUARD not surveyorIsSelf
      and surveyorMap.size >= mMaxRequestLimit
                                         → false
    GUARD not onSuccessValidation()      → false
    surveyedMap = {request.surveyedPeerID: false}
    surveyorMap[request.surveyorPeerID] = surveyedMap
    → true

  surveyedMap = surveyorEntry.value

  "limit by number of requests for this surveyor"
  "# of requests == # of surveyed nodes"
  GUARD not surveyorIsSelf
    and surveyedMap.size >= mMaxRequestLimit
                                         → false

  surveyedEntry = surveyedMap.find(
    request.surveyedPeerID)

  if surveyedEntry not found:
    GUARD not onSuccessValidation()      → false
    surveyedMap[request.surveyedPeerID] = false
    → true

  "request was already seen"
  → false
```

**Calls**: `surveyLedgerNumValid`

### recordAndValidateResponse

```
recordAndValidateResponse(response,
                          onSuccessValidation):
  GUARD not surveyLedgerNumValid(
    response.ledgerNum)                  → false

  ledgerEntry = mRecordMap.find(response.ledgerNum)
  GUARD ledgerEntry not found
    "request not seen, toss"             → false

  surveyorEntry = ledgerEntry.find(
    response.surveyorPeerID)
  GUARD surveyorEntry not found
    "request not seen, toss"             → false

  surveyedEntry = surveyorEntry.find(
    response.surveyedPeerID)
  GUARD surveyedEntry not found
    "request not seen, toss"             → false

  GUARD surveyedEntry.value == true
    "response was already seen, toss"    → false

  GUARD not onSuccessValidation()        → false

  "mark response as seen"
  MUTATE surveyedEntry.value = true
  → true
```

**Calls**: `surveyLedgerNumValid`

### validateStartSurveyCollecting

```
validateStartSurveyCollecting(startSurvey,
    surveyDataManager, onSuccessValidation):
  GUARD not surveyLedgerNumValid(
    startSurvey.ledgerNum)
    "Request too old (or otherwise invalid)"
                                         → false

  GUARD surveyDataManager.surveyIsActive()
    "A survey already active, toss.
     Only one survey may be active at a time."
                                         → false
                  REF: SurveyDataManager::surveyIsActive

  GUARD not onSuccessValidation()        → false
  → true
```

### validateStopSurveyCollecting

```
validateStopSurveyCollecting(stopSurvey,
                             onSuccessValidation):
  GUARD not surveyLedgerNumValid(
    stopSurvey.ledgerNum)
    "Request too old (or otherwise invalid)"
                                         → false

  GUARD not onSuccessValidation()        → false
  → true
```

### surveyLedgerNumValid

```
surveyLedgerNumValid(ledgerNum):
  localLedgerNum =
    herder.trackingConsensusLedgerIndex()
                  REF: Herder::trackingConsensusLedgerIndex

  → ledgerNum + mNumLedgersBeforeIgnore
      >= localLedgerNum
    AND ledgerNum
      <= localLedgerNum
         + max(mNumLedgersBeforeIgnore, 1)
```

NOTE: Accepts ledgers within a symmetric window around
the current tracking ledger.

### clearOldLedgers

```
clearOldLedgers(lastClosedLedgerSeq):
  "clean up saved requests"
  for each (ledger, _) in mRecordMap (ordered):
    if ledger + mNumLedgersBeforeIgnore
        < lastClosedLedgerSeq:
      erase this entry
    else:
      break
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 170    | 96         |
| Functions     | 7      | 7          |
