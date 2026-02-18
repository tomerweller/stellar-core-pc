## Pseudocode: stellar-core/src/transactions/InflationOpFrame.cpp

Implements the Inflation operation which distributes newly minted XLM plus accumulated fees to top vote-getting accounts, proportional to their votes. Disabled starting protocol v12.

CONST INFLATION_FREQUENCY = 604800      // 7 days in seconds
CONST INFLATION_RATE_TRILLIONTHS = 190721000  // ~1% per year
CONST TRILLION = 1000000000000
CONST INFLATION_WIN_MIN_PERCENT = 500000000   // 0.05%
CONST INFLATION_NUM_WINNERS = 2000
CONST INFLATION_START_TIME = 1404172800  // 1-Jul-2014 unix epoch

### isOpSupported

```
isOpSupported(header):
  -> protocolVersion < 12
```

### doApply

```
doApply(app, ltx, res, opMeta):
  closeTime = header.scpValue.closeTime
  seq = header.inflationSeq

  inflationTime = INFLATION_START_TIME +
    seq * INFLATION_FREQUENCY
  GUARD closeTime < inflationTime
    -> INFLATION_NOT_TIME

  "1. tally votes based on inflationDest
   2. take top accounts with >= 0.05% of vote
   3. if no accounts over threshold, extra goes
      back to inflation pool"

  totalVotes = header.totalCoins
  minBalance = totalVotes * INFLATION_WIN_MIN_PERCENT
               / TRILLION  (round down)

  winners = queryInflationWinners(
    INFLATION_NUM_WINNERS, minBalance)

  inflationAmount = header.totalCoins *
    INFLATION_RATE_TRILLIONTHS / TRILLION
    (round down)
  amountToDole = inflationAmount + header.feePool

  MUTATE header feePool = 0
  MUTATE header inflationSeq += 1

  leftAfterDole = amountToDole

  for each winner in winners:
    toDole = amountToDole * winner.votes
             / totalVotes  (round down)
    if toDole == 0: continue

    @version(>=10):
      winnerAcct = loadWithoutRecord(winner.accountID)
      if winnerAcct:
        toDole = min(getMaxAmountReceive(winnerAcct),
                     toDole)
        if toDole == 0: continue

    winnerAcct = loadAccount(winner.accountID)
    if winnerAcct:
      leftAfterDole -= toDole
      @version(<8):
        MUTATE header totalCoins += toDole
      MUTATE winnerAcct balance += toDole
      record payout(winner.accountID, toDole)

  "put back in fee pool as unclaimed funds"
  MUTATE header feePool += leftAfterDole

  @version(>=8):
    MUTATE header totalCoins += inflationAmount

  for each payout in payouts:
    emit mint event(native, payout.destination,
                    payout.amount)

  -> INFLATION_SUCCESS
```

**Calls**: [newMintEvent](EventManager.pc.md#newmintevent)

### doCheckValid

```
doCheckValid(ledgerVersion, res):
  -> true
```

### getThresholdLevel

```
getThresholdLevel():
  -> LOW
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~100   | ~65        |
| Functions     | 5      | 5          |
