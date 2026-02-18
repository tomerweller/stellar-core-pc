## Pseudocode: stellar-core/src/transactions/FeeBumpTransactionFrame.cpp

Fee bump transaction wrapper that delegates most logic to an inner TransactionFrame. Handles fee source signature checking, fee processing, validation (including per-operation inclusion fee comparisons), and Soroban refund forwarding.

### convertInnerTxToV1

```
convertInnerTxToV1(envelope):
  e.type = ENVELOPE_TYPE_TX
  e.v1 = envelope.feeBump.tx.innerTx.v1
  -> e
```

### hasDexOperations

```
hasDexOperations():
  -> mInnerTx.hasDexOperations()
```

### isSoroban

```
isSoroban():
  -> mInnerTx.isSoroban()
```

### sorobanResources

```
sorobanResources():
  -> mInnerTx.sorobanResources()
```

### preParallelApply

```
preParallelApply(app, ltx, meta, txResult,
                 sorobanConfig):
  begin nested ltxTx:
    removeOneTimeSignerKeyFromFeeSource(ltxTx)
    meta.pushTxChangesBefore(ltxTx)
    commit ltxTx

  mInnerTx.preParallelApply(
    chargeFee=false, ...)
```

**Calls**: [removeOneTimeSignerKeyFromFeeSource](#removeonetimesignerkeyfromfeesource)

### parallelApply

```
parallelApply(app, threadState, config,
              ledgerInfo, txResult, ...):
  "If this throws, we may not have the correct
   TransactionResult so we must crash."
  -> mInnerTx.parallelApply(...)
```

### apply

```
apply(app, ltx, meta, txResult,
      sorobanConfig, sorobanBasePrngSeed):
  begin nested ltxTx:
    removeOneTimeSignerKeyFromFeeSource(ltxTx)
    meta.pushTxChangesBefore(ltxTx)
    commit ltxTx

  "If this throws, we may not have the correct
   TransactionResult so we must crash."
  -> mInnerTx.apply(chargeFee=false, ...)
```

**Calls**: [removeOneTimeSignerKeyFromFeeSource](#removeonetimesignerkeyfromfeesource)

### processPostApply

```
processPostApply(app, ltx, meta, txResult):
  "Forward fee-bump source so refund is applied
   to the correct account"
  @version(<23):
    if isSoroban():
      begin nested ltxInner:
        mInnerTx.processRefund(app, ltxInner,
          getFeeSourceID(), txResult,
          meta.getTxEventManager())
        meta.pushTxChangesAfter(ltxInner)
        commit ltxInner
```

### processPostTxSetApply

```
processPostTxSetApply(app, ltx, txResult,
                      txEventManager):
  mInnerTx.processRefund(app, ltx,
    getFeeSourceID(), txResult, txEventManager)
```

### checkSignature

```
checkSignature(signatureChecker, account,
               neededWeight):
  acc = account.data.account
  signers = []
  if acc.thresholds[0] > 0:
    add master key with weight thresholds[0]
  append acc.signers

  -> signatureChecker.checkSignature(
       signers, neededWeight)
```

### checkAllTransactionSignatures

```
checkAllTransactionSignatures(signatureChecker,
                              feeSource,
                              ledgerVersion):
  GUARD !feeSource -> false
  -> checkSignature(signatureChecker, feeSource,
       feeSource.thresholds[THRESHOLD_LOW])
```

**Calls**: [checkSignature](#checksignature)

### checkValid

```
checkValid(app, ls, current, lowerBound,
           upperBound, diagnosticEvents):
  GUARD !check_xdr_depth(envelope, 500)
        or !XDRProvidesValidFee()
    -> txMALFORMED

  "Setting fees in this flow is potentially
   misleading as these aren't the fees that
   would end up being applied"
  minBaseFee = header.baseFee
  feeCharged = getFee(header, minBaseFee, false)
  txResult = createSuccess(innerTx, feeCharged, 0)

  signatureChecker = new(
    header.ledgerVersion, contentsHash,
    envelope.feeBump.signatures)

  if commonValid(signatureChecker, ls,
     applying=false, txResult) != kFullyValid:
    -> txResult

  GUARD !signatureChecker.checkAllSignaturesUsed()
    -> txBAD_AUTH_EXTRA

  mInnerTx.checkValidWithOptionallyChargedFee(
    app, ls, current, chargeFee=false,
    lowerBound, upperBound, txResult,
    diagnosticEvents)

  -> txResult
```

**Calls**: [commonValid](#commonvalid), [XDRProvidesValidFee](#xdrprovidesvalidfee)

### commonValidPreSeqNum

```
commonValidPreSeqNum(ls, txResult):
  "validations independent of account state"

  @version(<13):
    txResult.setError(txNOT_SUPPORTED)
    -> none

  inclusionFee = getInclusionFee()
  minInclusionFee = getMinInclusionFee(self, header)
  GUARD inclusionFee < minInclusionFee
    -> txINSUFFICIENT_FEE

  innerInclusionFee = mInnerTx.getInclusionFee()
  if innerInclusionFee >= 0:
    "Make sure fee bump is actually happening:
     per-op inclusion fee must be higher"
    v1 = getInclusionFee() *
         getMinInclusionFee(innerTx, header)
    v2 = innerInclusionFee *
         getMinInclusionFee(self, header)
    if v1 < v2:
      compute feeNeeded (round up)
      -> txINSUFFICIENT_FEE (feeNeeded)
  else:
    "Starting from p23 we allow inner Soroban tx
     to have non-positive inclusion fee"
    @version(>=23):
      if mInnerTx.isSoroban():
        allow  (skip check)
    @version(<23):
      -> txFEE_BUMP_INNER_FAILED

  feeSource = ls.getAccount(getFeeSourceID())
  GUARD !feeSource -> txNO_ACCOUNT

  -> feeSource
```

**Calls**: [getInclusionFee](#getinclusionfee)

### commonValid

```
commonValid(signatureChecker, ls, applying,
            txResult):
  res = kInvalid

  feeSource = commonValidPreSeqNum(ls, txResult)
  GUARD !feeSource -> kInvalid

  if !checkAllTransactionSignatures(
       signatureChecker, feeSource,
       header.ledgerVersion):
    -> txBAD_AUTH, kInvalid

  res = kInvalidPostAuth

  feeToPay = applying ? 0 : getFullFee()
  "don't let account go below reserve after
   accounting for liabilities"
  if getAvailableBalance(header, feeSource) <
     feeToPay:
    -> txINSUFFICIENT_BALANCE

  -> kFullyValid
```

**Calls**: [commonValidPreSeqNum](#commonvalidpreseqnum), [checkAllTransactionSignatures](#checkalltransactionsignatures)

### getFullFee

```
getFullFee():
  -> envelope.feeBump.tx.fee
```

### getInclusionFee

```
getInclusionFee():
  if isSoroban():
    -> getFullFee() - declaredSorobanResourceFee()
  -> getFullFee()
```

### XDRProvidesValidFee

```
XDRProvidesValidFee():
  GUARD getFullFee() < 0 -> false
  -> mInnerTx.XDRProvidesValidFee()
```

### getFee

```
getFee(header, baseFee, applying):
  if !baseFee:
    -> getFullFee()

  flatFee = 0
  if mInnerTx.isSoroban():
    flatFee = mInnerTx.declaredSorobanResourceFee()

  adjustedFee = baseFee * max(1, numOperations)

  if applying:
    -> flatFee + min(getInclusionFee(), adjustedFee)
  else:
    -> flatFee + adjustedFee
```

**Calls**: [getInclusionFee](#getinclusionfee)

### getContentsHash

```
getContentsHash():
  if mContentsHash is zero:
    mContentsHash = sha256(
      networkID, ENVELOPE_TYPE_TX_FEE_BUMP,
      envelope.feeBump.tx)
  -> mContentsHash
```

### getFullHash

```
getFullHash():
  if mFullHash is zero:
    mFullHash = sha256(envelope)
  -> mFullHash
```

### getNumOperations

```
getNumOperations():
  -> mInnerTx.getNumOperations() + 1
```

### getResources

```
getResources(useByteLimitInClassic, ledgerVersion):
  res = mInnerTx.getResources(...)
  res.OPERATIONS = getNumOperations()
  -> res
```

### getFeeSourceID

```
getFeeSourceID():
  -> toAccountID(envelope.feeBump.tx.feeSource)
```

### getSourceID

```
getSourceID():
  -> mInnerTx.getSourceID()
```

### processFeeSeqNum

```
processFeeSeqNum(ltx, baseFee):
  feeSource = loadAccount(ltx, getFeeSourceID())
  GUARD !feeSource -> throw "Unexpected db state"

  fee = getFee(header, baseFee, applying=true)
  if fee > 0:
    fee = min(acc.balance, fee)
    MUTATE acc balance -= fee
    MUTATE header feePool += fee

  innerFeeCharged = 0
  @version(<25):
    innerFeeCharged = mInnerTx.getFee(
      header, baseFee, applying=true)

  -> createSuccess(innerTx, fee, innerFeeCharged)
```

**Calls**: [getFee](#getfee)

### removeOneTimeSignerKeyFromFeeSource

```
removeOneTimeSignerKeyFromFeeSource(ltx):
  account = loadAccount(ltx, getFeeSourceID())
  if !account:
    return  "probably removed due to merge"

  signerKey = preAuthTxKey(self)
  signers = account.signers
  findRes = findSignerByKey(signers, signerKey)
  if found:
    removeSignerWithPossibleSponsorship(
      ltx, header, findRes, account)
```

### insertKeysForFeeProcessing

```
insertKeysForFeeProcessing(keys):
  keys.add(accountKey(getFeeSourceID()))
  mInnerTx.insertKeysForFeeProcessing(keys)
```

### insertKeysForTxApply

```
insertKeysForTxApply(keys):
  mInnerTx.insertKeysForTxApply(keys)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~560   | ~230       |
| Functions     | 30     | 30         |
