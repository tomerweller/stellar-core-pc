## Pseudocode: stellar-core/src/util/TxResource.cpp

Multi-dimensional resource arithmetic for Soroban
transactions. Each Resource is a vector of int64 values
representing different resource dimensions (instructions,
read bytes, etc.).

### subtractNonNegative

```
ASSERT: lhs.size() == rhs.size()
result = copy of lhs
for each dimension i:
  if lhs[i] > rhs[i]:
    result[i] = lhs[i] - rhs[i]
  else:
    result[i] = 0
→ result
```

### anyLessThan

```
ASSERT: lhs.size() == rhs.size()
for each dimension i:
  if lhs[i] < rhs[i]:
    → true
→ false
```

### multiplyByDouble

"Throws if multiplication result overflows int64"

```
result = copy of res
for each dimension in result:
  temp = dimension * m
  ASSERT: temp >= 0.0
  ASSERT: temp representable as int64
  dimension = temp as int64
→ result
```

### saturatedMultiplyByDouble

"Saturating multiply: cap at int64::max if overflow"

```
result = copy of res
for each dimension in result:
  temp = dimension * m
  ASSERT: temp >= 0.0
  if temp representable as int64:
    dimension = temp as int64
  else:
    dimension = INT64_MAX
→ result
```

### bigDivideOrThrow (Resource)

```
result = copy of res
for each dimension in result:
  dimension = bigDivideOrThrow(
    dimension, B, C, rounding)
→ result
```

### operator== (Resource)

```
→ lhs.mResources == rhs.mResources
```

### operator+ (Resource)

```
result = copy of lhs
→ result += rhs
```

### operator- (Resource)

```
result = copy of lhs
→ result -= rhs
```

### operator<= (Resource)

"All dimensions less or equal"

```
ASSERT: lhs.size() == rhs.size()
for each dimension i:
  if lhs[i] > rhs[i]:
    → false
→ true
```

### anyGreater

```
ASSERT: lhs.size() == rhs.size()
for each dimension i:
  if lhs[i] > rhs[i]:
    → true
→ false
```

### operator> (Resource)

"All greater (negation of <=)"

```
→ not (lhs <= rhs)
```

### Resource::operator+=

```
ASSERT: canAdd(other)
for each dimension i:
  MUTATE mResources[i] += other[i]
→ self
```

### Resource::operator-=

```
ASSERT: sizes match
for each dimension i:
  ASSERT: mResources[i] >= other[i]
  MUTATE mResources[i] -= other[i]
→ self
```

### limitTo

```
ASSERT: curr.size() == limit.size()
limited = zero vector of same size
for each dimension i:
  limited[i] = min(curr[i], limit[i])
→ limited
```

### Resource::canAdd

```
ASSERT: sizes match
for each dimension i:
  if INT64_MAX - mResources[i] < other[i]:
    → false
→ true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~160   | ~95        |
| Functions     | 15     | 15         |
