## Pseudocode: stellar-core/src/util/XDRCereal.cpp

JSON serialization overrides for Stellar XDR types using
the Cereal library. Converts public keys, addresses, and
asset types to human-readable JSON representations.

### cereal_override (PublicKey)

```
str_key = toStrKey(public_key)
archive(str_key, field)
```

### cereal_override (SCAddress)

```
switch addr.type():
  SC_ADDRESS_TYPE_CONTRACT:
    str = toStrKey(STRKEY_CONTRACT,
      addr.contractId)
    archive(str, field)

  SC_ADDRESS_TYPE_ACCOUNT:
    str = toStrKey(addr.accountId)
    archive(str, field)

  SC_ADDRESS_TYPE_MUXED_ACCOUNT:
    start node(field)
    archive(addr.muxedAccount.id, "id")
    archive(
      binToHex(addr.muxedAccount.ed25519),
      "ed25519")
    finish node

  SC_ADDRESS_TYPE_CLAIMABLE_BALANCE:
    cbID = addr.claimableBalanceId
    if cbID.type == V0:
      archive(binToHex(cbID.v0), field)

  SC_ADDRESS_TYPE_LIQUIDITY_POOL:
    archive(
      binToHex(addr.liquidityPoolId), field)

  default:
    archive("Unknown(" + type_id + ")", field)
```

### cereal_override (ConfigUpgradeSetKey)

```
start node(field)
archive(
  toStrKey(STRKEY_CONTRACT, key.contractID),
  "contractID")
archive(key.contentHash, "contentHash")
finish node
```

### cereal_override (MuxedAccount)

```
switch muxedAccount.type():
  KEY_TYPE_ED25519:
    archive(
      toStrKey(toAccountID(muxedAccount)),
      field)

  KEY_TYPE_MUXED_ED25519:
    archive tuple(field):
      "id": muxedAccount.med25519.id
      "accountID": toStrKey(
        toAccountID(muxedAccount))

  default:
    "this would be a bug"
    abort
```

### cerealPoolAsset (Asset)

```
archive("INVALID", field)
```

### cerealPoolAsset (TrustLineAsset)

```
cereal_override(asset.liquidityPoolID, field)
```

### cerealPoolAsset (ChangeTrustAsset)

```
cp = asset.liquidityPool.constantProduct
start node(field)
archive(cp.assetA, "assetA")
archive(cp.assetB, "assetB")
archive(cp.fee, "fee")
finish node
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~110   | ~60        |
| Functions     | 7      | 7          |
