## Pseudocode: stellar-core/src/scp/QuorumSetUtils.cpp

Quorum set validation, normalization, and canonical
ordering utilities.

CONST MAXIMUM_QUORUM_NESTING_LEVEL = 4

### isQuorumSetSane

```
function isQuorumSetSane(qSet, extraChecks,
    out errString):
  checker = QuorumSetSanityChecker(
    qSet, extraChecks, errString)
  → checker.isSane
```

### Helper: QuorumSetSanityChecker::checkSanity

```
function checkSanity(qSet, depth, out errString):
  GUARD depth > MAXIMUM_QUORUM_NESTING_LEVEL
    → false, "Maximum quorum nesting level exceeded"

  GUARD qSet.threshold < 1
    → false, "Threshold must be greater than 0"

  totEntries = validators.size + innerSets.size
  vBlockingSize = totEntries - threshold + 1
  mCount += validators.size

  GUARD threshold > totEntries
    → false, "Threshold exceeds total number of
              entries"

  if extraChecks and threshold < vBlockingSize:
    → false, "Threshold is lower than the
              v-blocking size (< 51%)"

  for each validator in qSet.validators:
    if validator already in mKnownNodes:
      → false, "Duplicate node found in quorum
                configuration"
    add validator to mKnownNodes

  for each innerSet in qSet.innerSets:
    if not checkSanity(innerSet, depth + 1):
      → false

  → true
```

Constructor performs checkSanity then validates:
```
"Total number of nodes in a quorum must be
 within 1 and 1000"
if mCount < 1 or mCount > 1000:
  mIsSane = false
```

### normalizeQSet

```
function normalizeQSet(qSet, idToRemove):
  normalizeQSetSimplify(qSet, idToRemove)
  normalizeQuorumSetReorder(qSet)
```

### Helper: normalizeQSetSimplify

"removes nodeID, simplifies singleton inner sets
 into outer set, simplifies singleton innersets"

```
function normalizeQSetSimplify(qSet, idToRemove):
  if idToRemove is not null:
    remove all validators == idToRemove
    threshold -= number_removed

  for each innerSet in qSet.innerSets:
    normalizeQSetSimplify(innerSet, idToRemove)

    "merge singleton inner sets into validator list"
    if innerSet.threshold == 1
       and innerSet.validators.size == 1
       and innerSet.innerSets.size == 0:
      move innerSet's validator into qSet.validators
      erase innerSet

  "simplify quorum set if needed"
  if threshold == 1
     and validators.size == 0
     and innerSets.size == 1:
    qSet = innerSets[last]
```

### Helper: normalizeQuorumSetReorder

"helper function that reorders validators and
 inner sets in a standard way"

```
function normalizeQuorumSetReorder(qset):
  sort qset.validators
  for each inner in qset.innerSets:
    normalizeQuorumSetReorder(inner)
  "now, we can reorder the inner sets"
  sort qset.innerSets by qSetCompareInt
```

### Helper: qSetCompareInt

"returns -1 if l < r ; 0 if l == r ; 1 if l > r"
"looking at, in order: validators, innerSets,
 threshold"

```
function qSetCompareInt(l, r):
  res = lexCompare(l.validators, r.validators,
    by NodeID ordering)
  if res != 0: → res

  res = lexCompare(l.innerSets, r.innerSets,
    by qSetCompareInt)    // recursive
  if res != 0: → res

  → compare(l.threshold, r.threshold)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 245    | 84         |
| Functions     | 7      | 7          |
