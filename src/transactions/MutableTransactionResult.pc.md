## Pseudocode: stellar-core/src/transactions/MutableTransactionResult.cpp

Mutable wrappers around TransactionResult XDR for tracking fee charges,
refundable Soroban fees, and operation results during transaction application.
Three classes: RefundableFeeTracker, MutableTransactionResult (regular txs),
and FeeBumpMutableTransactionResult (fee bump txs).

### Helper: initializeOperationResults

```
resize results to number of ops
for each op in tx.operations:
  result[i].code = opINNER
  result[i].type = op.type
```

### RefundableFeeTracker::consumeRefundableSorobanResources

```
ASSERT: tx is Soroban
mConsumedContractEventsSizeBytes += eventSizeBytes
mConsumedRentFee += rentFee

GUARD maximumRefundableFee < consumedRentFee
  → false ("refundable fee not sufficient
     to cover ledger storage rent")

consumedFee = computeSorobanResourceFee(
  protocolVersion, tx.sorobanResources,
  txByteSize,
  consumedContractEventsSizeBytes,
  sorobanConfig, cfg,
  resourcesExt, isRestoreFootprintTx)
mConsumedRefundableFee =
  consumedRentFee + consumedFee.refundable_fee

GUARD maximumRefundableFee < consumedRefundableFee
  → false ("refundable fee not sufficient
     to cover events fee after rent")

→ true
```

**Calls**: [computeSorobanResourceFee](TransactionFrame.pc.md#computesorobanresourcefee)

### RefundableFeeTracker::getFeeRefund

```
→ maximumRefundableFee - consumedRefundableFee
```

### RefundableFeeTracker::resetConsumedFee

```
mConsumedContractEventsSizeBytes = 0
mConsumedRentFee = 0
mConsumedRefundableFee = 0
```

### MutableTransactionResultBase::constructor

```
txResult.result.code = resultCode
txResult.feeCharged = 0
```

### MutableTransactionResultBase::initializeRefundableFeeTracker

```
ASSERT: refundableFeeTracker not yet initialized
refundableFeeTracker =
  new RefundableFeeTracker(totalRefundableFee)
```

### MutableTransactionResultBase::setError

```
"Due to applyCheck setup we may set the same
 error code twice on the same result"
ASSERT: code == current code OR isSuccess
txResult.result.code = code
ASSERT: not isSuccess

if refundableFeeTracker exists:
  refundableFeeTracker.resetConsumedFee()
```

### MutableTransactionResultBase::setInsufficientFeeErrorWithFeeCharged

```
setError(txINSUFFICIENT_FEE)
txResult.feeCharged = feeCharged
```

**Calls**: [setError](#mutabletransactionresultbaseseterror)

### MutableTransactionResult::createTxError

```
ASSERT: code ≠ txSUCCESS
  AND code ≠ txFAILED
  AND code ≠ txFEE_BUMP_INNER_SUCCESS
  AND code ≠ txFEE_BUMP_INNER_FAILED
→ new MutableTransactionResult(code)
```

### MutableTransactionResult::createSuccess

```
→ new MutableTransactionResult(tx, feeCharged)
NOTE: constructor sets code = txSUCCESS,
  initializes op results, sets feeCharged
```

### MutableTransactionResult::setInnermostError

```
→ setError(code)
```

**Calls**: [setError](#mutabletransactionresultbaseseterror)

### MutableTransactionResult::finalizeFeeRefund

```
if refundableFeeTracker exists:
  txResult.feeCharged -= getFeeRefund()
```

### MutableTransactionResult::isSuccess

```
→ txResult.result.code == txSUCCESS
```

### FeeBumpMutableTransactionResult::constructor (success)

```
txResult.result.code = txFEE_BUMP_INNER_SUCCESS
txResult.feeCharged = feeCharged
innerResultPair.transactionHash =
  innerTx.contentsHash
innerResult.result.code = txSUCCESS
innerResult.feeCharged = innerFeeCharged
initializeOperationResults(innerTx, innerResult)
```

### FeeBumpMutableTransactionResult::getInnerResult

```
ASSERT: code == txFEE_BUMP_INNER_SUCCESS
  OR code == txFEE_BUMP_INNER_FAILED
→ txResult.result.innerResultPair.result
```

### FeeBumpMutableTransactionResult::createTxError

```
→ new FeeBumpMutableTransactionResult(code)
```

### FeeBumpMutableTransactionResult::createSuccess

```
→ new FeeBumpMutableTransactionResult(
    innerTx, feeCharged, innerFeeCharged)
```

### FeeBumpMutableTransactionResult::setInnermostError

```
innerResult = getInnerResult()
ASSERT: code ≠ txSUCCESS
  AND code ≠ txFEE_BUMP_INNER_SUCCESS
  AND code ≠ txFEE_BUMP_INNER_FAILED
  AND innerResult.code == txSUCCESS
innerResult.result.code = code
txResult.result.code = txFEE_BUMP_INNER_FAILED

if refundableFeeTracker exists:
  refundableFeeTracker.resetConsumedFee()
```

**Calls**: [getInnerResult](#feebumpmutabletransactionresultgetinnerresult)

### FeeBumpMutableTransactionResult::finalizeFeeRefund

```
GUARD refundableFeeTracker not present → return

"Due to a bug, refunds were not reflected in
 fee bump result prior to protocol 21"
@version(≥21):
  refund = getFeeRefund()
  txResult.feeCharged -= refund

  @version(<25):
    "We populate inner feeCharged for fee bump
     txs and must also apply refund to it.
     Fixed in protocol 25."
    innerResult.feeCharged -= refund
```

### FeeBumpMutableTransactionResult::isSuccess

```
→ txResult.result.code == txFEE_BUMP_INNER_SUCCESS
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~300 | ~130 |
| Functions | 20 | 20 |
