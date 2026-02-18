## Pseudocode: stellar-core/src/ledger/LedgerTxnOfferSQL.cpp

SQL persistence layer for offer ledger entries. Provides single-key load,
bulk load, best-offer queries (ordered by price then offerID for fairness),
bulk upsert, bulk delete, and schema creation. All queries use the `offers`
table with primary key on `offerid` and a composite index on
`(sellingasset, buyingasset, price, offerid)`.

---

### loadOffer

```
GUARD offerID < 0 → null

actIDStrKey = toStrKey(key.offer.sellerID)

SQL: SELECT ... FROM offers
     WHERE sellerid = :id AND offerid = :offerid

offers = loadOffers(prep)
→ if offers is empty: null
  else: offers[0]
```

### loadAllOffers

```
SQL: SELECT ... FROM offers
offers = loadOffers(prep)
→ offers
```

### loadBestOffers (initial page)

"price is an approximation of the actual n/d"
"(truncated math, 15 digits)"
"ordering by offerid gives precedence to older"
"offers for fairness"

```
buyingAsset  = base64(serialize(buying))
sellingAsset = base64(serialize(selling))

SQL: SELECT ... FROM offers
     WHERE sellingasset = :v1
       AND buyingasset = :v2
     ORDER BY price, offerid
     LIMIT :n

→ loadOffers(prep, offers)
```

NOTE: Returns iterator to first newly-loaded element
in the deque.

### loadBestOffers (continuation, worseThan)

"ManageOffer and related operations won't work"
"correctly with an offerID equal to or exceeding"
"INT64_MAX, so there is no reason to support it here."

```
GUARD worseThan.offerID == INT64_MAX
  → error "maximum offerID encountered"

worseThanPrice = worseThan.price.n / worseThan.price.d
  (floating point)
worseThanOfferID = worseThan.offerID + 1

SQL:
  WITH r1 AS (
    SELECT ... FROM offers
    WHERE sellingasset = :v1
      AND buyingasset = :v2
      AND price > :worseThanPrice
    ORDER BY price, offerid
    LIMIT :n
  ),
  r2 AS (
    SELECT ... FROM offers
    WHERE sellingasset = :v5
      AND buyingasset = :v6
      AND price = :worseThanPrice
      AND offerid >= :worseThanOfferID
    ORDER BY price, offerid
    LIMIT :n
  )
  SELECT ... FROM (r1 UNION ALL r2)
  ORDER BY price, offerid
  LIMIT :n

→ loadOffers(prep, offers)
```

NOTE: Two-part query: r1 gets strictly worse prices,
r2 gets same price but later offerID. UNION ALL then
re-sorts and limits.

### Helper: isBetterOffer

"The order induced by this function must match the"
"order used in the SQL query for loadBestOffers above."

```
isBetterOffer(lhs_desc, rhs_desc):
  lhsPrice = lhs.price.n / lhs.price.d (float)
  rhsPrice = rhs.price.n / rhs.price.d (float)
  if lhsPrice < rhsPrice: → true
  if lhsPrice == rhsPrice: → lhs.offerID < rhs.offerID
  → false

isBetterOffer(desc, entry):
  → isBetterOffer(desc, {entry.price, entry.offerID})

isBetterOffer(lhsEntry, rhsEntry):
  ASSERT: lhs.buying == rhs.buying
  ASSERT: lhs.selling == rhs.selling
  → isBetterOffer(
      {lhs.price, lhs.offerID},
      {rhs.price, rhs.offerID})
```

### loadOffersByAccountAndAsset

"Currently only used in AllowTrustOpFrame, which"
"means the asset parameter will never satisfy"
"asset.type() == ASSET_TYPE_NATIVE."

```
GUARD asset.type == NATIVE
  → error "Invalid asset type"

accountStr = toStrKey(accountID)
assetStr = base64(serialize(asset))

SQL: SELECT ... FROM offers
     WHERE sellerid = :v1
       AND (sellingasset = :v2 OR buyingasset = :v3)

"v2 == v3 but positional parameters are faster"
→ loadOffers(prep)
```

### Helper: processAsset

```
decode base64 → opaque bytes
deserialize XDR → Asset
→ asset
```

### Helper: loadOffersHelper

