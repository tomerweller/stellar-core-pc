## Pseudocode: stellar-core/src/transactions/TransactionFrame.cpp

Core transaction lifecycle: validation, fee processing, sequence number
management, signature checking, operation application, and Soroban resource
fee handling.

CONST MAX_RESOURCE_FEE = 2^50  // ~112 million lumens

### Helper: getNumDiskReadEntries

```
if isRestoreFootprintOp:
  → footprint.readWrite.size()

count = 0
for each key in readOnly + readWrite:
  if NOT isSorobanEntry(key):
    count += 1

if ext.v() == 1:
  count += ext.resourceExt().archivedSorobanEntries.size()

→ count
```

### TransactionFrame (constructor)

```
ops = envelope is V0
  ? envelope.v0.tx.operations
  : envelope.v1.tx.operations
for each op[i] in ops:
  mOperations.push(OperationFrame.makeHelper(op, self, i))
```

### getFullHash

```
if mFullHash is zero:
  mFullHash = sha256(envelope)
→ mFullHash
```

### getContentsHash

```
if mContentsHash is zero:
  if envelope is V0:
    mContentsHash = sha256(
      networkID, ENVELOPE_TYPE_TX, 0, v0.tx)
  else:
    mContentsHash = sha256(
      networkID, ENVELOPE_TYPE_TX, v1.tx)
→ mContentsHash
```

### getInclusionFee

```
if isSoroban:
  ASSERT: declaredSorobanResourceFee >= 0
  → getFullFee() - declaredSorobanResourceFee()
→ getFullFee()
```

### getFee

```
if baseFee not provided:
  → getFullFee()

@version(≥11):
  adjustedFee = baseFee * max(1, numOperations)
  resourceFee = isSoroban
    ? declaredSorobanResourceFee : 0
  if applying:
    → resourceFee + min(inclusionFee, adjustedFee)
  else:
    → resourceFee + adjustedFee
@version(<11):
  if NOT applying:
    adjustedFee = baseFee * max(1, numOperations)
    resourceFee = isSoroban
      ? declaredSorobanResourceFee : 0
    → resourceFee + adjustedFee
  else:
    → getFullFee()
```

### checkSignature

```
signers = []
if account.thresholds[0] != 0:
  signers.push(Signer(accountKey, thresholds[0]))
signers.append(account.signers)
→ signatureChecker.checkSignature(signers, neededWeight)
```

### checkSignatureNoAccount

```
signers = [Signer(accountKey, weight=1)]
→ signatureChecker.checkSignature(signers, 0)
```

### checkExtraSigners

```
if NOT extraSignersExist():
  → true

signers = extraSigners mapped to Signer(key, 1)

"verify signature for each extraSigner"
→ signatureChecker.checkSignature(
    signers, signers.size())
```

### checkOperationSignatures

```
allValid = true
for each operation[i]:
  if NOT op.checkSignature(signatureChecker,
      ls, opResult, false):
    allValid = false
→ allValid
```

### checkAllTransactionSignatures

```
GUARD sourceAccount not found → false

GUARD NOT checkSignature(signatureChecker,
  sourceAccount, thresholds[THRESHOLD_LOW]) → false

@version(≥19):
  GUARD NOT checkExtraSigners(signatureChecker)
    → false

→ true
```

