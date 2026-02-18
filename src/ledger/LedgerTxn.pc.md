## Pseudocode: ledger/LedgerTxn.cpp

This is the largest file in the codebase (~3775 lines). It implements a
hierarchical, copy-on-write ledger transaction system with parent/child
nesting, an in-memory order book, and a state machine for entry lifecycle.

---

STATE_MACHINE: LedgerEntryPtr
  STATES: [INIT, LIVE, DELETED]
  "INIT  - entry was created at this level"
  "LIVE  - entry was modified at this level"
  "DELETED - entry was deleted at this level"

  TRANSITIONS (via mergeFrom):
    INIT + DELETED  → ERROR (annihilation handled externally, not via merge)
    INIT + LIVE     → INIT  (data updated, state stays INIT)
    INIT + INIT     → (impossible: can't create what already exists)
    LIVE + INIT     → ERROR (child can't init what parent has live)
    LIVE + LIVE     → LIVE  (propagate LIVE state)
    LIVE + DELETED  → DELETED (propagate DELETED state)
    DELETED + INIT  → LIVE  (re-creation after delete becomes live)
    DELETED + LIVE  → ERROR
    DELETED + DELETED → ERROR

  ANNIHILATION (in updateEntry, not mergeFrom):
    existing=INIT + incoming=DELETED → erase key entirely

CONST LEDGER_ENTRY_BATCH_COMMIT_SIZE = 0xfff  // SQL bulk commit batch size
CONST MIN_BEST_OFFERS_BATCH_SIZE = 5
CONST MIN_VOTES_TO_INCLUDE = 1_000_000_000  // inflation minimum balance

---

### LedgerEntryPtr::Init

```
→ LedgerEntryPtr(lePtr, INIT)
```

### LedgerEntryPtr::Live

```
→ LedgerEntryPtr(lePtr, LIVE)
```

### LedgerEntryPtr::Delete

```
→ LedgerEntryPtr(null, DELETED)
```

### LedgerEntryPtr::constructor

```
if lePtr is non-null:
  GUARD isDeleted() → error "DELETED LedgerEntryPtr is not null"
else:
  GUARD isInit() or isLive() → error "INIT/LIVE LedgerEntryPtr is null"
set mEntryPtr = lePtr
set mState = state
```

### LedgerEntryPtr::mergeFrom

"State machine for merging child entry state into parent entry"

```
switch mState:
  case INIT:
    GUARD entryPtr.isDeleted()
      → error "cannot delete non-live entry"
      "annihilation handled externally, not via merge"

  case LIVE:
    GUARD entryPtr.isInit()
      → error "cannot commit child init into parent live"
      "child could not have created same entry if parent is live"
    MUTATE mState = entryPtr.getState()

  case DELETED:
    switch entryPtr.getState():
      case INIT:
        MUTATE mState = LIVE
      case LIVE:
        → error "cannot set deleted to live"
      case DELETED:
        → error "cannot delete deleted entry"

MUTATE mEntryPtr = entryPtr.get()
```

---

### RestoredEntries::getEntryOpt

```
it0 = hotArchive.find(key)
it1 = liveBucketList.find(key)
ASSERT: not (it0 found AND it1 found)
  "No key should be in both maps"
if it0 found → it0.value
else if it1 found → it1.value
else → none
```

### RestoredEntries::entryWasRestored

```
→ entryWasRestoredFromMap(k, liveBucketList) or
  entryWasRestoredFromMap(k, hotArchive)
```

### RestoredEntries::entryWasRestoredFromMap

```
it = map.find(k)
if it found:
  if isSorobanEntry(k):
    "any soroban entry in restore map should have accompanying TTL"
    ttlkey = getTTLKey(k)
    ASSERT: map.find(ttlkey) found
  → true
→ false
```

### RestoredEntries::addRestoreToMap

```
ASSERT: isSorobanEntry(key)
ASSERT: ttlKey.type() == TTL
insert (key, entry) into map
ASSERT: insertion succeeded
insert (ttlKey, ttlEntry) into map
ASSERT: insertion succeeded
```

### RestoredEntries::addRestoresFrom

```
"Merges restored entries from another RestoredEntries"
"allowDuplicates=false: per-op→per-thread and per-thread→shared merges"
"allowDuplicates=true:  ltx→parent commits (parent copy was inherited)"
for each kvp in other.hotArchive:
  insert kvp into hotArchive
  ASSERT: inserted or allowDuplicates
for each kvp in other.liveBucketList:
  insert kvp into liveBucketList
  ASSERT: inserted or allowDuplicates
```

---

### OfferDescriptor equality / comparison

```
(lhs == rhs) iff lhs.price == rhs.price and lhs.offerID == rhs.offerID
IsBetterOfferComparator: → isBetterOffer(lhs, rhs)
AssetPairHash: hash(buying) xor (hash(selling) << 1)
```

---

### LedgerTxn::Impl::constructor

```
mParent = parent
mChild = null
mHeader = copy of parent.getHeader()
mShouldUpdateLastModified = shouldUpdateLastModified
mIsSealed = false
mConsistency = EXACT
mActiveThreadId = current thread

"Inherit restored entry maps from parent"
for each (key, entry) in parent.getRestoredHotArchiveKeys():
  mRestoredEntries.hotArchive.emplace(key, entry)
for each (key, entry) in parent.getRestoredLiveBucketListKeys():
  mRestoredEntries.liveBucketList.emplace(key, entry)

parent.addChild(self, mode)
```

**Calls**: [addChild](#ledgertxnimpladdchild)

### LedgerTxn::~LedgerTxn

```
if mImpl exists:
  rollback()
```

**Calls**: [rollback](#ledgertxnimplrollback)

---

### LedgerTxn::Impl::addChild

```
abortIfWrongThread("addChild")
GUARD mIsSealed → error
GUARD mChild exists → error

mChild = child

"Flush all active entries back to mEntry before child takes over"
for each (key, _) in mActive:
  updateEntryIfRecorded(key, effectiveActive=false)

mActive.clear()
mActiveHeader.reset()
```

**Calls**: [updateEntryIfRecorded](#ledgertxnimplupdateentryifrecorded) | [throwIfSealed](#ledgertxnimplthrowifsealed) | [throwIfChild](#ledgertxnimplthrowifchild)

### LedgerTxn::Impl::throwIfChild

```
GUARD mChild exists → error "LedgerTxn has child"
```

### LedgerTxn::Impl::throwIfSealed

```
GUARD mIsSealed → error "LedgerTxn is sealed"
```

### LedgerTxn::Impl::throwIfNotExactConsistency

```
GUARD mConsistency != EXACT → error "consistency not exact"
```

### LedgerTxn::Impl::throwIfErasingConfig

```
GUARD key is CONFIG_SETTING → error "config settings cannot be erased"
```

---

### LedgerTxn::Impl::commit

```
abortIfWrongThread("commit")
maybeUpdateLastModifiedThenInvokeThenSeal:
  "getEntryIterator has strong exception safety guarantee"
  "commitChild has strong exception safety guarantee"
  parent.commitChild(getEntryIterator(entries),
                     mRestoredEntries, mConsistency)
```

**Calls**: [maybeUpdateLastModifiedThenInvokeThenSeal](#ledgertxnimplmaybeupdatelastmodifiedtheninvokethenseal) | [getEntryIterator](#ledgertxnimplgetentryiterator)

### Helper: joinConsistencyLevels

```
if c1 == EXACT → c2
if c1 == EXTRA_DELETES → EXTRA_DELETES
```

### LedgerTxn::Impl::commitChild

```
abortIfWrongThread("commitChild")
childHeader = copy of child.getHeader()
mConsistency = joinConsistencyLevels(mConsistency, cons)

GUARD mActive not empty → abort
  "cannot commit child while parent has active entries"

"Merge all child entries into self"
for each entry in iter:
  updateEntry(iter.key(), null, iter.entryPtr(),
              effectiveActive=false)

"Merge child worst-best-offer map into self"
"See extensive proof in source about correctness of this merge"
child.forAllWorstBestOffers(lambda(buying, selling, desc):
  updateWorstBestOffer({buying, selling}, desc)
)

"Merge restored entries (allow duplicates since child
 started with copy of parent's restored maps)"
mRestoredEntries.addRestoresFrom(restoredEntries,
                                  allowDuplicates=true)

swap mHeader with childHeader
mChild = null
```

**Calls**: [updateEntry](#ledgertxnimplupdateentry) | [updateWorstBestOffer](#ledgertxnimplupdateworstbestoffer) | [addRestoresFrom](#restoredentriesaddrestoresfrom) | [joinConsistencyLevels](#helper-joinconsistencylevels)

---

### LedgerTxn::Impl::create

```
abortIfWrongThread("create")
GUARD mIsSealed → error
GUARD mChild exists → error
key = entry.toKey()
GUARD getNewestVersion(key) exists → error "Key already exists"

current = new copy of entry
impl = LedgerTxnEntry::makeSharedImpl(self, *current)

"Set key active before constructing LedgerTxnEntry (exception safety)"
mActive.emplace(key, impl)
ltxe = LedgerTxnEntry(impl)

"If key currently in mEntry as DELETED, INIT merged with DELETED → LIVE"
"Because entry was LIVE before delete. If it were INIT, key would be annihilated"
updateEntry(key, hint=end, Init(current), effectiveActive=true)
→ ltxe
```

**Calls**: [getNewestVersion](#ledgertxnimplgetnewestversion) | [updateEntry](#ledgertxnimplupdateentry)

### LedgerTxn::Impl::createWithoutLoading

```
abortIfWrongThread("createWithoutLoading")
GUARD mIsSealed → error
GUARD mChild exists → error
key = entry.toKey()
GUARD key in mActive → error "Key is already active"

"Same INIT-into-DELETED merge semantics as create"
updateEntry(key, null, Init(new copy of entry),
            effectiveActive=false)
```

**Calls**: [updateEntry](#ledgertxnimplupdateentry)

### LedgerTxn::Impl::updateWithoutLoading

```
abortIfWrongThread("updateWithoutLoading")
GUARD mIsSealed → error
GUARD mChild exists → error
key = entry.toKey()
GUARD key in mActive → error "Key is already active"

updateEntry(key, null, Live(new copy of entry),
            effectiveActive=false)
```

**Calls**: [updateEntry](#ledgertxnimplupdateentry)

---

### LedgerTxn::Impl::deactivate

```
iter = mActive.find(key)
GUARD iter not found → error "Key is not active"
updateEntryIfRecorded(key, effectiveActive=false)
mActive.erase(iter)
```

**Calls**: [updateEntryIfRecorded](#ledgertxnimplupdateentryifrecorded)

### LedgerTxn::Impl::deactivateHeader

```
GUARD mActiveHeader is null → error "LedgerTxnHeader is not active"
mActiveHeader.reset()
```

---

### LedgerTxn::Impl::erase

```
abortIfWrongThread("erase")
GUARD mIsSealed → error
GUARD mChild exists → error
newest = getNewestVersionEntryMap(key)
GUARD newest not found → error "Key does not exist"
throwIfErasingConfig(key)

activeIter = mActive.find(key)
isActive = (activeIter found)

updateEntry(key, &newest.iter, Delete(), effectiveActive=false)
"Cannot throw after this point; entry must be deactivated"

if isActive:
  mActive.erase(activeIter)
```

**Calls**: [getNewestVersionEntryMap](#ledgertxnimplgetnewestversionentrymap) | [updateEntry](#ledgertxnimplupdateentry) | [throwIfErasingConfig](#ledgertxnimplthrowifferasingconfig)

### LedgerTxn::Impl::eraseWithoutLoading

```
abortIfWrongThread("eraseWithoutLoading")
GUARD mIsSealed → error
GUARD mChild exists → error
throwIfErasingConfig(key)

activeIter = mActive.find(key)
isActive = (activeIter found)

updateEntry(key, null, Delete(), effectiveActive=false)

if isActive:
  mActive.erase(activeIter)

MUTATE mConsistency = EXTRA_DELETES
```

**Calls**: [updateEntry](#ledgertxnimplupdateentry) | [throwIfErasingConfig](#ledgertxnimplthrowifferasingconfig)

---

### LedgerTxn::Impl::markRestoredFromHotArchive

```
abortIfWrongThread("markRestoredFromHotArchive")
GUARD mIsSealed → error
GUARD mChild exists → error
GUARD not isPersistentEntry(ledgerEntry.data)
  → error "Key type not supported in Hot Archive"

addKey = lambda(entry):
  insert (LedgerEntryKey(entry), entry) into mRestoredEntries.hotArchive
  GUARD already existed → error "Key already removed from hot archive"

addKey(ledgerEntry)
addKey(ttlEntry)
```

### LedgerTxn::Impl::restoreFromLiveBucketList

```
abortIfWrongThread("restoreFromLiveBucketList")
GUARD mIsSealed → error
GUARD mChild exists → error
key = LedgerEntryKey(entry)
GUARD not isPersistentEntry(key)
  → error "Key type not supported for restoration"

ttlKey = getTTLKey(key)
"key should already be loaded via loadWithoutRecord, in cache"
ttlLtxe = load(self, ttlKey)
GUARD ttlLtxe not found
  → error "Entry restored from live BucketList but does not exist"

MUTATE ttlLtxe.current().data.ttl().liveUntilLedgerSeq = ttl

addEntry = lambda(entry, key):
  insert (key, entry) into mRestoredEntries.liveBucketList
  GUARD already existed → error "Key already restored"
addEntry(entry, key)
addEntry(ttlLtxe.current(), ttlKey)

→ ttlLtxe
```

**Calls**: [load](#ledgertxnimplload)

---

### LedgerTxn::Impl::getAllOffers

```
offers = parent.getAllOffers()
for each (key, entry) in mEntry:
  skip if key is not LEDGER_ENTRY or not OFFER
  if entry.isDeleted():
    offers.erase(key.ledgerKey())
  else:
    offers[key.ledgerKey()] = entry.ledgerEntry()
→ offers
```

### LedgerTxn::Impl::getOffersByAccountAndAsset

```
offers = parent.getOffersByAccountAndAsset(account, asset)
for each (key, entry) in mEntry:
  skip if key is not LEDGER_ENTRY or not OFFER
  if entry.isDeleted():
    offers.erase(key.ledgerKey())
    continue
  oe = entry.ledgerEntry().data.offer()
  if oe.sellerID == account and
     (oe.selling == asset or oe.buying == asset):
    offers[key.ledgerKey()] = entry.ledgerEntry()
  else:
    offers.erase(key.ledgerKey())
→ offers
```

### LedgerTxn::Impl::getPoolShareTrustLinesByAccountAndAsset

```
trustLines = parent.getPoolShareTrustLinesByAccountAndAsset(
               account, asset)
for each (key, entry) in mEntry:
  skip if key is not LEDGER_ENTRY
  lk = key.ledgerKey()
  if lk is TRUSTLINE and lk.accountID == account
     and lk.asset is POOL_SHARE:
    if entry.isDeleted():
      trustLines.erase(lk)
    else:
      iter = trustLines.find(lk)
      if iter found:
        "Updated in self"
        iter.value = entry.ledgerEntry()
      else:
        "New in self; check corresponding LiquidityPool"
        pool = getNewestVersion(liquidityPoolKey(lk.poolID))
        GUARD pool not found → error "Invalid ledger state"
        cp = pool.body.constantProduct()
        if cp.assetA == asset or cp.assetB == asset:
          trustLines.emplace(lk, entry.ledgerEntry())
→ trustLines
```

**Calls**: [getNewestVersion](#ledgertxnimplgetnewestversion)

---

### LedgerTxn::Impl::getBestOffer (no worseThan)

"Core best-offer algorithm with proof of correctness in comments"

```
GUARD mActive not empty → error "active entries when getting best offer"
assets = {buying, selling}

"Find best offer in self's order book"
selfBest = null
ob = findOrderBook(buying, selling)
if ob exists and not empty:
  entryIter = mEntry.find(ob.begin().key)
  GUARD entryIter not found or deleted
    → error "invalid order book state"
  selfBest = entryIter.value.ledgerEntry()

"Determine parentBest based on worst-best-offer tracking"
parentBest = null
wboIter = mWorstBestOffer.find(assets)
if wboIter found:
  "Every offer in LtEq[Parent, P, wboIter.value] is recorded in self"
  if wboIter.value is not null:
    parentBest = parent.getBestOffer(buying, selling, *wboIter.value)
else:
  parentBest = parent.getBestOffer(buying, selling)

"Walk parent's offers, skipping those recorded in self"
while parentBest and (not selfBest or isBetterOffer(parentBest, selfBest)):
  if parentBest.key not in mEntry:
    → parentBest
  oe = parentBest.data.offer()
  parentBest = parent.getBestOffer(buying, selling,
                                    {oe.price, oe.offerID})
→ selfBest
```

**Calls**: [findOrderBook](#ledgertxnimplfindorderbook)

### LedgerTxn::Impl::getBestOffer (with worseThan)

```
GUARD mActive not empty → error "active entries when getting best offer"
assets = {buying, selling}

selfBest = null
ob = findOrderBook(buying, selling)
if ob exists:
  iter = ob.upper_bound(worseThan)
  if iter != end:
    entryIter = mEntry.find(iter.key)
    GUARD entryIter not found or deleted
      → error "invalid order book state"
    selfBest = entryIter.value.ledgerEntry()

parentBest = parent.getBestOffer(buying, selling, worseThan)

"Walk parent's offers, skipping those recorded in self"
while parentBest and (not selfBest or isBetterOffer(parentBest, selfBest)):
  if parentBest.key not in mEntry:
    → parentBest
  oe = parentBest.data.offer()
  parentBest = parent.getBestOffer(buying, selling,
                                    {oe.price, oe.offerID})
→ selfBest
```

**Calls**: [findOrderBook](#ledgertxnimplfindorderbook)

---

### LedgerTxn::Impl::getChanges

```
throwIfNotExactConsistency()
changes = []
maybeUpdateLastModifiedThenInvokeThenSeal:
  for each (key, entry) in entries:
    skip if key is not LEDGER_ENTRY

    if entry.isInit():
      emit LEDGER_ENTRY_CREATED(entry.ledgerEntry())
    else:
      previous = parent.getNewestVersion(key)
      "entry is not init, so previous must exist"
      ASSERT: previous exists

      emit LEDGER_ENTRY_STATE(previous.ledgerEntry())
      if entry.isDeleted():
        emit LEDGER_ENTRY_REMOVED(key.ledgerKey())
      else:
        emit LEDGER_ENTRY_UPDATED(entry.ledgerEntry())
→ changes
```

**Calls**: [maybeUpdateLastModifiedThenInvokeThenSeal](#ledgertxnimplmaybeupdatelastmodifiedtheninvokethenseal)

### LedgerTxn::Impl::getDelta

```
abortIfWrongThread("getDelta")
throwIfNotExactConsistency()
delta = {}
maybeUpdateLastModifiedThenInvokeThenSeal:
  for each (key, entry) in entries:
    skip if key is not LEDGER_ENTRY
    previous = parent.getNewestVersion(key)
    "Deep copy not required; getDelta seals the LedgerTxn"
    delta.entry[key] = {entry.get(), previous}
  delta.header = {*mHeader, parent.getHeader()}
→ delta
```

**Calls**: [maybeUpdateLastModifiedThenInvokeThenSeal](#ledgertxnimplmaybeupdatelastmodifiedtheninvokethenseal)

---

### LedgerTxn::Impl::getAllEntries

```
abortIfWrongThread("getAllEntries")
maybeUpdateLastModifiedThenInvokeThenSeal:
  for each (key, entry) in entries:
    skip if key is not LEDGER_ENTRY
    if entry.get() is non-null:
      if entry.isInit():
        resInit.push(entry.ledgerEntry())
      else:
        resLive.push(entry.ledgerEntry())
    else:
      resDead.push(key.ledgerKey())
swap initEntries ↔ resInit
swap liveEntries ↔ resLive
swap deadEntries ↔ resDead
```

**Calls**: [maybeUpdateLastModifiedThenInvokeThenSeal](#ledgertxnimplmaybeupdatelastmodifiedtheninvokethenseal)

### LedgerTxn::Impl::getAllTTLKeysWithoutSealing

```
abortIfWrongThread("getAllTTLKeysWithoutSealing")
throwIfNotExactConsistency()
result = set()
for each (k, v) in mEntry:
  if k is LEDGER_ENTRY and k.ledgerKey() is TTL:
    result.add(k.ledgerKey())
→ result
```

---

### LedgerTxn::Impl::getNewestVersion

```
iter = mEntry.find(key)
if iter found:
  → iter.value.get()   // may be null for DELETED
→ parent.getNewestVersion(key)
```

### LedgerTxn::Impl::getNewestVersionEntryMap

```
abortIfWrongThread("getNewestVersionEntryMap")
iter = mEntry.find(key)
if iter found:
  → (iter.value.get(), iter)
→ (parent.getNewestVersion(key), end-iterator)
```

### LedgerTxn::Impl::getNewestVersionBelowRoot

```
iter = mEntry.find(key)
if iter found:
  → (true, iter.value.get())
→ parent.getNewestVersionBelowRoot(key)
```

---

### LedgerTxn::Impl::load

```
abortIfWrongThread("load")
GUARD mIsSealed → error
GUARD mChild exists → error
GUARD key in mActive → error "Key is active"

newest = getNewestVersionEntryMap(key)
if newest.entry is null:
  → empty LedgerTxnEntry

if newest.iter found in mEntry:
  currentEntryPtr = newest.iter.value   // existing entry
else:
  currentEntryPtr = Live(new copy of newest.entry)

ASSERT: currentEntryPtr has value
impl = LedgerTxnEntry::makeSharedImpl(self, *currentEntryPtr.get())

"Set key active before constructing LedgerTxnEntry (exception safety)"
mActive.emplace(key, impl)
ltxe = LedgerTxnEntry(impl)

updateEntry(key, &newest.iter, currentEntryPtr,
            effectiveActive=true)
→ ltxe
```

**Calls**: [getNewestVersionEntryMap](#ledgertxnimplgetnewestversionentrymap) | [updateEntry](#ledgertxnimplupdateentry)

### LedgerTxn::Impl::loadWithoutRecord

```
abortIfWrongThread("loadWithoutRecord")
GUARD mIsSealed → error
GUARD mChild exists → error
GUARD key in mActive → error "Key is active"

newest = getNewestVersion(key)
if newest is null:
  → empty ConstLedgerTxnEntry

impl = ConstLedgerTxnEntry::makeSharedImpl(self, *newest)
mActive.emplace(key, impl)
ltxe = ConstLedgerTxnEntry(impl)

"If key has been recorded, refreshes order book entry.
 If not recorded, does nothing."
updateEntryIfRecorded(key, effectiveActive=true)
→ ltxe
```

**Calls**: [getNewestVersion](#ledgertxnimplgetnewestversion) | [updateEntryIfRecorded](#ledgertxnimplupdateentryifrecorded)

### LedgerTxn::Impl::loadBestOffer

```
abortIfWrongThread("loadBestOffer")
GUARD mIsSealed → error
GUARD mChild exists → error

le = getBestOffer(buying, selling)
res = le ? load(self, LedgerEntryKey(le)) : empty

"Update worst-best-offer tracking (see proof in source)"
descPtr = null
if le:
  oe = le.data.offer()
  descPtr = {oe.price, oe.offerID}
updateWorstBestOffer({buying, selling}, descPtr)

→ res
```

**Calls**: [getBestOffer](#ledgertxnimplgetbestoffer-no-worsethan) | [load](#ledgertxnimplload) | [updateWorstBestOffer](#ledgertxnimplupdateworstbestoffer)

### LedgerTxn::Impl::loadHeader

```
abortIfWrongThread("loadHeader")
GUARD mIsSealed → error
GUARD mChild exists → error
GUARD mActiveHeader exists → error "LedgerTxnHeader is active"

mActiveHeader = LedgerTxnHeader::makeSharedImpl(self, *mHeader)
→ LedgerTxnHeader(mActiveHeader)
```

### LedgerTxn::Impl::loadAllOffers

```
abortIfWrongThread("loadAllOffers")
GUARD mIsSealed → error
GUARD mChild exists → error

save previousEntries = mEntry
save previousMultiOrderBook = mMultiOrderBook
offers = getAllOffers()

offersByAccount = map(AccountID → vector(LedgerTxnEntry))
for each (key, _) in offers:
  sellerID = key.offer().sellerID
  offersByAccount[sellerID].push(load(self, key))
→ offersByAccount

on exception:
  "Rollback: swap state back"
  mEntry.swap(previousEntries)
  mMultiOrderBook.swap(previousMultiOrderBook)
```

**Calls**: [getAllOffers](#ledgertxnimplgetalloffers) | [load](#ledgertxnimplload)

### LedgerTxn::Impl::loadOffersByAccountAndAsset

```
abortIfWrongThread("loadOffersByAccountAndAsset")
GUARD mIsSealed → error
GUARD mChild exists → error

save previousEntries, previousMultiOrderBook
offers = getOffersByAccountAndAsset(accountID, asset)

res = []
for each (key, _) in offers:
  res.push(load(self, key))
→ res

on exception: swap state back
```

**Calls**: [getOffersByAccountAndAsset](#ledgertxnimplgetoffersbyaccountandasset) | [load](#ledgertxnimplload)

### LedgerTxn::Impl::loadPoolShareTrustLinesByAccountAndAsset

```
abortIfWrongThread("loadPoolShareTrustLinesByAccountAndAsset")
GUARD mIsSealed → error
GUARD mChild exists → error

save previousEntries
trustLines = getPoolShareTrustLinesByAccountAndAsset(account, asset)

res = []
for each (key, _) in trustLines:
  res.push(load(self, key))
→ res

on exception: swap state back
```

**Calls**: [getPoolShareTrustLinesByAccountAndAsset](#ledgertxnimplgetpoolsharetrustlinesbyaccountandasset) | [load](#ledgertxnimplload)

---

### LedgerTxn::Impl::rollback

```
if mChild:
  mChild.rollback()

mEntry.clear()
mRestoredEntries.hotArchive.clear()
mRestoredEntries.liveBucketList.clear()
mMultiOrderBook.clear()
mActive.clear()
mActiveHeader.reset()
mIsSealed = true

parent.rollbackChild()
```

### LedgerTxn::Impl::rollbackChild

```
mChild = null
```

---

### LedgerTxn::Impl::unsealHeader

```
GUARD not mIsSealed → error "LedgerTxn is not sealed"
GUARD mActiveHeader exists → error "LedgerTxnHeader is active"

mActiveHeader = LedgerTxnHeader::makeSharedImpl(self, *mHeader)
header = LedgerTxnHeader(mActiveHeader)
f(header.current())
```

---

### LedgerTxn::Impl::getDeltaVotes

```
abortIfWrongThread("getDeltaVotes")
deltaVotes = map(AccountID → int64)
for each (key, entry) in mEntry:
  skip if key is not LEDGER_ENTRY or not ACCOUNT

  if not entry.isDeleted():
    acc = entry.ledgerEntry().data.account()
    if acc.inflationDest set and acc.balance >= MIN_VOTES_TO_INCLUDE:
      deltaVotes[acc.inflationDest] += acc.balance

  previous = parent.getNewestVersion(key)
  if previous:
    acc = previous.ledgerEntry().data.account()
    if acc.inflationDest set and acc.balance >= MIN_VOTES_TO_INCLUDE:
      deltaVotes[acc.inflationDest] -= acc.balance

→ deltaVotes
```

### LedgerTxn::Impl::getTotalVotes

```
totalVotes = map(AccountID → int64)
for each winner in parentWinners:
  totalVotes[winner.accountID] = winner.votes
for each delta in deltaVotes:
  if delta.accountID in totalVotes or delta.voteDelta >= minVotes:
    totalVotes[delta.accountID] += delta.voteDelta
→ totalVotes
```

### LedgerTxn::Impl::enumerateInflationWinners

```
winners = []
for each (accountID, voteTotal) in totalVotes:
  if voteTotal >= minVotes:
    winners.push({accountID, voteTotal})

sort winners by:
  primary: votes descending
  secondary: strKey(accountID) descending (tie-break)

if winners.size > maxWinners:
  winners.resize(maxWinners)
→ winners
```

### LedgerTxn::Impl::getInflationWinners

```
deltaVotes = getDeltaVotes()

"Load extra winners to account for changed vote totals"
numChanged = count(deltaVotes where value != 0)
GUARD maxWinners + numChanged overflows → error
newMaxWinners = maxWinners + numChanged

"Lower minVotes threshold to find potential new winners"
maxIncrease = max(0, max of deltaVotes values)
newMinVotes = (minVotes > maxIncrease) ? minVotes - maxIncrease : 0

totalVotes = getTotalVotes(
  parent.getInflationWinners(newMaxWinners, newMinVotes),
  deltaVotes, minVotes)

→ enumerateInflationWinners(totalVotes, maxWinners, minVotes)
```

**Calls**: [getDeltaVotes](#ledgertxnimplgetdeltavotes) | [getTotalVotes](#ledgertxnimplgettotalvotes) | [enumerateInflationWinners](#ledgertxnimplenumerateinflationwinners)

---

### LedgerTxn::Impl::maybeUpdateLastModified

```
abortIfWrongThread("maybeUpdateLastModified")
GUARD mIsSealed → error
GUARD mChild exists → error

for each (key, entry) in mEntry:
  if not entry.isDeleted():
    if mShouldUpdateLastModified and
       entry.type() == LEDGER_ENTRY:
      MUTATE entry.ledgerEntry().lastModifiedLedgerSeq
             = mHeader.ledgerSeq
```

### LedgerTxn::Impl::maybeUpdateLastModifiedThenInvokeThenSeal

```
if not mIsSealed:
  maybeUpdateLastModified()
  f(mEntry)
  mMultiOrderBook.clear()
  mActive.clear()
  mActiveHeader.reset()
  mIsSealed = true
else:
  "Can't have child if sealed"
  f(mEntry)
```

**Calls**: [maybeUpdateLastModified](#ledgertxnimplmaybeupdatelastmodified)

---

### LedgerTxn::Impl::updateEntry

"Core entry-recording function; manages both mEntry and mMultiOrderBook"

```
abortIfWrongThread("updateEntry")

define recordEntry:
  "Try to insert new entry into mEntry"
  if keyHint is null or points to end:
    (localIter, inserted) = mEntry.emplace(key, lePtr)
    keyHint = &localIter

  if not inserted:
    GUARD keyHint invalid → error
    "Annihilation: INIT being deleted → erase key entirely"
    if lePtr.isDeleted() and existing.isInit():
      mEntry.erase(keyHint)
    else:
      existing.mergeFrom(lePtr)

"If not an offer, just record and return"
if key is not LEDGER_ENTRY or not OFFER:
  recordEntry()
  return

"For offers: manage order book"
if keyHint is null:
  localIter = mEntry.find(key)
  keyHint = &localIter

if existing entry found and not deleted:
  "Remove old offer from order book (assets may have changed)"
  removeFromOrderBookIfExists(existing.ledgerEntry())

"Insert new offer into order book only if live and not active"
if not lePtr.isDeleted() and not effectiveActive:
  oe = lePtr.ledgerEntry().data.offer()
  mMultiOrderBook[oe.buying][oe.selling]
    .emplace({oe.price, oe.offerID}, key.ledgerKey())

recordEntry()
```

**Calls**: [mergeFrom](#ledgerentryptrsmergefrom) | [removeFromOrderBookIfExists](#ledgertxnimplremovefromorderbookifexists)

### LedgerTxn::Impl::updateEntryIfRecorded

```
abortIfWrongThread("updateEntryIfRecorded")
"Optimization: only offers need order book refresh"
if key is not LEDGER_ENTRY or not OFFER:
  return

entryIter = mEntry.find(key)
"Only update if key is in mEntry (loadWithoutRecord may skip)"
if entryIter found:
  updateEntry(key, &entryIter, entryIter.value, effectiveActive)
```

**Calls**: [updateEntry](#ledgertxnimplupdateentry)

---

### LedgerTxn::Impl::removeFromOrderBookIfExists

```
abortIfWrongThread("removeFromOrderBookIfExists")
oe = le.data.offer()
"Navigate mMultiOrderBook[buying][selling] and erase the offer"
"Clean up empty inner maps"
mobIterBuying = mMultiOrderBook.find(oe.buying)
if found:
  mobIterSelling = mobIterBuying.find(oe.selling)
  if found:
    obIter = mobSelling.find({oe.price, oe.offerID})
    if found:
      mobSelling.erase(obIter)
      if mobSelling.empty:
        mobBuying.erase(mobIterSelling)
        if mobBuying.empty:
          mMultiOrderBook.erase(mobIterBuying)
```

### LedgerTxn::Impl::findOrderBook

```
abortIfWrongThread("findOrderBook")
mobIterBuying = mMultiOrderBook.find(buying)
if found:
  mobIterSelling = mobIterBuying.find(selling)
  if found:
    → &mobSelling
→ null
```

### Helper: isWorseThan

```
→ rhs is non-null and (lhs is null or isBetterOffer(rhs, lhs))
```

### LedgerTxn::Impl::updateWorstBestOffer

```
abortIfWrongThread("updateWorstBestOffer")
"Update mWorstBestOffer if:
 - assets not in map, or
 - offerDesc is worse than current"
iter = mWorstBestOffer.find(assets)
if iter not found or isWorseThan(offerDesc, iter.value):
  mWorstBestOffer[assets] = offerDesc
```

### LedgerTxn::Impl::forAllWorstBestOffers

```
for each (assetPair, desc) in mWorstBestOffer:
  proc(assetPair.buying, assetPair.selling, desc)
```

---

### LedgerTxn::Impl::hasSponsorshipEntry

```
abortIfWrongThread("hasSponsorshipEntry")
throwIfNotExactConsistency()
throwIfChild()

for each (key, _) in mEntry:
  if key.type() is SPONSORSHIP or SPONSORSHIP_COUNTER:
    → true
→ false
```

### LedgerTxn::Impl::prepareNewObjects

```
abortIfWrongThread("prepareNewObjects")
newSize = mEntry.size() + s  // clamped at size_t max
mEntry.reserve(newSize)
```

---

### LedgerTxn::Impl::prefetch

```
→ parent.prefetch(keys)
```

### LedgerTxn::Impl::getPrefetchHitRate

```
→ parent.getPrefetchHitRate()
```

---

## LedgerTxnRoot

### LedgerTxnRoot::Impl::constructor

```
mMaxBestOffersBatchSize = min(
  max(prefetchBatchSize, MIN_BEST_OFFERS_BATCH_SIZE),
  getMaxOffersToCross())
mHeader = new LedgerHeader()
mEntryCache = cache(entryCacheSize)
mBulkLoadBatchSize = prefetchBatchSize
mChild = null
```

### LedgerTxnRoot::Impl::addChild

```
"Will call abortIfWrongThread"
mThreadInvariant.setActiveThread()
throwIfChild()

if mode == READ_WRITE_WITH_SQL_TXN:
  if app.config.parallelLedgerClose():
    mSession = new SessionWrapper("ledgerClose", db.getPool())
  mTransaction = new soci::transaction(getSession())
else:
  "Read-only: only allowed on main thread"
  ASSERT: threadIsMain()

mChild = child
```

### LedgerTxnRoot::Impl::commitChild

```
abortIfWrongThread("commitChild")
GUARD mTransaction is null
  → abort "committing child in read-only mode"

childHeader = copy of child.getHeader()
bleca = BulkLedgerEntryChangeAccumulator()

while iter has entries:
  bleca.accumulate(iter)
  advance iter
  bufferThreshold = iter ? LEDGER_ENTRY_BATCH_COMMIT_SIZE : 0
  bulkApply(bleca, bufferThreshold, cons)

"Clear prepared statement cache before commit (SQLite WAL)"
app.database.clearPreparedStatementCache(session)
mTransaction.commit()

"Clear all caches"
mBestOffers.clear()
mEntryCache.clear()
mTransaction.reset()
mSession.reset()
swap mHeader with childHeader
mChild = null
mPrefetchHits = 0
mPrefetchMisses = 0
mSearchableBucketListSnapshot.reset()
mThreadInvariant.clearActiveThread()
```

**Calls**: [bulkApply](#ledgertxnrootimplbulkapply)

### BulkLedgerEntryChangeAccumulator::accumulate

```
"Only LEDGER_ENTRY types go to SQL"
if key.type() != LEDGER_ENTRY → false

"Skip types supported by BucketListDB"
type = key.ledgerKey().type()
if not LiveBucketIndex::typeNotSupported(type) → false

ASSERT: type == OFFER
"Sort into upsert or delete buffers"
if iter.entryExists():
  offersToUpsert.push(iter)
else:
  offersToDelete.push(iter)
→ true
```

### LedgerTxnRoot::Impl::bulkApply

```
if upsertOffers.size > threshold:
  bulkUpsertOffers(upsertOffers)
  upsertOffers.clear()
if deleteOffers.size > threshold:
  bulkDeleteOffers(deleteOffers, cons)
  deleteOffers.clear()
```

---

### LedgerTxnRoot::Impl::rollbackChild

```
abortIfWrongThread("rollbackChild")
if mTransaction:
  mTransaction.rollback()
  mTransaction.reset()
  if mSession:
    app.database.clearPreparedStatementCache(session)
    mSession.reset()

mChild = null
mPrefetchHits = 0
mPrefetchMisses = 0
mSearchableBucketListSnapshot.reset()
mThreadInvariant.clearActiveThread()
```

---

### LedgerTxnRoot::Impl::getNewestVersion

```
"Only LEDGER_ENTRY types in SQL database"
if gkey.type() != LEDGER_ENTRY → null

key = gkey.ledgerKey()
if mEntryCache.exists(key):
  → getFromEntryCache(key)

"Cache miss"
entry = null
if InMemorySorobanState::isInMemoryType(key):
  entry = mInMemorySorobanState.get(key)
else if not allBucketsInMemory and key is OFFER:
  entry = loadOffer(key)
else:
  entry = bucketListSnapshot.load(key)

putInEntryCache(key, entry, IMMEDIATE)
if entry → InternalLedgerEntry(entry)
else → null
```

**Calls**: [getFromEntryCache](#ledgertxnrootimplgetfromentrycache) | [putInEntryCache](#ledgertxnrootimplputinentrycache)

### LedgerTxnRoot::getNewestVersionBelowRoot

```
→ (false, null)
```

---

### LedgerTxnRoot::Impl::getBestOffer

"Cached batch-loading best offer algorithm"

```
cached = getFromBestOffers(buying, selling)
offers = cached.bestOffers

"Batch-load until an offer worse than *worseThan is found"
initialSize = offers.size()
iter = findIncludedOffer(offers.begin, offers.end, worseThan)
while iter == end and not cached.allLoaded:
  iter = loadNextBestOffersIntoCache(cached, buying, selling)
  iter = findIncludedOffer(iter, offers.end, worseThan)

"Prefetch associated accounts and trust lines for new offers"
if offers.size != initialSize:
  populateEntryCacheFromBestOffers(iter, offers.end)

if iter != end:
  ASSERT: not worseThan or isBetterOffer(*worseThan, *iter)

  "Check if accounts/trustlines missing in cache; batch load if so"
  if not newOffersLoaded and
     areEntriesMissingInCacheForOffer(iter.data.offer()):
    populateEntryCacheFromBestOffers(iter, min(iter+batch, end))

  putInEntryCache(LedgerEntryKey(iter), iter, IMMEDIATE)
  → iter as LedgerEntry
→ null
```

**Calls**: [getFromBestOffers](#ledgertxnrootimplgetfrombestoffers) | [loadNextBestOffersIntoCache](#ledgertxnrootimplloadnextbestoffersintocache) | [populateEntryCacheFromBestOffers](#ledgertxnrootimplpopulateentrycachefrombestoffers) | [areEntriesMissingInCacheForOffer](#ledgertxnrootimplareentriesmissingincacheforoffer)

### Helper: findIncludedOffer

```
if worseThan:
  iter = upper_bound(begin, end, *worseThan, isBetterOffer)
→ iter
```

### LedgerTxnRoot::Impl::loadNextBestOffersIntoCache

```
offers = cached.bestOffers
if cached.allLoaded → offers.end

BATCH_SIZE = min(mMaxBestOffersBatchSize,
                 max(MIN_BEST_OFFERS_BATCH_SIZE, offers.size()))

if offers.empty:
  iter = loadBestOffers(offers, buying, selling, BATCH_SIZE)
else:
  oe = offers.back().data.offer()
  iter = loadBestOffers(offers, buying, selling,
                        {oe.price, oe.offerID}, BATCH_SIZE)

cached.allLoaded = distance(iter, end) < BATCH_SIZE
→ iter
```

### LedgerTxnRoot::Impl::populateEntryCacheFromBestOffers

```
toPrefetch = set()
for each offer in [iter, end):
  oe = offer.data.offer()
  toPrefetch.add(accountKey(oe.sellerID))
  if oe.buying is not NATIVE:
    toPrefetch.add(trustlineKey(oe.sellerID, oe.buying))
  if oe.selling is not NATIVE:
    toPrefetch.add(trustlineKey(oe.sellerID, oe.selling))
prefetch(toPrefetch)
```

### LedgerTxnRoot::Impl::areEntriesMissingInCacheForOffer

```
if accountKey(oe.sellerID) not in mEntryCache → true
if oe.buying is not NATIVE and
   trustlineKey(oe.sellerID, oe.buying) not in mEntryCache → true
if oe.selling is not NATIVE and
   trustlineKey(oe.sellerID, oe.selling) not in mEntryCache → true
→ false
```

---

### LedgerTxnRoot::Impl::prefetch

```
"Skip if all buckets in memory"
if app.config.allBucketsInMemory() → 0

"Soroban/TTL keys cannot be prefetched from disk"
for each key in keys:
  GUARD isSorobanEntry(key) or key is TTL
    → error "Soroban keys cannot be prefetched"

keysToSearch = set()
for each key in keys:
  if key not in mEntryCache:
    keysToSearch.add(key)

blLoad = bucketListSnapshot.loadKeys(keysToSearch, "prefetch")
for each (key, entry) in populateLoadedEntries(keysToSearch, blLoad):
  putInEntryCache(key, entry, PREFETCH)
  total++
→ total
```

---

### LedgerTxnRoot::Impl::getFromEntryCache

```
cached = mEntryCache.get(key)
if cached.type == PREFETCH:
  mPrefetchHits++
if cached.entry → InternalLedgerEntry(cached.entry)
else → null

on exception: mEntryCache.clear()
```

### LedgerTxnRoot::Impl::putInEntryCache

```
mEntryCache.put(key, {entry, type})
on exception: mEntryCache.clear()
```

### LedgerTxnRoot::Impl::getFromBestOffers

```
offersKey = {buying, selling}
it = mBestOffers.find(offersKey)
if found → it.value
"Create empty entry"
emptyPtr = new BestOffersEntry({[], allLoaded=false})
mBestOffers[offersKey] = emptyPtr
→ emptyPtr

on exception: mBestOffers.clear()
```

---

### LedgerTxnRoot::Impl::getAllOffers

```
offers = loadAllOffers()   // SQL
offersByKey = map()
for each offer in offers:
  offersByKey[LedgerEntryKey(offer)] = offer
→ offersByKey
```

### LedgerTxnRoot::Impl::getOffersByAccountAndAsset

```
offers = loadOffersByAccountAndAsset(account, asset)  // SQL
toPrefetch = set()
res = map()
for each offer in offers:
  key = LedgerEntryKey(offer)
  res[key] = offer
  putInEntryCache(key, offer, IMMEDIATE)
  "Prefetch seller's trust lines for non-native assets"
  oe = offer.data.offer()
  if oe.buying is not NATIVE:
    toPrefetch.add(trustlineKey(oe.sellerID, oe.buying))
  if oe.selling is not NATIVE:
    toPrefetch.add(trustlineKey(oe.sellerID, oe.selling))
prefetch(toPrefetch)
→ res
```

### LedgerTxnRoot::Impl::getPoolShareTrustLinesByAccountAndAsset

```
trustLines = bucketListSnapshot
  .loadPoolShareTrustLinesByAccountAndAsset(account, asset)
res = map()
for each tl in trustLines:
  key = LedgerEntryKey(tl)
  res[key] = tl
  putInEntryCache(key, tl, IMMEDIATE)
→ res
```

### LedgerTxnRoot::Impl::getInflationWinners

```
→ bucketListSnapshot.loadInflationWinners(maxWinners, minVotes)
```

### LedgerTxnRoot::Impl::countOffers

```
throwIfChild()
→ SQL: SELECT COUNT(*) FROM offers
       WHERE lastmodified >= ledgers.first
       AND lastmodified < ledgers.limit()
```

### LedgerTxnRoot::Impl::deleteOffersModifiedOnOrAfterLedger

```
throwIfChild()
mEntryCache.clear()
mBestOffers.clear()
SQL: DELETE FROM offers WHERE lastmodified >= ledger
```

### LedgerTxnRoot::Impl::getRestoredHotArchiveKeys

```
"Root has no restored entries on disk"
throwIfChild()
→ empty map
```

### LedgerTxnRoot::Impl::getRestoredLiveBucketListKeys

```
"Root has no restored entries on disk"
throwIfChild()
→ empty map
```

### LedgerTxnRoot::Impl::getPrefetchHitRate

```
if mPrefetchMisses == 0 and mPrefetchHits == 0 → 0.0
→ hits / (misses + hits)
```

---

### ThreadInvariant::constructor

```
mThreadID = current thread
mActiveThreadIdSet = false
```

### ThreadInvariant::abortIfWrongThread

```
lock(mThreadInvariantMutex)
if mActiveThreadIdSet and mThreadID != currentThread:
  → abort "called from wrong thread"
```

### ThreadInvariant::setActiveThread

```
lock(mThreadInvariantMutex)
abortIfWrongThread()
mThreadID = current thread
mActiveThreadIdSet = true
```

### ThreadInvariant::clearActiveThread

```
lock(mThreadInvariantMutex)
abortIfWrongThread()
mActiveThreadIdSet = false
```

---

### LedgerTxnRoot::Impl::getSearchableLiveBucketListSnapshot

```
if mSearchableBucketListSnapshot is null:
  mSearchableBucketListSnapshot =
    app.getBucketManager()
      .getBucketSnapshotManager()
      .copySearchableLiveBucketListSnapshot()
→ *mSearchableBucketListSnapshot
```

---

## EntryIterator (thin wrapper)

### EntryIterator::advance

```
getImpl().advance()
```

### EntryIterator::operator bool

```
→ not getImpl().atEnd()
```

### EntryIterator::entry / entryPtr / entryExists / key

```
→ delegates to getImpl()
```

### EntryIteratorImpl::advance / atEnd / entry / entryPtr / entryExists / key

```
advance: ++mIter
atEnd: mIter == mEnd
entry: mIter.value (dereferenced)
entryPtr: mIter.value (LedgerEntryPtr)
entryExists: not mIter.value.isDeleted()
key: mIter.key
```

---

## Summary

| Metric         | Source | Pseudocode |
|----------------|--------|------------|
| Lines (logic)  | ~3300  | ~680       |
| Functions      | ~95    | ~70        |

NOTE: Source line count excludes includes, blank lines, debug-only code,
and test code. Function count excludes trivial forwarding wrappers
(LedgerTxn→Impl delegation), test-only functions, and operator
overloads.
