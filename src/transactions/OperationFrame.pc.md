## Pseudocode: stellar-core/src/transactions/OperationFrame.cpp

Base class for all operation types. Dispatches construction via `makeHelper`,
validates signatures/support, and delegates to type-specific `doApply`/`doCheckValid`.

### Helper: getNeededThreshold

```
function getNeededThreshold(account, level):
  thresholds = account.data.account().thresholds
  switch level:
    LOW    → thresholds[THRESHOLD_LOW]
    MEDIUM → thresholds[THRESHOLD_MED]
    HIGH   → thresholds[THRESHOLD_HIGH]
    default → abort
```

### makeHelper

```
function makeHelper(op, tx, index):
  switch op.body.type():
    CREATE_ACCOUNT              → CreateAccountOpFrame
    PAYMENT                     → PaymentOpFrame
    PATH_PAYMENT_STRICT_RECEIVE → PathPaymentStrictReceiveOpFrame
    MANAGE_SELL_OFFER           → ManageSellOfferOpFrame
    CREATE_PASSIVE_SELL_OFFER   → CreatePassiveSellOfferOpFrame
    SET_OPTIONS                 → SetOptionsOpFrame
    CHANGE_TRUST                → ChangeTrustOpFrame
    ALLOW_TRUST                 → AllowTrustOpFrame(+index)
    ACCOUNT_MERGE               → MergeOpFrame
    INFLATION                   → InflationOpFrame
    MANAGE_DATA                 → ManageDataOpFrame
    BUMP_SEQUENCE               → BumpSequenceOpFrame
    MANAGE_BUY_OFFER            → ManageBuyOfferOpFrame
    PATH_PAYMENT_STRICT_SEND    → PathPaymentStrictSendOpFrame
    CREATE_CLAIMABLE_BALANCE    → CreateClaimableBalanceOpFrame(+index)
    CLAIM_CLAIMABLE_BALANCE     → ClaimClaimableBalanceOpFrame
    BEGIN_SPONSORING_FUTURE_RESERVES → BeginSponsoringFutureReservesOpFrame
    END_SPONSORING_FUTURE_RESERVES   → EndSponsoringFutureReservesOpFrame
    REVOKE_SPONSORSHIP          → RevokeSponsorshipOpFrame
    CLAWBACK                    → ClawbackOpFrame
    CLAWBACK_CLAIMABLE_BALANCE  → ClawbackClaimableBalanceOpFrame
    SET_TRUST_LINE_FLAGS        → SetTrustLineFlagsOpFrame(+index)
    LIQUIDITY_POOL_DEPOSIT      → LiquidityPoolDepositOpFrame
    LIQUIDITY_POOL_WITHDRAW     → LiquidityPoolWithdrawOpFrame
    INVOKE_HOST_FUNCTION        → InvokeHostFunctionOpFrame
    EXTEND_FOOTPRINT_TTL        → ExtendFootprintTTLOpFrame
    RESTORE_FOOTPRINT           → RestoreFootprintOpFrame
    default → error "Unknown Tx type"
```

### apply

```
function apply(app, signatureChecker, ltx,
               sorobanConfig, sorobanBasePrngSeed,
               res, refundableFeeTracker, opMeta):
  ltxState = snapshot(ltx)
  applyRes = checkValid(app, signatureChecker,
    sorobanConfig, ltxState, forApply=true,
    res, opMeta.diagnosticEventManager)

  if applyRes:
    if isSoroban():
      ASSERT: sorobanConfig is present
      applyRes = doApplyForSoroban(
        app, ltx, sorobanConfig,
        sorobanBasePrngSeed, res,
        refundableFeeTracker, opMeta)
    else:
      applyRes = doApply(app, ltx, res, opMeta)

  → applyRes
```

