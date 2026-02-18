## Pseudocode: stellar-core/src/transactions/TransactionBridge.cpp

Bridge utilities for accessing and mutating transaction envelope fields across V0, V1, and fee-bump envelope types.

### convertForV13

```
GUARD input.type != TX_V0 → input (unchanged)

copy from V0 envelope to V1 envelope:
  signatures = envV0.signatures
  sourceAccount.ed25519 = txV0.sourceAccountEd25519
  fee = txV0.fee
  seqNum = txV0.seqNum
  memo = txV0.memo
  operations = txV0.operations

if txV0.timeBounds is set:
  txV1.cond.type = PRECOND_TIME
  txV1.cond.timeBounds = txV0.timeBounds

→ V1 envelope
```

### getSignatures (const)

```
switch env.type:
  TX_V0      → env.v0().signatures
  TX         → env.v1().signatures
  TX_FEE_BUMP → env.feeBump().signatures
  default    → abort
```

### getSignatures (mutable)

```
switch env.type:
  TX_V0      → env.v0().signatures
  TX         → env.v1().signatures
  TX_FEE_BUMP → env.feeBump().signatures
  default    → abort
```

### getSignaturesInner

```
switch env.type:
  TX_V0      → env.v0().signatures
  TX         → env.v1().signatures
  TX_FEE_BUMP → env.feeBump().tx.innerTx
                   .v1().signatures
  default    → abort
```

NOTE: For fee-bump envelopes, returns inner transaction signatures, not outer.

### getOperations

```
switch env.type:
  TX_V0      → env.v0().tx.operations
  TX         → env.v1().tx.operations
  TX_FEE_BUMP:
    ASSERT: innerTx.type == TX
    → env.feeBump().tx.innerTx
        .v1().tx.operations
  default    → abort
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~60 | ~35 |
| Functions | 5 | 5 |

NOTE: Test-only functions (setSeqNum, setFullFee, setSorobanFees, setMemo, setMinTime, setMaxTime) are omitted.
