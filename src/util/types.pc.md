## Pseudocode: stellar-core/src/util/types.cpp

Core type utilities: ledger key extraction from entries,
asset validation, hash operations, balance arithmetic,
price comparison, and string helpers.

CONST LIQUIDITY_POOL_FEE_V18 = 30  // basis points

### LedgerEntryKey

```
type = entry.data.type()
key = new LedgerKey(type)

switch type:
  ACCOUNT:
    key.accountID = data.account.accountID
  TRUSTLINE:
    key.accountID = data.trustLine.accountID
    key.asset = data.trustLine.asset
  OFFER:
    key.sellerID = data.offer.sellerID
    key.offerID = data.offer.offerID
  DATA:
    key.accountID = data.data.accountID
    key.dataName = data.data.dataName
  CLAIMABLE_BALANCE:
    key.balanceID =
      data.claimableBalance.balanceID
  LIQUIDITY_POOL:
    key.liquidityPoolID =
      data.liquidityPool.liquidityPoolID
  CONTRACT_DATA:
    key.contract = data.contractData.contract
    key.key = data.contractData.key
    key.durability = data.contractData.durability
  CONTRACT_CODE:
    key.hash = data.contractCode.hash
  CONFIG_SETTING:
    key.configSettingID =
      data.configSetting.configSettingID()
  TTL:
    key.keyHash = data.ttl.keyHash
  default:
    abort

→ key
```

### isZero

```
for each byte in b:
  if byte != 0:
    → false
→ true
```

### operator^= (Hash)

```
for each position i:
  l[i] = l[i] XOR r[i]
→ l
```

### lessThanXored

```
v1 = x XOR l   (element-wise)
v2 = x XOR r   (element-wise)
→ v1 < v2
```

### isStringValid

```
for each character c in str:
  if not isAsciiNonControl(c):
    → false
→ true
```

### isPoolShareAssetValid (Asset)

```
→ error "ASSET_TYPE_POOL_SHARE is not a
         valid Asset type"
```

### isPoolShareAssetValid (TrustLineAsset)

```
@version(>=18):
  → true
@version(<18):
  → false
```

### isPoolShareAssetValid (ChangeTrustAsset)

```
@version(<18):
  → false
@version(>=18):
  cp = asset.liquidityPool.constantProduct
  → isAssetValid(cp.assetA, version)
    and isAssetValid(cp.assetB, version)
    and cp.assetA < cp.assetB
    and cp.fee == LIQUIDITY_POOL_FEE_V18
```

**Calls**: [`isAssetValid`](#isassetvalid)

### isAssetValid

```
if type == NATIVE:
  → true

if type == CREDIT_ALPHANUM4:
  code = cur.alphaNum4.assetCode
  zeros = false
  onechar = false
  for each byte b in code:
    if b == 0:
      zeros = true
    else if zeros:
      "zeros can only be trailing"
      → false
    else:
      if b > 0x7F or not isAsciiAlphaNumeric(b):
        → false
      onechar = true
  → onechar

if type == CREDIT_ALPHANUM12:
  code = cur.alphaNum12.assetCode
  zeros = false
  charcount = 0
  for each byte b in code:
    if b == 0:
      zeros = true
    else if zeros:
      "zeros can only be trailing"
      → false
    else:
      if b > 0x7F or not isAsciiAlphaNumeric(b):
        → false
      charcount += 1
  → charcount > 4

if type == POOL_SHARE:
  → isPoolShareAssetValid(cur, version)

→ false
```

**Calls**: [`isPoolShareAssetValid`](#ispoolshareassetvalid-changettrustasset)

### compareAsset

```
GUARD first.type() != second.type() → false
if type == NATIVE:
  → true
if type == CREDIT_ALPHANUM4:
  → first.issuer == second.issuer
    and first.assetCode == second.assetCode
if type == CREDIT_ALPHANUM12:
  → first.issuer == second.issuer
    and first.assetCode == second.assetCode
→ false
```

### unsignedToSigned (uint32)

```
GUARD v > INT32_MAX
  → error "unsigned-to-signed overflow"
→ v as int32
```

### unsignedToSigned (uint64)

```
GUARD v > INT64_MAX
  → error "unsigned-to-signed overflow"
→ v as int64
```

### formatSize

```
suffixes = ["B", "KB", "MB", "GB"]
dsize = size as double
i = 0
while dsize >= 1024 and i < suffixes.len - 1:
  dsize /= 1024
  i += 1
→ format("{:.2f}{}", dsize, suffixes[i])
```

### addBalance

```
ASSERT: balance >= 0
ASSERT: maxBalance >= 0

GUARD delta == 0               → true

"equivalent to (balance + delta) < 0,
 without undefined behavior"
GUARD delta < -balance         → false

GUARD maxBalance - balance < delta → false

MUTATE balance += delta
→ true
```

### iequals

```
GUARD a.size() != b.size()     → false
for each position i:
  if toLower(a[i]) != toLower(b[i]):
    → false
→ true
```

### operator>= (Price)

"Cross-multiply using 128-bit to avoid overflow"

```
ASSERT: a.n >= 0, a.d >= 0
ASSERT: b.n >= 0, b.d >= 0
l = uint128(a.n) * uint128(b.d)
r = uint128(a.d) * uint128(b.n)
→ l >= r
```

### operator> (Price)

```
ASSERT: a.n >= 0, a.d >= 0
ASSERT: b.n >= 0, b.d >= 0
l = uint128(a.n) * uint128(b.d)
r = uint128(a.d) * uint128(b.n)
→ l > r
```

### operator== (Price)

```
→ a.n == b.n and a.d == b.d
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~280   | ~160       |
| Functions     | 17     | 17         |