**Calls**: [checkValid](#checkvalid), [doApplyForSoroban](#doApplyForSoroban), doApply (virtual)

### parallelApply

```
function parallelApply(app, threadState, config,
                       ledgerInfo, sorobanMetrics,
                       res, refundableFeeTracker,
                       opMeta, txPrngSeed):
  "checkValid is called earlier in preParallelApply"
  → doParallelApply(app, threadState, config,
      txPrngSeed, ledgerInfo, sorobanMetrics,
      res, refundableFeeTracker, opMeta)
```

**Calls**: [doParallelApply](#doparallelapply)

### doParallelApply

```
function doParallelApply(...):
  "Cannot call doParallelApply on a non Soroban op"
  → error (base class throws; overridden by Soroban)
```

### checkSignature

```
function checkSignature(signatureChecker, ls,
                        res, forApply):
  header = ls.getLedgerHeader()
  sourceAccount = ls.getAccount(
    header, parentTx, getSourceID())

  if sourceAccount exists:
    neededThreshold = getNeededThreshold(
      sourceAccount, getThresholdLevel())
    if not parentTx.checkSignature(
        signatureChecker, sourceAccount,
        neededThreshold):
      if res: set res → opBAD_AUTH
      → false
  else:
    if forApply or no explicit op sourceAccount:
      if res: set res → opNO_ACCOUNT
      → false
    if not parentTx.checkSignatureNoAccount(
        signatureChecker, op.sourceAccount):
      if res: set res → opBAD_AUTH
      → false

  → true
```

**Calls**: [getNeededThreshold](#helper-getneededthreshold), [TransactionFrame::checkSignature](TransactionFrame.pc.md#checkSignature)

### checkValid

"called when determining if we should accept this operation.
called when determining if we should flood.
make sure sig is correct.
verifies that the operation is well formed (operation specific)"

```
function checkValid(app, signatureChecker, cfg,
                    ls, forApply, res,
                    diagnosticEvents):
  validationResult = false

  define validate(ls):
    GUARD not isOpSupported(ls.ledgerHeader)
      → set res = opNOT_SUPPORTED, return

    ledgerVersion = ls.ledgerHeader.ledgerVersion

    if not forApply or @version(<10):
      if not checkSignature(
          signatureChecker, ls, &res, forApply):
        → return (validationResult = false)
    else:
      "for ledger versions >= 10 we need to load
       account here, as for previous versions it is
       done in checkSignature call"
      @version(≥10):
        if (op has explicit sourceAccount or forApply)
           and not ls.getAccount(getSourceID()):
          set res → opNO_ACCOUNT
          → return (validationResult = false)

    @version(≥SOROBAN_PROTOCOL_VERSION):
      if isSoroban():
        ASSERT: cfg is present
        validationResult = doCheckValidForSoroban(
          cfg, app.config, ledgerVersion,
          res, diagnosticEvents)
    else:
      validationResult = doCheckValid(
        ledgerVersion, res)

  "Older protocol versions contain buggy account
   loading code, so preserve nested LedgerTxn to
   avoid writing to the ledger"
  @version(<8) and forApply:
    ls.executeWithMaybeInnerSnapshot(validate)
  else:
    validate(ls)

  → validationResult
```

**Calls**: [checkSignature](#checksignature), [doCheckValidForSoroban](#docheckvalidforsoroban), doCheckValid (virtual)

### doCheckValidForSoroban

```
function doCheckValidForSoroban(config, appConfig,
                                ledgerVersion, res,
                                diagnosticEvents):
  "base class delegates to doCheckValid"
  → doCheckValid(ledgerVersion, res)
```

### doApplyForSoroban

```
function doApplyForSoroban(app, ltx, sorobanConfig,
                           sorobanBasePrngSeed, res,
                           refundableFeeTracker,
                           opMeta):
  "base class delegates to doApply"
  → doApply(app, ltx, res, opMeta)
```

### getSourceID

```
function getSourceID():
  if op.sourceAccount is set:
    → toAccountID(op.sourceAccount)
  else:
    → parentTx.getSourceID()
```

### getSourceAccount

```
function getSourceAccount():
  if op.sourceAccount is set:
    → op.sourceAccount
  else:
    → parentTx.getSourceAccount()
```

### loadSourceAccount

```
function loadSourceAccount(ltx, header):
  → parentTx.loadAccount(ltx, header, getSourceID())
```

### getSorobanResources

```
function getSorobanResources():
  ASSERT: isSoroban()
  → parentTx.sorobanResources()
```

### getThresholdLevel

```
function getThresholdLevel():
  → MEDIUM  (default; overridden by subclasses)
```

### isOpSupported

```
function isOpSupported(header):
  → true  (default; overridden by subclasses)
```

### isDexOperation

```
function isDexOperation():
  → false  (overridden by offer operation types)
```

### isSoroban

```
function isSoroban():
  → false  (overridden by Soroban operation types)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~380   | ~180       |
| Functions     | 18     | 18         |
