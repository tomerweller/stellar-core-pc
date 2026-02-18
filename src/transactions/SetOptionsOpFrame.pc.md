## Pseudocode: stellar-core/src/transactions/SetOptionsOpFrame.cpp

Implements the SetOptions operation, which configures account settings: inflation destination, auth flags, home domain, thresholds, and signers.

CONST allAccountAuthFlags =
  AUTH_REQUIRED | AUTH_REVOCABLE
  | AUTH_IMMUTABLE | AUTH_CLAWBACK_ENABLED

### getThresholdLevel

```
"updating thresholds or signer requires high threshold"
if masterWeight OR lowThreshold OR medThreshold
   OR highThreshold OR signer:
  → HIGH
→ MEDIUM
```

### doCheckValid

```
GUARD setFlags has unknown flags
  OR clearFlags has unknown flags
    (per accountFlagMaskCheckIsValid)
                                   → UNKNOWN_FLAG

GUARD setFlags AND clearFlags
  AND (setFlags & clearFlags) != 0 → BAD_FLAGS

GUARD masterWeight > UINT8_MAX     → THRESHOLD_OUT_OF_RANGE
GUARD lowThreshold > UINT8_MAX     → THRESHOLD_OUT_OF_RANGE
GUARD medThreshold > UINT8_MAX     → THRESHOLD_OUT_OF_RANGE
GUARD highThreshold > UINT8_MAX    → THRESHOLD_OUT_OF_RANGE

if signer:
  isSelf = signer.key == sourceID converted to SignerKey
  isPublicKey = canConvert<PublicKey>(signer.key)

  GUARD isSelf
    OR (!isPublicKey AND version < 3)
                                   → BAD_SIGNER

  @version(≥10):
    GUARD signer.weight > UINT8_MAX → BAD_SIGNER

  GUARD signer.key.type == ED25519_SIGNED_PAYLOAD
    AND (version < 19 OR payload.empty)
                                   → BAD_SIGNER

if homeDomain:
  GUARD !isStringValid(homeDomain) → INVALID_HOME_DOMAIN

→ true
```

### doApply

```
sourceAccount = loadSourceAccount()
account = sourceAccount.data.account

if inflationDest set:
  inflationID = inflationDest
  if inflationID != sourceID:
    GUARD !loadAccount(inflationID)
                         → INVALID_INFLATION
  MUTATE account inflationDest = inflationID

if clearFlags set:
  GUARD (clearFlags & allAccountAuthFlags) != 0
    AND isImmutableAuth(sourceAccount)
                         → CANT_CHANGE
  MUTATE account flags &= ~clearFlags

if setFlags set:
  GUARD (setFlags & allAccountAuthFlags) != 0
    AND isImmutableAuth(sourceAccount)
                         → CANT_CHANGE
  MUTATE account flags |= setFlags

"ensure that revocable is set if clawback is set"
if setFlags OR clearFlags:
  GUARD !accountFlagClawbackIsValid(account.flags,
      ledgerVersion)
                         → AUTH_REVOCABLE_REQUIRED

if homeDomain set:
  MUTATE account homeDomain = homeDomain

if masterWeight set:
  MUTATE account thresholds[MASTER_WEIGHT] =
    masterWeight & 0xFF

if lowThreshold set:
  MUTATE account thresholds[LOW] =
    lowThreshold & 0xFF

if medThreshold set:
  MUTATE account thresholds[MED] =
    medThreshold & 0xFF

if highThreshold set:
  MUTATE account thresholds[HIGH] =
    highThreshold & 0xFF

if signer set:
  if signer.weight != 0:
    addOrChangeSigner(ltx, res)
  else:
    deleteSigner(ltx, header, sourceAccount)

→ SET_OPTIONS_SUCCESS
```

**Calls**: [addOrChangeSigner](#addorchangesigner), [deleteSigner](#deletesigner)

### addOrChangeSigner

```
sourceAccount = loadSourceAccount()
signers = account.signers

findRes = findSignerByKey(signers, signer.key)
if findRes.found:
  "Change signer"
  MUTATE findRes.signer weight = signer.weight
  → true

"Add signer"
GUARD signers.size == signers.max_size
                           → TOO_MANY_SIGNERS

insert signer at findRes.position

if hasAccountEntryExtV2(account):
  insert null SponsorshipDescriptor at
    corresponding signerSponsoringIDs position

sr = createSignerWithPossibleSponsorship(ltx,
  header, signer, sourceAccount)
switch sr:
  SUCCESS              → continue
  LOW_RESERVE          → LOW_RESERVE
  TOO_MANY_SUBENTRIES  → opTOO_MANY_SUBENTRIES
  TOO_MANY_SPONSORING  → opTOO_MANY_SPONSORING
  TOO_MANY_SPONSORED   → abort
    "impossible due to sub entry limit"

→ true
```

**Calls**: [createSignerWithPossibleSponsorship](SponsorshipUtils.pc.md#createsignerwithpossiblesponsorship)

### deleteSigner

```
findRes = findSignerByKey(signers, signer.key)
if findRes.found:
  removeSignerWithPossibleSponsorship(ltx, header,
    findRes.signer, sourceAccount)
```

**Calls**: [removeSignerWithPossibleSponsorship](SponsorshipUtils.pc.md#removesignerwithpossiblesponsorship)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~240 | ~110 |
| Functions | 5 | 6 |
