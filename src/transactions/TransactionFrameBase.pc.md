## Pseudocode: stellar-core/src/transactions/TransactionFrameBase.cpp

Factory method that constructs the correct transaction frame
type (regular or fee-bump) from a wire-format envelope.

### makeTransactionFromWire

```
switch envelope.type:
  case ENVELOPE_TYPE_TX_V0:
  case ENVELOPE_TYPE_TX:
    → new TransactionFrame(networkID, envelope)
  case ENVELOPE_TYPE_TX_FEE_BUMP:
    → new FeeBumpTransactionFrame(networkID, envelope)
  default:
    abort()
```

**Calls**: [TransactionFrame](TransactionFrame.pc.md#TransactionFrame), [FeeBumpTransactionFrame](FeeBumpTransactionFrame.pc.md#FeeBumpTransactionFrame)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 12     | 8          |
| Functions     | 1      | 1          |