**Calls**: [checkSignature](#checksignature), [checkExtraSigners](#checkextrasigners)

### loadSourceAccount

```
res = loadAccount(ltx, header, getSourceID())
@version(<8):
  "this is buggy caching that existed in old
  versions of the protocol"
  if res exists:
    mCachedAccount = ltx.getNewestVersion(res)
  else:
    mCachedAccount = none
→ res
```

### loadAccount

```
@version(<8):
  if mCachedAccount matches accountID:
    "buggy caching that existed in old versions"
    res = stellar::loadAccount(ltx, accountID)
    if exists:
      overwrite res with cached version
    else:
      create entry from cached version
    mCachedAccount = ltx.getNewestVersion(res)
    → res
→ stellar::loadAccount(ltx, accountID)
```

### isSoroban

```
→ mOperations not empty
  AND mOperations[0].isSoroban()
```

### checkSorobanResources

```
GUARD instructions > config.txMaxInstructions
  → false
GUARD diskReadBytes > config.txMaxDiskReadBytes
  → false
GUARD writeBytes > config.txMaxWriteBytes → false

@version(≥23):
  numDiskReads = getNumDiskReadEntries(...)
  totalReads = readOnly.size + readWrite.size
  GUARD totalReads > config.txMaxFootprintEntries
    → false
@version(<23):
  numDiskReads = readOnly.size + readWrite.size

GUARD numDiskReads > config.txMaxDiskReadEntries
  → false
GUARD writeEntries.size
  > config.txMaxWriteLedgerEntries → false

--- Validate footprint keys ---
for each key in readOnly + readWrite:
  allowed types: ACCOUNT, CONTRACT_DATA,
    CONTRACT_CODE, TRUSTLINE (valid asset only)
  GUARD unsupported type → false
  GUARD xdr_size(key)
    > config.maxContractDataKeySizeBytes → false

GUARD txSize > config.txMaxSizeBytes → false

--- Validate archived entry indexes ---
if resourcesExt.v() == 1:
  @version(<AUTO_RESTORE_PROTOCOL_VERSION):
    → false
  for each index in archivedSorobanEntries:
    GUARD not sorted ascending → false
    GUARD index >= readWrite.size → false
    GUARD not isPersistentEntry(readWrite[index])
      → false

→ true
```

### refundSorobanFee

```
GUARD no refundable fee tracker → 0
feeRefund = refundableFeeTracker.getFeeRefund()
GUARD feeRefund == 0 → 0

feeSourceAccount = loadAccount(feeSource)
GUARD account not found → 0
GUARD NOT addBalance(feeSourceAccount, feeRefund)
  → 0

txResult.finalizeFeeRefund(ledgerVersion)
MUTATE header feePool -= feeRefund
commit
→ feeRefund
```

**Calls**: [addBalance](TransactionUtils.pc.md#addbalance)

### computeSorobanResourceFee

```
ASSERT: protocolVersion >= SOROBAN_PROTOCOL_VERSION

@version(≥23):
  diskReadEntries = getNumDiskReadEntries(...)
@version(<23):
  diskReadEntries = readOnly.size

→ rust_bridge::compute_transaction_resource_fee(
    protocolVersion, resources, feeConfig)
```

### isTooEarly

```
tb = getTimeBounds()
if tb exists:
  closeTime = header.scpValue.closeTime
  if tb.minTime > 0
    AND tb.minTime > closeTime + lowerBoundOffset:
    → true

@version(≥19):
  lb = getLedgerBounds()
  → lb exists AND lb.minLedger > header.ledgerSeq

→ false
```

### isTooLate

```
tb = getTimeBounds()
if tb exists:
  closeTime = header.scpValue.closeTime
  if tb.maxTime > 0
    AND tb.maxTime < closeTime + upperBoundOffset:
    → true

@version(≥19):
  lb = getLedgerBounds()
  → lb exists AND lb.maxLedger != 0
    AND lb.maxLedger <= header.ledgerSeq

→ false
```

### isTooEarlyForAccount

```
@version(<19):
  → false

accSeqTime = hasAccountExtV3
  ? accountExtV3.seqTime : 0
minSeqAge = getMinSeqAge()
lowerBoundCloseTime =
  header.closeTime + lowerBoundOffset

if minSeqAge > lowerBoundCloseTime
  OR lowerBoundCloseTime - minSeqAge < accSeqTime:
  → true

accSeqLedger = hasAccountExtV3
  ? accountExtV3.seqLedger : 0
minSeqLedgerGap = getMinSeqLedgerGap()

if minSeqLedgerGap > ledgerSeq
  OR ledgerSeq - minSeqLedgerGap < accSeqLedger:
  → true

→ false
```

### commonValidPreSeqNum

"validations that are independent of
the account state"

```
--- Phase 1: Envelope type checks ---
@version(<13):
  GUARD envelope is V1 or has muxed accounts
    → txNOT_SUPPORTED
@version(≥13):
  GUARD envelope is V0 → txNOT_SUPPORTED

@version(<19):
  GUARD envelope is V1 AND cond is PRECOND_V2
    → txNOT_SUPPORTED

--- Phase 2: Extra signers validation ---
if extraSigners exist:
  GUARD 2 extra signers AND they are equal
    → txMALFORMED
  for each signer:
    GUARD type is ED25519_SIGNED_PAYLOAD
      AND payload is empty → txMALFORMED

--- Phase 3: Operations checks ---
GUARD numOperations == 0 → txMISSING_OPERATION
GUARD NOT validateSorobanOpsConsistency()
  → txMALFORMED

--- Phase 4: Soroban validation ---
if isSoroban:
  GUARD version < SOROBAN_PROTOCOL_VERSION
    → txMALFORMED
  @version(≥25):
    GUARD NOT validateSorobanMemo()
      → txSOROBAN_INVALID
  GUARD NOT checkSorobanResources(config)
    → txSOROBAN_INVALID

  @version(≥23):
    skip resource fee validation if NOT chargeFee
  GUARD resourceFee > getFullFee()
    → txSOROBAN_INVALID
  GUARD sorobanResourceFee overflows
    → txSOROBAN_INVALID
  GUARD resourceFee < actual resource fees
    → txSOROBAN_INVALID
  GUARD duplicate keys in footprint
    → txSOROBAN_INVALID
else:
  @version(≥21):
    GUARD envelope V1 with non-zero ext
      → txMALFORMED

--- Phase 5: Time/ledger bounds ---
GUARD isTooEarly(header) → txTOO_EARLY
GUARD isTooLate(header) → txTOO_LATE

--- Phase 6: Fee checks ---
GUARD chargeFee AND inclusionFee
  < minInclusionFee → txINSUFFICIENT_FEE
@version(<23):
  GUARD NOT chargeFee AND inclusionFee < 0
    → txINSUFFICIENT_FEE

--- Phase 7: Source account ---
sourceAccount = ls.getAccount(header, tx)
GUARD sourceAccount not found → txNO_ACCOUNT

→ sourceAccount
```

**Calls**: [isTooEarly](#istooearly), [isTooLate](#istoolate), [checkSorobanResources](#checksorobanresources), [getMinInclusionFee](TransactionUtils.pc.md#getmininclusionFee)

### processSeqNum

```
@version(≥10):
  sourceAccount = loadSourceAccount(ltx, header)
  ASSERT: account.seqNum <= getSeqNum()
  MUTATE account seqNum = getSeqNum()
  maybeUpdateAccountOnLedgerSeqUpdate(header,
    sourceAccount)
```

**Calls**: [loadSourceAccount](#loadsourceaccount)

### processSignatures

```
maybeValid = (cv == kMaybeValid)

@version(<10):
  → maybeValid

@version(≥13):
  if NOT maybeValid:
    removeOneTimeSignerFromAllSourceAccounts()
    → false
@version(≥10, <13):
  if cv < kInvalidPostAuth:
    → false

allOpsValid = true
if result code is txSUCCESS or txFAILED:
  allOpsValid = checkOperationSignatures(...)

removeOneTimeSignerFromAllSourceAccounts()

GUARD NOT allOpsValid → txFAILED, false
GUARD NOT checkAllSignaturesUsed()
  → txBAD_AUTH_EXTRA, false
→ maybeValid
```

**Calls**: [checkOperationSignatures](#checkoperationsignatures), [removeOneTimeSignerFromAllSourceAccounts](#removeonetimesignerfromallsourceaccounts)

### isBadSeq

```
GUARD seqNum == startingSequenceNumber → true

"If seqNum == INT64_MAX, isBadSeq always true"

@version(≥19):
  minSeqNum = getMinSeqNum()
  if minSeqNum exists:
    → seqNum < minSeqNum OR seqNum >= getSeqNum()

"strict seqnum check"
→ seqNum == INT64_MAX OR seqNum + 1 != getSeqNum()
```

### commonValid

```
ASSERT: NOT (applying with non-zero closeTimeOffset)

sourceAccount = commonValidPreSeqNum(...)
GUARD sourceAccount not found → kInvalid

@version(≥10):
  if current == 0:
    current = account.seqNum
  GUARD isBadSeq(header, current) → txBAD_SEQ
@version(<10):
  if NOT applying:
    if current == 0:
      current = account.seqNum
    GUARD isBadSeq → txBAD_SEQ

res = kInvalidUpdateSeqNum

GUARD isTooEarlyForAccount(...)
  → txBAD_MIN_SEQ_AGE_OR_GAP
GUARD NOT checkAllTransactionSignatures(...)
  → txBAD_AUTH

res = kInvalidPostAuth

"if not applying, check reserve after fee"
feeToPay = (applying AND version >= 9) ? 0 : fullFee
GUARD chargeFee AND availableBalance < feeToPay
  → txINSUFFICIENT_BALANCE

res = kMaybeValid

@version(<8):
  if applying: use inner snapshot to preserve
  buggy account loading
→ res
```

**Calls**: [commonValidPreSeqNum](#commonvalidpreseqnum), [isBadSeq](#isbadseq), [isTooEarlyForAccount](#istooearlyforaccount), [checkAllTransactionSignatures](#checkalltransactionsignatures)

### processFeeSeqNum

```
reset cached account

sourceAccount = loadSourceAccount(ltx, header)
ASSERT: sourceAccount exists

fee = getFee(header, baseFee, applying=true)

if fee > 0:
  fee = min(account.balance, fee)
  MUTATE account balance -= fee
  MUTATE header feePool += fee

@version(<10):
  ASSERT: account.seqNum + 1 == getSeqNum()
  MUTATE account seqNum = getSeqNum()

→ MutableTransactionResult(success, fee)
```

**Calls**: [loadSourceAccount](#loadsourceaccount), [getFee](#getfee)

### XDRProvidesValidFee

```
if isSoroban:
  GUARD envelope not V1 or ext != 1 → false
  GUARD resourceFee < 0
    OR resourceFee > MAX_RESOURCE_FEE → false
→ true
```

### removeOneTimeSignerFromAllSourceAccounts

```
GUARD ledgerVersion == 7 → return

accounts = { sourceID }
for each op:
  accounts.add(op.sourceID)

signerKey = preAuthTxKey(self)
for each accountID in accounts:
  removeAccountSigner(ltx, accountID, signerKey)
```

### removeAccountSigner

```
account = loadAccount(ltx, accountID)
GUARD account not found → return

find signerKey in account.signers
if found:
  removeSignerWithPossibleSponsorship(...)
  commit
```

**Calls**: [removeSignerWithPossibleSponsorship](SponsorshipUtils.pc.md#removesignerwithpossiblesponsorship)

### checkValid

```
GUARD XDR depth > 500 → txMALFORMED
GUARD NOT XDRProvidesValidFee() → txMALFORMED

feeCharged = getFee(header, minBaseFee, false)
txResult = success(feeCharged)

checkValidWithOptionallyChargedFee(
  app, ls, current, chargeFee=true, ...)
→ txResult
```

**Calls**: [XDRProvidesValidFee](#xdrprovidesvalidfee), [checkValidWithOptionallyChargedFee](#checkvalidwithoptionallycharged fee)

### checkValidWithOptionallyChargedFee

```
create SignatureChecker(ledgerVersion,
  contentsHash, signatures)

if version >= SOROBAN_PROTOCOL_VERSION AND isSoroban:
  compute sorobanResourceFee

GUARD commonValid(...) != kMaybeValid → return

for each operation[i]:
  GUARD NOT op.checkValid(...) → txFAILED, return

GUARD NOT checkAllSignaturesUsed()
  → txBAD_AUTH_EXTRA
```

**Calls**: [commonValid](#commonvalid)

### commonPreApply

```
reset cached account
create SignatureChecker

if version >= SOROBAN_PROTOCOL_VERSION AND isSoroban:
  sorobanResourceFee = computePreApplySorobanResourceFee
  meta.setNonRefundableResourceFee(...)
  initialFeeRefund = declaredResourceFee
    - nonRefundableFee
  txResult.initializeRefundableFeeTracker(
    initialFeeRefund)

cv = commonValid(app, signatureChecker, ls,
  seq=0, applying=true, chargeFee, ...)

if cv >= kInvalidUpdateSeqNum:
  processSeqNum(ltx)

signaturesValid = processSignatures(
  cv, signatureChecker, ltx, txResult)

meta.pushTxChangesBefore(ltx)
commit

if signaturesValid AND cv == kMaybeValid:
  → signatureChecker
else:
  → null
```

**Calls**: [commonValid](#commonvalid), [processSeqNum](#processseqnum), [processSignatures](#processsignatures)

### applyOperations

```
success = true
for each operation[i]:
  subSeed = isSoroban
    ? subSha256(baseSeed, opNum) : baseSeed
  txRes = op.apply(app, signatureChecker,
    ltxOp, sorobanConfig, subSeed, ...)

  if NOT txRes:
    success = false

  if success:
    @version(<8):
      if events enabled AND op not INFLATION:
        reconcileEvents(sourceID, op, delta)
    app.checkOnOperationApply(...)
    opMeta.setLedgerChanges(ltxOp, ledgerSeq)

  @version(≥14):
    if txRes: commit op
  @version(<14):
    commit op always

if success:
  @version(<10):
    GUARD NOT checkAllSignaturesUsed
      → txBAD_AUTH_EXTRA, false
    removeOneTimeSignerFromAllSourceAccounts()
  @version(≥14):
    GUARD ltx.hasSponsorshipEntry()
      → txBAD_SPONSORSHIP, false
  commit all ops
else:
  → txFAILED

→ success
(exception → txINTERNAL_ERROR)
```

**Calls**: [removeOneTimeSignerFromAllSourceAccounts](#removeonetimesignerfromallsourceaccounts)

### apply

```
signatureChecker = commonPreApply(
  chargeFee, app, ltx, meta, txResult, sorobanConfig)
ok = (signatureChecker != null)

if ok:
  if isSoroban:
    updateSorobanMetrics(app)
  ok = applyOperations(signatureChecker, app,
    ltx, meta, txResult, sorobanConfig, baseSeed)

→ ok
```

**Calls**: [commonPreApply](#commonpreapply), [applyOperations](#applyoperations)

### processPostApply

```
@version(<23):
  if isSoroban:
    processRefund(app, ltx, sourceID, txResult)
    meta.pushTxChangesAfter(ltx)
    commit
```

**Calls**: [processRefund](#processrefund)

### processPostTxSetApply

```
processRefund(app, ltx, sourceID, txResult)
```

**Calls**: [processRefund](#processrefund)

### processRefund

```
GUARD NOT isSoroban → return

refund = refundSorobanFee(ltx, feeSource, txResult)

stage = AFTER_TX
@version(≥23):
  stage = AFTER_ALL_TXS

txEventManager.newFeeEvent(feeSource, -refund, stage)
```

**Calls**: [refundSorobanFee](#refundsorobanfee)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2474  | ~470       |
| Functions     | 42     | 37         |

NOTE: 5 trivial accessor functions (getSeqNum, getSourceID,
getMemo, getTimeBounds, getLedgerBounds) and test-only
functions omitted from pseudocode.
