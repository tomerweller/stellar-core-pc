## Pseudocode: stellar-core/src/ledger/InternalLedgerEntry.cpp

Manual tagged-union implementation for ledger entries that extend XDR
`LedgerEntry`/`LedgerKey` with internal-only entry types: sponsorship
tracking, sponsorship counters, and max-sequence-number-to-apply. Both
`InternalLedgerKey` and `InternalLedgerEntry` follow the same pattern:
discriminated union with placement new/destruct, type-checked accessors,
equality, hashing, and serialization.

---

### Equality Operators (plain structs)

```
SponsorshipKey == :
  → lhs.sponsoredID == rhs.sponsoredID

SponsorshipEntry == :
  → lhs.sponsoredID == rhs.sponsoredID
    AND lhs.sponsoringID == rhs.sponsoringID

SponsorshipCounterKey == :
  → lhs.sponsoringID == rhs.sponsoringID

SponsorshipCounterEntry == :
  → lhs.sponsoringID == rhs.sponsoringID
    AND lhs.numSponsoring == rhs.numSponsoring

MaxSeqNumToApplyKey == :
  → lhs.sourceAccount == rhs.sourceAccount

MaxSeqNumToApplyEntry == :
  → lhs.sourceAccount == rhs.sourceAccount
    AND lhs.maxSeqNum == rhs.maxSeqNum
```

NOTE: `!=` for all is simply `!(lhs == rhs)`.

---

### InternalLedgerKey (tagged union for keys)

```
UNION InternalLedgerKey:
  discriminant: mType (InternalLedgerEntryType)
  variants:
    LEDGER_ENTRY          → mLedgerKey (LedgerKey)
    SPONSORSHIP           → mSponsorshipKey
    SPONSORSHIP_COUNTER   → mSponsorshipCounterKey
    MAX_SEQ_NUM_TO_APPLY  → mMaxSeqNumToApplyKey
  cached: mHash (lazy, 0 = not computed)
```

### InternalLedgerKey::construct

```
switch mType:
  LEDGER_ENTRY:          placement-new LedgerKey
  SPONSORSHIP:           placement-new SponsorshipKey
  SPONSORSHIP_COUNTER:   placement-new SponsorshipCounterKey
  MAX_SEQ_NUM_TO_APPLY:  placement-new MaxSeqNumToApplyKey
  default:               abort
mHash = 0
```

### InternalLedgerKey::destruct

```
switch mType:
  LEDGER_ENTRY:          destroy mLedgerKey
  SPONSORSHIP:           destroy mSponsorshipKey
  SPONSORSHIP_COUNTER:   destroy mSponsorshipCounterKey
  MAX_SEQ_NUM_TO_APPLY:  destroy mMaxSeqNumToApplyKey
  default:               abort
mHash = 0
```

### InternalLedgerKey::type (setter)

```
if t != mType:
  destruct()
  mType = t
  construct()
```

### InternalLedgerKey::checkDiscriminant

```
GUARD mType != expected → error "invalid union access"
```

### InternalLedgerKey accessors (mutable)

```
ledgerKeyRef():
  checkDiscriminant(LEDGER_ENTRY)
  mHash = 0    "invalidate cache on mutation"
  → mLedgerKey

sponsorshipKeyRef():
  checkDiscriminant(SPONSORSHIP)
  mHash = 0
  → mSponsorshipKey

sponsorshipCounterKeyRef():
  checkDiscriminant(SPONSORSHIP_COUNTER)
  mHash = 0
  → mSponsorshipCounterKey

maxSeqNumToApplyKeyRef():
  checkDiscriminant(MAX_SEQ_NUM_TO_APPLY)
  mHash = 0
  → mMaxSeqNumToApplyKey
```

NOTE: Const accessors do the discriminant check but do
NOT invalidate the hash cache.

### InternalLedgerKey::assign

```
ASSERT: glk.type() == mType
mHash = glk.mHash
switch mType:
  LEDGER_ENTRY:          copy ledgerKey
  SPONSORSHIP:           copy sponsorshipKey
  SPONSORSHIP_COUNTER:   copy sponsorshipCounterKey
  MAX_SEQ_NUM_TO_APPLY:  copy maxSeqNumToApplyKey
  default:               abort
```

### makeSponsorshipKey (static factory)

```
res = InternalLedgerKey(SPONSORSHIP)
res.sponsorshipKey.sponsoredID = sponsoredId
→ res
```

### makeSponsorshipCounterKey (static factory)

```
res = InternalLedgerKey(SPONSORSHIP_COUNTER)
res.sponsorshipCounterKey.sponsoringID = sponsoringId
→ res
```

