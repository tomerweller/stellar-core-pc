## Pseudocode: stellar-core/src/scp/SCPDriver.cpp

Base SCP driver: hashing helpers, node weight
computation, and envelope/value wrappers.

CONST hash_N = 1  // neighborhood check hash prefix
CONST hash_P = 2  // priority check hash prefix
CONST hash_K = 3  // value hash prefix

### Helper: computeWeight

```
function computeWeight(m, total, threshold):
  ASSERT: threshold <= total
  "Since threshold <= total, calculating
   res=m*threshold/total will always produce
   res <= m"
  res = bigDivideUnsigned(
    m, threshold, total, ROUND_UP)
  ASSERT: no overflow
  → res
```

### WrappedValuePtrComparator::operator()

```
function compare(l, r):
  ASSERT: l and r are non-null
  → l.value < r.value
```

### wrapEnvelope

```
function wrapEnvelope(envelope):
  → new SCPEnvelopeWrapper(envelope)
```

### wrapValue

```
function wrapValue(value):
  → new ValueWrapper(value)
```

### getValueString

```
function getValueString(v):
  valueHash = hash(xdr_serialize(v))
  → hexAbbrev(valueHash)
```

### toStrKey

```
function toStrKey(pk, fullKey):
  → fullKey ? toFullStrKey(pk)
            : toShortString(pk)
```

### hashHelper

```
function hashHelper(slotIndex, prev, extraFn):
  vals = [
    xdr_serialize(slotIndex),
    xdr_serialize(prev)
  ]
  extraFn(vals)    // append extra opaque data
  t = hash(vals)
  res = first 8 bytes of t as uint64
  → res
```

### computeHashNode

```
function computeHashNode(slotIndex, prev,
    isPriority, roundNumber, nodeID):
  → hashHelper(slotIndex, prev, extra →
      append xdr(isPriority ? hash_P : hash_N)
      append xdr(roundNumber)
      append xdr(nodeID))
```

### computeValueHash

```
function computeValueHash(slotIndex, prev,
    roundNumber, value):
  → hashHelper(slotIndex, prev, extra →
      append xdr(hash_K)
      append xdr(roundNumber)
      append xdr(value))
```

### getNodeWeight

"if a validator is repeated multiple times its
 weight is only the weight of the first occurrence"

```
function getNodeWeight(nodeID, qset, isLocalNode):
  if isLocalNode:
    "local node is in all quorum sets"
    → UINT64_MAX

  n = qset.threshold
  d = qset.innerSets.size + qset.validators.size

  for each validator in qset.validators:
    if validator == nodeID:
      → computeWeight(UINT64_MAX, d, n)

  for each innerSet in qset.innerSets:
    leafW = getNodeWeight(nodeID, innerSet,
      isLocalNode)             // recursive
    if leafW > 0:
      → computeWeight(leafW, d, n)

  → 0
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 150    | 72         |
| Functions     | 10     | 10         |
