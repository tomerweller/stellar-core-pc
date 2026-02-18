## Pseudocode: stellar-core/src/main/SettingsUpgradeUtils.cpp

Constructs Soroban transactions for uploading,
creating, restoring, and invoking a config upgrade
contract that writes network settings.

### getWasmRestoreTx

```
function getWasmRestoreTx(publicKey, seqNum,
    addResourceFee):
  tx = new TransactionEnvelope(ENVELOPE_TYPE_TX)
  tx.sourceAccount = publicKey
  tx.seqNum = seqNum
  tx.cond = PRECOND_NONE
  tx.memo = MEMO_NONE

  op = RestoreFootprint operation

  wasm = rust_bridge.get_write_bytes()
  contractCodeKey.type = CONTRACT_CODE
  contractCodeKey.hash = sha256(wasm)

  resources.footprint.readWrite = [contractCodeKey]
  resources.instructions = 0
  resources.diskReadBytes = 2000
  resources.writeBytes = 2000

  tx.sorobanData.resources = resources
  tx.sorobanData.resourceFee =
    55_000_000 + addResourceFee
  tx.fee = 100_000_000 + resourceFee

  → (txEnv, contractCodeKey)
```

### getUploadTx

```
function getUploadTx(publicKey, seqNum,
    addResourceFee):
  tx = new TransactionEnvelope(ENVELOPE_TYPE_TX)
  tx.sourceAccount = publicKey
  tx.seqNum = seqNum
  tx.cond = PRECOND_NONE
  tx.memo = MEMO_NONE

  op = InvokeHostFunction(UPLOAD_CONTRACT_WASM)
  op.wasm = rust_bridge.get_write_bytes()

  contractCodeKey.type = CONTRACT_CODE
  contractCodeKey.hash = sha256(op.wasm)

  resources.footprint.readWrite = [contractCodeKey]
  resources.instructions = 2_000_000
  resources.diskReadBytes = 2000
  resources.writeBytes = 2000

  tx.sorobanData.resources = resources
  tx.sorobanData.resourceFee =
    55_000_000 + addResourceFee
  tx.fee = 100_000_000 + resourceFee

  → (txEnv, contractCodeKey)
```

### getCreateTx

```
function getCreateTx(publicKey, contractCodeKey,
    networkPassphrase, seqNum, addResourceFee):
  tx = new TransactionEnvelope(ENVELOPE_TYPE_TX)
  tx.sourceAccount = publicKey
  tx.seqNum = seqNum
  tx.cond = PRECOND_NONE
  tx.memo = MEMO_NONE

  idPreimage = CONTRACT_ID_PREIMAGE_FROM_ADDRESS
  idPreimage.address = publicKey
  idPreimage.salt = random()

  fullPreImage.type = ENVELOPE_TYPE_CONTRACT_ID
  fullPreImage.contractIDPreimage = idPreimage
  fullPreImage.networkID = sha256(networkPassphrase)
  contractID = sha256(fullPreImage)

  op = InvokeHostFunction(CREATE_CONTRACT)
  op.contractIDPreimage = idPreimage
  op.executable = WASM(contractCodeKey.hash)

  auth = SorobanAuth(SOURCE_ACCOUNT)
  auth.rootInvocation = createContractHostFn(
    idPreimage, WASM(contractCodeKey.hash))

  contractSourceRefKey.type = CONTRACT_DATA
  contractSourceRefKey.contract = contractID
  contractSourceRefKey.key =
    SCV_LEDGER_KEY_CONTRACT_INSTANCE
  contractSourceRefKey.durability = PERSISTENT

  resources.footprint.readOnly = [contractCodeKey]
  resources.footprint.readWrite =
    [contractSourceRefKey]
  resources.instructions = 2_000_000
  resources.diskReadBytes = 2000
  resources.writeBytes = 120

  tx.sorobanData.resources = resources
  tx.sorobanData.resourceFee =
    15_000_000 + addResourceFee
  tx.fee = 25_000_000 + resourceFee

  → (txEnv, contractSourceRefKey, contractID)
```

### validateConfigUpgradeSet

```
function validateConfigUpgradeSet(upgradeSet):
  for each entry in upgradeSet.updatedEntry:
    if entry is CONFIG_SETTING_CONTRACT_LEDGER_COST:
      GUARD rentFeeGrowthFactor > 50_000
        → error "Invalid contractLedgerCost"

    if entry is CONFIG_SETTING_STATE_ARCHIVAL:
      "1048576 is our current phase1 scan size"
      GUARD evictionScanSize > 1048576
        → error "Invalid evictionScanSize"
```

### getInvokeTx

```
function getInvokeTx(publicKey, contractCodeKey,
    contractSourceRefKey, contractID,
    upgradeSet, seqNum, addResourceFee):

  validateConfigUpgradeSet(upgradeSet)

  tx = new TransactionEnvelope(ENVELOPE_TYPE_TX)
  tx.sourceAccount = publicKey
  tx.seqNum = seqNum
  tx.cond = PRECOND_NONE
  tx.memo = MEMO_NONE

  op = InvokeHostFunction(INVOKE_CONTRACT)
  op.contractAddress = contractID
  op.functionName = "write"
  op.args = [SCV_BYTES(xdr_serialize(upgradeSet))]

  upgradeSetBytes = xdr_serialize(upgradeSet)
  upgradeHash = sha256(upgradeSetBytes)

  upgradeLedgerKey.type = CONTRACT_DATA
  upgradeLedgerKey.durability = TEMPORARY
  upgradeLedgerKey.contract = contractID
  upgradeLedgerKey.key = SCV_BYTES(upgradeHash)

  resources.footprint.readOnly =
    [contractSourceRefKey, contractCodeKey]
  resources.footprint.readWrite = [upgradeLedgerKey]
  resources.instructions = 2_000_000
  resources.diskReadBytes = wasm_size + 300
  resources.writeBytes = upgradeSetBytes.size + 200

  tx.sorobanData.resources = resources
  tx.sorobanData.resourceFee =
    95_000_000 + addResourceFee
  tx.fee = 100_000_000 + resourceFee

  key.contentHash = upgradeHash
  key.contractID = contractID

  → (txEnv, key)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 275    | 134        |
| Functions     | 5      | 5          |
