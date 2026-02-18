## Pseudocode: stellar-core/src/invariant/ConstantProductInvariant.cpp

Verifies that liquidity pool operations (excluding withdrawals and
trust-line flag changes) do not decrease the constant product
`reserveA * reserveB`.

### Helper: validateConstantProduct

```
validateConstantProduct(curA, curB, prevA, prevB):
  "Use 128-bit multiplication to avoid overflow"
  → (curA as u128) * (curB as u128)
    >= (prevA as u128) * (prevB as u128)
```

### checkOnOperationApply

```
checkOnOperationApply(operation, result, ltxDelta,
                      events):
  "Skip operations that legitimately decrease"
  "the product"
  GUARD operation.type is one of
        LIQUIDITY_POOL_WITHDRAW,
        SET_TRUST_LINE_FLAGS,
        ALLOW_TRUST
    → success

  for each entryDelta in ltxDelta.entry:
    current = entryDelta.current
    previous = entryDelta.previous
    if current is null OR previous is null:
      continue
    if current.type != LEDGER_ENTRY
       OR current.data.type != LIQUIDITY_POOL:
      continue

    poolCurrent = current.liquidityPool
      .body.constantProduct
    poolPrevious = previous.liquidityPool
      .body.constantProduct

    "also checked in LedgerEntryIsValid"
    GUARD poolCurrent.reserveA < 0
          OR poolCurrent.reserveB < 0
          OR poolPrevious.reserveA < 0
          OR poolPrevious.reserveB < 0
      → error "negative reserves"

    GUARD NOT validateConstantProduct(
            poolCurrent.reserveA,
            poolCurrent.reserveB,
            poolPrevious.reserveA,
            poolPrevious.reserveB)
      → error "Constant product invariant violated"

  → success
```

**Calls**: [validateConstantProduct](#helper-validateconstantproduct)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~60    | ~40        |
| Functions     | 2      | 2          |
