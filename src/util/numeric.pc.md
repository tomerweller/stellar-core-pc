# Pseudocode: stellar-core/src/util/numeric.cpp

## Module: Safe 128-bit arithmetic — bigDivide, bigSquareRoot, hugeDivide

---

### bigDivide (signed)

"calculates A*B/C when A*B overflows 64bits"

```
ASSERT: A >= 0 AND B >= 0 AND C > 0
r2 = bigDivideUnsigned(A, B, C, rounding)
GUARD overflow → return false
GUARD r2 > INT64_MAX → return false
result = r2
→ true
```

**Calls**: [bigDivideUnsigned](#bigDivideUnsigned)

### bigDivideUnsigned

```
ASSERT: C > 0
a, b, c = promote to uint128
if rounding == ROUND_DOWN:
  x = (a * b) / c
else:
  x = (a * b + c - 1) / c
result = (uint64) x
→ (x <= UINT64_MAX)
```

### bigDivideOrThrow

```
GUARD bigDivide fails → ERROR "overflow"
→ result
```

**Calls**: [bigDivide](#bigDivide)

---

### bigDivide128 (signed, 128-bit numerator)

```
ASSERT: B > 0
r2 = bigDivideUnsigned128(a, B, rounding)
GUARD overflow → return false
GUARD r2 > INT64_MAX → return false
result = r2
→ true
```

**Calls**: [bigDivideUnsigned128](#bigDivideUnsigned128)

### bigDivideUnsigned128

```
ASSERT: B != 0
b = uint128(B)

"We need to handle the case a + b - 1 > UINT128_MAX separately
 if rounding up, since in this case a + b - 1 would overflow
 uint128_t."
if rounding == ROUND_UP AND a > UINT128_MAX - (b - 1):
  → false

if rounding == ROUND_DOWN:
  x = a / b
else:
  x = (a + b - 1) / b

result = (uint64) x
→ (x <= UINT64_MAX)
```

### bigDivideOrThrow128

```
GUARD bigDivide128 fails → ERROR "overflow"
→ result
```

**Calls**: [bigDivide128](#bigDivide128)

---

### bigMultiplyUnsigned

```
→ uint128(a) * uint128(b)
```

### bigMultiply

```
ASSERT: a >= 0 AND b >= 0
→ bigMultiplyUnsigned(a, b)
```

**Calls**: [bigMultiplyUnsigned](#bigMultiplyUnsigned)

---

### Helper: bigSquareRootCeil

"Modified Babylonian method on integers. Computes ceil(sqrt(a*b))."
"See extensive proof in source for convergence guarantee."

```
"a * b = 0 is a special-case because we can't compute a * b - 1"
GUARD a == 0 OR b == 0 → return 0
R = bigMultiplyUnsigned(a, b) - 1

"Seed the result with a reasonable estimate x >= ceil(sqrt(R+1))"
numBits = bits(R) / 2 + 1
x = if numBits >= 64 then UINT64_MAX else (1 << numBits)

prev = 0
while x != prev:
  prev = x
  y = ceil(R / x)     // via bigDivideUnsigned128
  GUARD overflow → ERROR
  if UINT64_MAX - x <= y:
    temp = 1 + x + y   // as uint128
    x = temp / 2
  else:
    x = (x + y + 1) / 2

→ x
```

**Calls**: [bigMultiplyUnsigned](#bigMultiplyUnsigned) | [bigDivideUnsigned128](#bigDivideUnsigned128)

### bigSquareRoot

"Find x such that x * x <= a * b < (x+1) * (x+1)."

```
sqrtCeil = bigSquareRootCeil(a, b)

if sqrtCeil^2 <= a * b:
  → sqrtCeil

"sqrtCeil * sqrtCeil > a * b implies (sqrtCeil - 1)^2 < a * b"
→ sqrtCeil - 1
```

**Calls**: [bigSquareRootCeil](#bigSquareRootCeil) | [bigMultiplyUnsigned](#bigMultiplyUnsigned)

---

### hugeDivide

"Computes a * B / C with intermediate values up to uint128"

```
ASSERT: a >= 0
ASSERT: C != 0
ASSERT: C <= INT32_MAX * INT64_MAX

"Use the remainder theorem: B = Q*C + R with R < C"
Q = B / C
R = B % C

GUARD Q > INT64_MAX → return false

"We can evaluate A * Q because A * Q <= INT64_MAX * INT32_MAX < INT128_MAX"
"We can evaluate A * R because A * R < A * C < INT32_MAX * INT32_MAX * INT64_MAX < INT128_MAX"
A = uint128(a)
if rounding == ROUND_DOWN:
  res = A * Q + A * R / C
else:
  res = A * Q + (A * R + C - 1) / C

GUARD res > INT64_MAX → return false
result = (int64) res
→ true
```

---

### doubleToClampedUint32

```
GUARD isNaN(d) → return UINT32_MAX
→ clamp(d, 0, UINT32_MAX) as uint32
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~250   | ~100       |
| Functions    | 12     | 12         |