```
bind output columns: sellerID, offerID,
  sellingAsset, buyingAsset, amount,
  price.n, price.d, flags, lastModified,
  extension, ledgerExtension

execute query
n = 0
while got_data:
  n += 1
  append new LedgerEntry to offers
  le.data.type = OFFER
  oe.sellerID = fromStrKey(actIDStrKey)
  oe.offerID = offerID
  oe.selling = processAsset(sellingAsset)
  oe.buying = processAsset(buyingAsset)
  oe.amount = amount
  oe.price = price
  oe.flags = flags
  le.lastModifiedLedgerSeq = lastModified
  decode extension → oe.ext
  decode ledgerExtension → le.ext
  fetch next row

→ iterator to (end - n)
  "points to first newly-loaded element"
```

---

### BulkUpsertOffersOperation

```
accumulateEntry(entry):
  ASSERT: entry.data.type == OFFER
  serialize all offer fields to parallel vectors:
    sellerIDs, offerIDs, sellingAssets, buyingAssets,
    amounts, priceNs, priceDs,
    prices (float = n/d), flags, lastModifieds,
    extensions, ledgerExtensions

doSociGenericOperation():
  SQL: INSERT INTO offers (...)
       VALUES (:v1...:v12)
       ON CONFLICT (offerid) DO UPDATE SET
         sellerid = excluded.sellerid, ...
  execute
  GUARD affected_rows != offerIDs.size
    → error "Could not update data in SQL"
```

NOTE: Postgres path uses `unnest(:v::TYPE[])` with
PG array marshalling. SQLite path uses generic SOCI
binding. Both paths use `ON CONFLICT ... DO UPDATE`.

### BulkDeleteOffersOperation

```
constructor(entries):
  for each entry:
    ASSERT: entry does not exist (is a deletion)
    ASSERT: key.type == LEDGER_ENTRY
    ASSERT: key.ledgerKey.type == OFFER
    collect offer.offerID

doSociGenericOperation():
  SQL: DELETE FROM offers WHERE offerid = :id
  execute
  GUARD affected_rows != offerIDs.size
    AND consistency == EXACT
    → error "Could not update data in SQL"
```

NOTE: Postgres path uses `unnest(:ids::BIGINT[])` with
`DELETE ... WHERE offerid IN (SELECT * FROM r)`.

### bulkUpsertOffers

```
op = BulkUpsertOffersOperation(db, entries, session)
db.doDatabaseTypeSpecificOperation(session, op)
```

### bulkDeleteOffers

```
op = BulkDeleteOffersOperation(db, cons, entries, session)
db.doDatabaseTypeSpecificOperation(session, op)
```

---

### BulkLoadOffersOperation

```
constructor(keys):
  for each key:
    ASSERT: key.type == OFFER
    if key.offer.offerID >= 0:
      collect offerID

executeAndFetch(st):
  bind output columns (same as loadOffersHelper)
  execute
  while got_data:
    build LedgerEntry with offer data
    fetch next row
  → vector of LedgerEntry
```

NOTE: SQLite path uses `carray()` table-valued function
for `WHERE offerid IN carray(?, ?, 'int64')`. Postgres
path uses `unnest(:v1::BIGINT[])`.

### bulkLoadOffers

```
GUARD keys is empty → empty map
op = BulkLoadOffersOperation(db, keys, session)
results = db.doDatabaseTypeSpecificOperation(session, op)
→ populateLoadedEntries(keys, results)
```

**Calls**: `populateLoadedEntries`

---

### dropOffers

```
GUARD has child → error (throwIfChild)
clear mEntryCache
clear mBestOffers

SQL: DROP TABLE IF EXISTS offers

SQL: CREATE TABLE offers (
  sellerid     VARCHAR(56) NOT NULL,
  offerid      BIGINT NOT NULL CHECK (>= 0) PK,
  sellingasset TEXT NOT NULL,
  buyingasset  TEXT NOT NULL,
  amount       BIGINT NOT NULL CHECK (>= 0),
  pricen       INT NOT NULL,
  priced       INT NOT NULL,
  price        DOUBLE PRECISION NOT NULL,
  flags        INT NOT NULL,
  lastmodified INT NOT NULL,
  extension    TEXT NOT NULL,
  ledgerext    TEXT NOT NULL
)

CREATE INDEX bestofferindex
  ON offers (sellingasset, buyingasset, price, offerid)

CREATE INDEX offerbyseller
  ON offers (sellerid)

if Postgres:
  ALTER columns to use COLLATE "C"
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 853    | ~210       |
| Functions     | 18     | 15         |

SQL persistence for offers with three query patterns: single-key
load (by sellerID+offerID), best-offer pagination (by price,offerID),
and account+asset search. Bulk operations use database-specific
strategies (carray for SQLite, unnest for Postgres). The
`bestofferindex` on (sellingasset, buyingasset, price, offerid)
directly supports the ORDER BY in loadBestOffers.
