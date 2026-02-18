## Pseudocode: stellar-core/src/transactions/BeginSponsoringFutureReservesOpFrame.cpp

### isOpSupported

```
→ version ≥ 14
```

### doCheckValid

```
GUARD sponsoredID == sourceID    → MALFORMED
```

### doApply

```
GUARD loadSponsorship(sponsoredID) exists
                          → ALREADY_SPONSORED
GUARD loadSponsorship(sourceID) exists
                          → RECURSIVE
GUARD loadSponsorshipCounter(sponsoredID) exists
                          → RECURSIVE

createSponsorship(sponsoredID, sourceID)

counter = loadSponsorshipCounter(sourceID)
if counter exists:
  MUTATE counter numSponsoring += 1
else:
  createSponsorshipCounter(sourceID, numSponsoring=1)

→ SUCCESS
```

**Calls**: [createSponsorship](#helper-createsponsorship) | [createSponsorshipCounter](#helper-createsponsorshipcounter)

### Helper: createSponsorship

```
entry = new SPONSORSHIP
entry.sponsoredID = sponsoredID
entry.sponsoringID = sourceID
create(entry)
```

### Helper: createSponsorshipCounter

```
entry = new SPONSORSHIP_COUNTER
entry.sponsoringID = sourceID
entry.numSponsoring = 1
create(entry)
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~70 | ~30 |
| Functions | 5 | 4 |