### makeMaxSeqNumToApplyKey (static factory)

```
res = InternalLedgerKey(MAX_SEQ_NUM_TO_APPLY)
res.maxSeqNumToApplyKey.sourceAccount = sourceAccount
→ res
```

### InternalLedgerKey::hash

```
if mHash != 0:
  → mHash           "cached"

switch type():
  LEDGER_ENTRY:
    res = hash(ledgerKey)
  SPONSORSHIP:
    res = hash(sponsorshipKey.sponsoredID.ed25519)
  SPONSORSHIP_COUNTER:
    res = hash(sponsorshipCounterKey.sponsoringID.ed25519)
  MAX_SEQ_NUM_TO_APPLY:
    res = hash(maxSeqNumToApplyKey.sourceAccount.ed25519)
  default: abort

hashMix(res, type as integer)
mHash = res
→ res
```

### InternalLedgerKey::toString

```
switch mType:
  LEDGER_ENTRY:
    → serialize ledgerKey as "LedgerKey"
  SPONSORSHIP:
    → format sponsoredID
  SPONSORSHIP_COUNTER:
    → format sponsoringID
  MAX_SEQ_NUM_TO_APPLY:
    → format sourceAccount
  default: abort
```

### operator== (InternalLedgerKey)

```
GUARD lhs.hash() != rhs.hash()
  OR lhs.type() != rhs.type()  → false

switch lhs.type():
  LEDGER_ENTRY:          → lhs.ledgerKey == rhs.ledgerKey
  SPONSORSHIP:           → lhs.sponsorshipKey == rhs.sponsorshipKey
  SPONSORSHIP_COUNTER:   → lhs.sponsorshipCounterKey == ...
  MAX_SEQ_NUM_TO_APPLY:  → lhs.maxSeqNumToApplyKey == ...
  default: abort
```

NOTE: Hash comparison is a fast-path reject before deep
comparison.

---

### InternalLedgerEntry (tagged union for values)

```
UNION InternalLedgerEntry:
  discriminant: mType (InternalLedgerEntryType)
  variants:
    LEDGER_ENTRY          → mLedgerEntry (LedgerEntry)
    SPONSORSHIP           → mSponsorshipEntry
    SPONSORSHIP_COUNTER   → mSponsorshipCounterEntry
    MAX_SEQ_NUM_TO_APPLY  → mMaxSeqNumToApplyEntry
```

NOTE: Same construct/destruct/type/checkDiscriminant/assign
pattern as InternalLedgerKey. No hash caching on entries.

### InternalLedgerEntry::toKey

```
switch mType:
  LEDGER_ENTRY:
    → LedgerEntryKey(ledgerEntry)
      REF: LedgerEntryKey()
  SPONSORSHIP:
    → InternalLedgerKey(
        SponsorshipKey{sponsorshipEntry.sponsoredID})
  SPONSORSHIP_COUNTER:
    → InternalLedgerKey(
        SponsorshipCounterKey{
          sponsorshipCounterEntry.sponsoringID})
  MAX_SEQ_NUM_TO_APPLY:
    → InternalLedgerKey(
        MaxSeqNumToApplyKey{
          maxSeqNumToApplyEntry.sourceAccount})
  default: abort
```

### InternalLedgerEntry::toString

```
switch mType:
  LEDGER_ENTRY:
    → serialize ledgerEntry as "LedgerEntry"
  SPONSORSHIP:
    → format sponsoredID + sponsoringID
  SPONSORSHIP_COUNTER:
    → format sponsoringID + numSponsoring
  MAX_SEQ_NUM_TO_APPLY:
    → format sourceAccount + maxSeqNum
  default: abort
```

### operator== (InternalLedgerEntry)

```
GUARD lhs.type() != rhs.type() → false

switch lhs.type():
  LEDGER_ENTRY:
    → lhs.ledgerEntry == rhs.ledgerEntry
  SPONSORSHIP:
    → lhs.sponsorshipEntry == rhs.sponsorshipEntry
  SPONSORSHIP_COUNTER:
    → lhs.sponsorshipCounterEntry == ...
  MAX_SEQ_NUM_TO_APPLY:
    → lhs.maxSeqNumToApplyEntry == ...
  default: abort
```

NOTE: Unlike InternalLedgerKey, no hash fast-path for entry
equality — entries have no cached hash.

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 789    | ~170       |
| Functions     | 42     | 18 unique  |

The file implements two parallel tagged unions (key + entry) with 4
discriminant variants each. Core logic is in `hash` (lazy-cached),
`toKey` (entry→key projection), and equality operators. The mutable
accessors invalidate the hash cache (keys only). All default switch
branches abort — unknown discriminants are programming errors.
