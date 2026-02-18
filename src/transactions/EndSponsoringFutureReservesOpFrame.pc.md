## Pseudocode: stellar-core/src/transactions/EndSponsoringFutureReservesOpFrame.cpp

### isOpSupported

```
→ version ≥ 14
```

### doCheckValid

```
→ true (no validation)
```

### doApply

```
sponsorship = loadSponsorship(sourceID)
GUARD !sponsorship            → NOT_SPONSORED

sponsoringID = sponsorship.sponsoringID
counter = loadSponsorshipCounter(sponsoringID)
ASSERT: counter exists

ASSERT: counter.numSponsoring > 0
MUTATE counter numSponsoring -= 1
if counter.numSponsoring == 0:
  erase counter

erase sponsorship
→ SUCCESS
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~40 | ~15 |
| Functions | 3 | 3 |
