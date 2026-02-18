## Pseudocode: ledger/NetworkConfig.cpp

Soroban network configuration management: initial config entry creation per protocol version,
config validation, loading config from ledger, cost parameter tables (CPU and memory) per
protocol version, rent fee computation, state size window management, and eviction iterator updates.

---

### Helper: createConfigSettingEntry

```
fn createConfigSettingEntry(configSetting, ltxRoot, versionToValidateAgainst):
    GUARD !isValidConfigSettingEntry(configSetting, versionToValidateAgainst)
        → error "Invalid configSettingEntry"

    entry = new LedgerEntry(type=CONFIG_SETTING, data=configSetting)
    MUTATE ledger: create entry
    commit
```

**Calls**: [isValidConfigSettingEntry](#isvalidconfigsettingentry)

---

### Helper: initialMaxContractSizeEntry

```
fn initialMaxContractSizeEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_MAX_SIZE_BYTES)
    entry.contractMaxSizeBytes = INITIAL.MAX_CONTRACT_SIZE

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        entry.contractMaxSizeBytes = TEST_OVERRIDE.MAX_CONTRACT_SIZE

    return entry
```

---

### Helper: initialMaxContractDataKeySizeEntry

```
fn initialMaxContractDataKeySizeEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_DATA_KEY_SIZE_BYTES)
    entry.contractDataKeySizeBytes = INITIAL.MAX_CONTRACT_DATA_KEY_SIZE_BYTES

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        entry.contractDataKeySizeBytes = TEST_OVERRIDE.MAX_CONTRACT_DATA_KEY_SIZE_BYTES

    return entry
```

---

### Helper: initialMaxContractDataEntrySizeEntry

```
fn initialMaxContractDataEntrySizeEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_DATA_ENTRY_SIZE_BYTES)
    entry.contractDataEntrySizeBytes = INITIAL.MAX_CONTRACT_DATA_ENTRY_SIZE_BYTES

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        entry.contractDataEntrySizeBytes = TEST_OVERRIDE.MAX_CONTRACT_DATA_ENTRY_SIZE_BYTES

    return entry
```

---

### Helper: initialContractComputeSettingsEntry

```
fn initialContractComputeSettingsEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_COMPUTE_V0)
    e = entry.contractCompute

    e.ledgerMaxInstructions     = INITIAL.LEDGER_MAX_INSTRUCTIONS
    e.txMaxInstructions         = INITIAL.TX_MAX_INSTRUCTIONS
    e.feeRatePerInstructionsIncrement = INITIAL.FEE_RATE_PER_INSTRUCTIONS_INCREMENT
    e.txMemoryLimit             = INITIAL.MEMORY_LIMIT

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        e.ledgerMaxInstructions = TEST_OVERRIDE.LEDGER_MAX_INSTRUCTIONS
        e.txMaxInstructions     = TEST_OVERRIDE.TX_MAX_INSTRUCTIONS
        e.txMemoryLimit         = TEST_OVERRIDE.MEMORY_LIMIT

    return entry
```

---

### Helper: initialContractLedgerAccessSettingsEntry

```
fn initialContractLedgerAccessSettingsEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_LEDGER_COST_V0)
    e = entry.contractLedgerCost

    e.ledgerMaxDiskReadEntries      = INITIAL.LEDGER_MAX_READ_LEDGER_ENTRIES
    e.ledgerMaxDiskReadBytes        = INITIAL.LEDGER_MAX_READ_BYTES
    e.ledgerMaxWriteLedgerEntries   = INITIAL.LEDGER_MAX_WRITE_LEDGER_ENTRIES
    e.ledgerMaxWriteBytes           = INITIAL.LEDGER_MAX_WRITE_BYTES
    e.txMaxDiskReadEntries          = INITIAL.TX_MAX_READ_LEDGER_ENTRIES
    e.txMaxDiskReadBytes            = INITIAL.TX_MAX_READ_BYTES
    e.txMaxWriteLedgerEntries       = INITIAL.TX_MAX_WRITE_LEDGER_ENTRIES
    e.txMaxWriteBytes               = INITIAL.TX_MAX_WRITE_BYTES
    e.feeDiskReadLedgerEntry        = INITIAL.FEE_READ_LEDGER_ENTRY
    e.feeWriteLedgerEntry           = INITIAL.FEE_WRITE_LEDGER_ENTRY
    e.feeDiskRead1KB                = INITIAL.FEE_READ_1KB
    e.sorobanStateTargetSizeBytes   = INITIAL.BUCKET_LIST_TARGET_SIZE_BYTES
    e.rentFee1KBSorobanStateSizeLow = INITIAL.BUCKET_LIST_FEE_1KB_BUCKET_LIST_LOW
    e.rentFee1KBSorobanStateSizeHigh= INITIAL.BUCKET_LIST_FEE_1KB_BUCKET_LIST_HIGH
    e.sorobanStateRentFeeGrowthFactor = INITIAL.STATE_SIZE_RENT_FEE_GROWTH_FACTOR

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        e.ledgerMaxDiskReadEntries    = TEST_OVERRIDE.LEDGER_MAX_READ_LEDGER_ENTRIES
        e.ledgerMaxDiskReadBytes      = TEST_OVERRIDE.LEDGER_MAX_READ_BYTES
        e.ledgerMaxWriteLedgerEntries = TEST_OVERRIDE.LEDGER_MAX_WRITE_LEDGER_ENTRIES
        e.ledgerMaxWriteBytes         = TEST_OVERRIDE.LEDGER_MAX_WRITE_BYTES
        e.txMaxDiskReadEntries        = TEST_OVERRIDE.TX_MAX_READ_LEDGER_ENTRIES
        e.txMaxDiskReadBytes          = TEST_OVERRIDE.TX_MAX_READ_BYTES
        e.txMaxWriteLedgerEntries     = TEST_OVERRIDE.TX_MAX_WRITE_LEDGER_ENTRIES
        e.txMaxWriteBytes             = TEST_OVERRIDE.TX_MAX_WRITE_BYTES

    return entry
```

---

### Helper: initialContractHistoricalDataSettingsEntry

```
fn initialContractHistoricalDataSettingsEntry() → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_HISTORICAL_DATA_V0)
    entry.contractHistoricalData.feeHistorical1KB = INITIAL.FEE_HISTORICAL_1KB
    return entry
```

---

### Helper: initialContractEventsSettingsEntry

```
fn initialContractEventsSettingsEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_EVENTS_V0)
    e = entry.contractEvents

    e.txMaxContractEventsSizeBytes = INITIAL.TX_MAX_CONTRACT_EVENTS_SIZE_BYTES
    e.feeContractEvents1KB         = INITIAL.FEE_CONTRACT_EVENTS_SIZE_1KB

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        e.txMaxContractEventsSizeBytes = TEST_OVERRIDE.TX_MAX_CONTRACT_EVENTS_SIZE_BYTES

    return entry
```

---

### Helper: initialContractBandwidthSettingsEntry

```
fn initialContractBandwidthSettingsEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_BANDWIDTH_V0)
    e = entry.contractBandwidth

    e.ledgerMaxTxsSizeBytes = INITIAL.LEDGER_MAX_TRANSACTION_SIZES_BYTES
    e.txMaxSizeBytes        = INITIAL.TX_MAX_SIZE_BYTES
    e.feeTxSize1KB          = INITIAL.FEE_TRANSACTION_SIZE_1KB

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        e.ledgerMaxTxsSizeBytes = TEST_OVERRIDE.LEDGER_MAX_TRANSACTION_SIZES_BYTES
        e.txMaxSizeBytes        = TEST_OVERRIDE.TX_MAX_SIZE_BYTES

    return entry
```

---

### Helper: initialContractExecutionLanesSettingsEntry

```
fn initialContractExecutionLanesSettingsEntry(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_EXECUTION_LANES)
    entry.contractExecutionLanes.ledgerMaxTxCount = INITIAL.LEDGER_MAX_TX_COUNT

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        entry.contractExecutionLanes.ledgerMaxTxCount = TEST_OVERRIDE.LEDGER_MAX_TX_COUNT

    return entry
```

---

### Helper: initialCpuCostParamsEntryForV20

```
fn initialCpuCostParamsEntryForV20() → ConfigSettingEntry:
    "Initial CPU cost params for protocol 20"
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS)
    params = entry.contractCostParamsCpuInsns
    max_index = ChaCha20DrawBytes   // last cost type in v20
    resize params to max_index + 1

    for each cost type index 0..max_index:
        params[WasmInsnExec]             = {const: 4,       linear: 0}
        params[MemAlloc]                 = {const: 434,     linear: 16}
        params[MemCpy]                   = {const: 42,      linear: 16}
        params[MemCmp]                   = {const: 44,      linear: 16}
        params[DispatchHostFunction]     = {const: 310,     linear: 0}
        params[VisitObject]              = {const: 61,      linear: 0}
        params[ValSer]                   = {const: 230,     linear: 29}
        params[ValDeser]                 = {const: 59052,   linear: 4001}
        params[ComputeSha256Hash]        = {const: 3738,    linear: 7012}
        params[ComputeEd25519PubKey]     = {const: 40253,   linear: 0}
        params[VerifyEd25519Sig]         = {const: 377524,  linear: 4068}
        params[VmInstantiation]          = {const: 451626,  linear: 45405}
        params[VmCachedInstantiation]    = {const: 451626,  linear: 45405}
        params[InvokeVmFunction]         = {const: 1948,    linear: 0}
        params[ComputeKeccak256Hash]     = {const: 3766,    linear: 5969}
        params[DecodeEcdsaCurve256Sig]   = {const: 710,     linear: 0}
        params[RecoverEcdsaSecp256k1Key] = {const: 2315295, linear: 0}
        params[Int256AddSub]             = {const: 4404,    linear: 0}
        params[Int256Mul]                = {const: 4947,    linear: 0}
        params[Int256Div]                = {const: 4911,    linear: 0}
        params[Int256Pow]                = {const: 4286,    linear: 0}
        params[Int256Shift]              = {const: 913,     linear: 0}
        params[ChaCha20DrawBytes]        = {const: 1058,    linear: 501}

    return entry
```

---

### Helper: updateCpuCostParamsEntryForV21

```
fn updateCpuCostParamsEntryForV21(ltxRoot):
    "Update/add CPU cost types introduced in protocol 21"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS from ledger
    ASSERT: entry exists

    resize params to VerifyEcdsaSecp256r1Sig + 1

    "VmCachedInstantiation updated, rest are new"
    params[VmCachedInstantiation]          = {const: 41142,    linear: 634}
    params[ParseWasmInstructions]          = {const: 73077,    linear: 25410}
    params[ParseWasmFunctions]             = {const: 0,        linear: 540752}
    params[ParseWasmGlobals]               = {const: 0,        linear: 176363}
    params[ParseWasmTableEntries]          = {const: 0,        linear: 29989}
    params[ParseWasmTypes]                 = {const: 0,        linear: 1061449}
    params[ParseWasmDataSegments]          = {const: 0,        linear: 237336}
    params[ParseWasmElemSegments]          = {const: 0,        linear: 328476}
    params[ParseWasmImports]               = {const: 0,        linear: 701845}
    params[ParseWasmExports]               = {const: 0,        linear: 429383}
    params[ParseWasmDataSegmentBytes]      = {const: 0,        linear: 28}
    params[InstantiateWasmInstructions]    = {const: 43030,    linear: 0}
    params[InstantiateWasmFunctions]       = {const: 0,        linear: 7556}
    params[InstantiateWasmGlobals]         = {const: 0,        linear: 10711}
    params[InstantiateWasmTableEntries]    = {const: 0,        linear: 3300}
    params[InstantiateWasmTypes]           = {const: 0,        linear: 0}
    params[InstantiateWasmDataSegments]    = {const: 0,        linear: 23038}
    params[InstantiateWasmElemSegments]    = {const: 0,        linear: 42488}
    params[InstantiateWasmImports]         = {const: 0,        linear: 828974}
    params[InstantiateWasmExports]         = {const: 0,        linear: 297100}
    params[InstantiateWasmDataSegmentBytes]= {const: 0,        linear: 14}
    params[Sec1DecodePointUncompressed]    = {const: 1882,     linear: 0}
    params[VerifyEcdsaSecp256r1Sig]        = {const: 3000906,  linear: 0}

    commit
```

---

### Helper: updateCpuCostParamsEntryForV22

```
fn updateCpuCostParamsEntryForV22(ltxRoot):
    "Add BLS12-381 CPU cost types for protocol 22"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS from ledger
    ASSERT: entry exists

    resize params to Bls12381FrInv + 1

    params[Bls12381EncodeFp]               = {const: 661,       linear: 0}
    params[Bls12381DecodeFp]               = {const: 985,       linear: 0}
    params[Bls12381G1CheckPointOnCurve]    = {const: 1934,      linear: 0}
    params[Bls12381G1CheckPointInSubgroup] = {const: 730510,    linear: 0}
    params[Bls12381G2CheckPointOnCurve]    = {const: 5921,      linear: 0}
    params[Bls12381G2CheckPointInSubgroup] = {const: 1057822,   linear: 0}
    params[Bls12381G1ProjectiveToAffine]   = {const: 92642,     linear: 0}
    params[Bls12381G2ProjectiveToAffine]   = {const: 100742,    linear: 0}
    params[Bls12381G1Add]                  = {const: 7689,      linear: 0}
    params[Bls12381G1Mul]                  = {const: 2458985,   linear: 0}
    params[Bls12381G1Msm]                  = {const: 2426722,   linear: 96397671}
    params[Bls12381MapFpToG1]              = {const: 1541554,   linear: 0}
    params[Bls12381HashToG1]               = {const: 3211191,   linear: 6713}
    params[Bls12381G2Add]                  = {const: 25207,     linear: 0}
    params[Bls12381G2Mul]                  = {const: 7873219,   linear: 0}
    params[Bls12381G2Msm]                  = {const: 8035968,   linear: 309667335}
    params[Bls12381MapFp2ToG2]             = {const: 2420202,   linear: 0}
    params[Bls12381HashToG2]               = {const: 7050564,   linear: 6797}
    params[Bls12381Pairing]                = {const: 10558948,  linear: 632860943}
    params[Bls12381FrFromU256]             = {const: 1994,      linear: 0}
    params[Bls12381FrToU256]               = {const: 1155,      linear: 0}
    params[Bls12381FrAddSub]               = {const: 74,        linear: 0}
    params[Bls12381FrMul]                  = {const: 332,       linear: 0}
    params[Bls12381FrPow]                  = {const: 691,       linear: 74558}
    params[Bls12381FrInv]                  = {const: 35421,     linear: 0}

    commit
```

---

### Helper: updateCpuCostParamsEntryForV25

```
fn updateCpuCostParamsEntryForV25(ltxRoot):
    "Add BN254 CPU cost types for protocol 25"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS from ledger
    ASSERT: entry exists

    resize params to Bn254FrInv + 1

    params[Bn254EncodeFp]              = {const: 344,       linear: 0}
    params[Bn254DecodeFp]              = {const: 476,       linear: 0}
    params[Bn254G1CheckPointOnCurve]   = {const: 904,       linear: 0}
    params[Bn254G2CheckPointOnCurve]   = {const: 2811,      linear: 0}
    params[Bn254G2CheckPointInSubgroup]= {const: 2937755,   linear: 0}
    params[Bn254G1ProjectiveToAffine]  = {const: 61,        linear: 0}
    params[Bn254G1Add]                 = {const: 3623,      linear: 0}
    params[Bn254G1Mul]                 = {const: 1150435,   linear: 0}
    params[Bn254Pairing]               = {const: 5263916,   linear: 392472814}
    params[Bn254FrFromU256]            = {const: 2052,      linear: 0}
    params[Bn254FrToU256]              = {const: 1133,      linear: 0}
    params[Bn254FrAddSub]              = {const: 74,        linear: 0}
    params[Bn254FrMul]                 = {const: 332,       linear: 0}
    params[Bn254FrPow]                 = {const: 755,       linear: 68930}
    params[Bn254FrInv]                 = {const: 33151,     linear: 0}

    commit
```

---

### Helper: initialMemCostParamsEntryForV20

```
fn initialMemCostParamsEntryForV20() → ConfigSettingEntry:
    "Initial memory cost params for protocol 20"
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES)
    params = entry.contractCostParamsMemBytes
    max_index = ChaCha20DrawBytes
    resize params to max_index + 1

    for each cost type index 0..max_index:
        params[WasmInsnExec]             = {const: 0,      linear: 0}
        params[MemAlloc]                 = {const: 16,     linear: 128}
        params[MemCpy]                   = {const: 0,      linear: 0}
        params[MemCmp]                   = {const: 0,      linear: 0}
        params[DispatchHostFunction]     = {const: 0,      linear: 0}
        params[VisitObject]              = {const: 0,      linear: 0}
        params[ValSer]                   = {const: 242,    linear: 384}
        params[ValDeser]                 = {const: 0,      linear: 384}
        params[ComputeSha256Hash]        = {const: 0,      linear: 0}
        params[ComputeEd25519PubKey]     = {const: 0,      linear: 0}
        params[VerifyEd25519Sig]         = {const: 0,      linear: 0}
        params[VmInstantiation]          = {const: 130065, linear: 5064}
        params[VmCachedInstantiation]    = {const: 130065, linear: 5064}
        params[InvokeVmFunction]         = {const: 14,     linear: 0}
        params[ComputeKeccak256Hash]     = {const: 0,      linear: 0}
        params[DecodeEcdsaCurve256Sig]   = {const: 0,      linear: 0}
        params[RecoverEcdsaSecp256k1Key] = {const: 181,    linear: 0}
        params[Int256AddSub]             = {const: 99,     linear: 0}
        params[Int256Mul]                = {const: 99,     linear: 0}
        params[Int256Div]                = {const: 99,     linear: 0}
        params[Int256Pow]                = {const: 99,     linear: 0}
        params[Int256Shift]              = {const: 99,     linear: 0}
        params[ChaCha20DrawBytes]        = {const: 0,      linear: 0}

    return entry
```

---

### Helper: updateMemCostParamsEntryForV21

```
fn updateMemCostParamsEntryForV21(ltxRoot):
    "Update/add memory cost types for protocol 21"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES from ledger
    ASSERT: entry exists

    resize params to VerifyEcdsaSecp256r1Sig + 1

    "VmCachedInstantiation updated, rest are new"
    params[VmCachedInstantiation]          = {const: 69472,  linear: 1217}
    params[ParseWasmInstructions]          = {const: 17564,  linear: 6457}
    params[ParseWasmFunctions]             = {const: 0,      linear: 47464}
    params[ParseWasmGlobals]               = {const: 0,      linear: 13420}
    params[ParseWasmTableEntries]          = {const: 0,      linear: 6285}
    params[ParseWasmTypes]                 = {const: 0,      linear: 64670}
    params[ParseWasmDataSegments]          = {const: 0,      linear: 29074}
    params[ParseWasmElemSegments]          = {const: 0,      linear: 48095}
    params[ParseWasmImports]               = {const: 0,      linear: 103229}
    params[ParseWasmExports]               = {const: 0,      linear: 36394}
    params[ParseWasmDataSegmentBytes]      = {const: 0,      linear: 257}
    params[InstantiateWasmInstructions]    = {const: 70704,  linear: 0}
    params[InstantiateWasmFunctions]       = {const: 0,      linear: 14613}
    params[InstantiateWasmGlobals]         = {const: 0,      linear: 6833}
    params[InstantiateWasmTableEntries]    = {const: 0,      linear: 1025}
    params[InstantiateWasmTypes]           = {const: 0,      linear: 0}
    params[InstantiateWasmDataSegments]    = {const: 0,      linear: 129632}
    params[InstantiateWasmElemSegments]    = {const: 0,      linear: 13665}
    params[InstantiateWasmImports]         = {const: 0,      linear: 97637}
    params[InstantiateWasmExports]         = {const: 0,      linear: 9176}
    params[InstantiateWasmDataSegmentBytes]= {const: 0,      linear: 126}
    params[Sec1DecodePointUncompressed]    = {const: 0,      linear: 0}
    params[VerifyEcdsaSecp256r1Sig]        = {const: 0,      linear: 0}

    commit
```

---

### Helper: updateMemCostParamsEntryForV22

```
fn updateMemCostParamsEntryForV22(ltxRoot):
    "Add BLS12-381 memory cost types for protocol 22"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES from ledger
    ASSERT: entry exists

    resize params to Bls12381FrInv + 1

    "Most BLS types have zero memory cost; notable non-zero entries listed"
    params[Bls12381EncodeFp..Bls12381G1Mul]       = {const: 0, linear: 0}  // all zero
    params[Bls12381G1Msm]                          = {const: 109494, linear: 354667}
    params[Bls12381MapFpToG1]                      = {const: 5552,   linear: 0}
    params[Bls12381HashToG1]                       = {const: 9424,   linear: 0}
    params[Bls12381G2Add]                          = {const: 0,      linear: 0}
    params[Bls12381G2Mul]                          = {const: 0,      linear: 0}
    params[Bls12381G2Msm]                          = {const: 219654, linear: 354667}
    params[Bls12381MapFp2ToG2]                     = {const: 3344,   linear: 0}
    params[Bls12381HashToG2]                       = {const: 6816,   linear: 0}
    params[Bls12381Pairing]                        = {const: 2204,   linear: 9340474}
    params[Bls12381FrFromU256]                     = {const: 0,      linear: 0}
    params[Bls12381FrToU256]                       = {const: 248,    linear: 0}
    params[Bls12381FrAddSub]                       = {const: 0,      linear: 0}
    params[Bls12381FrMul]                          = {const: 0,      linear: 0}
    params[Bls12381FrPow]                          = {const: 0,      linear: 128}
    params[Bls12381FrInv]                          = {const: 0,      linear: 0}

    commit
```

---

### Helper: updateMemCostParamsEntryForV25

```
fn updateMemCostParamsEntryForV25(ltxRoot):
    "Add BN254 memory cost types for protocol 25"
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES from ledger
    ASSERT: entry exists

    resize params to Bn254FrInv + 1

    "Most BN254 types have zero memory cost"
    params[Bn254EncodeFp..Bn254G1Mul]    = {const: 0, linear: 0}  // all zero
    params[Bn254Pairing]                 = {const: 1821, linear: 6232546}
    params[Bn254FrFromU256]              = {const: 0,    linear: 0}
    params[Bn254FrToU256]                = {const: 312,  linear: 0}
    params[Bn254FrAddSub..Bn254FrInv]    = {const: 0,    linear: 0}  // all zero

    commit
```

---

### Helper: initialStateArchivalSettings

```
fn initialStateArchivalSettings(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_STATE_ARCHIVAL)
    s = entry.stateArchivalSettings

    s.maxEntryTTL          = INITIAL.MAXIMUM_ENTRY_LIFETIME
    s.minPersistentTTL     = INITIAL.MINIMUM_PERSISTENT_ENTRY_LIFETIME
    s.minTemporaryTTL      = INITIAL.MINIMUM_TEMP_ENTRY_LIFETIME
    s.liveSorobanStateSizeWindowSampleSize  = INITIAL.BUCKET_LIST_SIZE_WINDOW_SAMPLE_SIZE
    s.liveSorobanStateSizeWindowSamplePeriod = INITIAL.BUCKET_LIST_WINDOW_SAMPLE_PERIOD

    if cfg.TESTING_MINIMUM_PERSISTENT_ENTRY_LIFETIME != 0:
        s.minPersistentTTL = cfg.TESTING_MINIMUM_PERSISTENT_ENTRY_LIFETIME

    if cfg.OVERRIDE_EVICTION_PARAMS_FOR_TESTING:
        s.evictionScanSize            = cfg.TESTING_EVICTION_SCAN_SIZE
        s.maxEntriesToArchive         = cfg.TESTING_MAX_ENTRIES_TO_ARCHIVE
        s.startingEvictionScanLevel   = cfg.TESTING_STARTING_EVICTION_SCAN_LEVEL
    else:
        s.evictionScanSize            = INITIAL.EVICTION_SCAN_SIZE
        s.maxEntriesToArchive         = INITIAL.MAX_ENTRIES_TO_ARCHIVE
        s.startingEvictionScanLevel   = INITIAL.STARTING_EVICTION_SCAN_LEVEL

    s.persistentRentRateDenominator = INITIAL.PERSISTENT_RENT_RATE_DENOMINATOR
    s.tempRentRateDenominator       = INITIAL.TEMP_RENT_RATE_DENOMINATOR

    if cfg.TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE:
        s.maxEntryTTL = TEST_OVERRIDE.MAXIMUM_ENTRY_LIFETIME

    return entry
```

---

### Helper: initialParallelComputeEntry

```
fn initialParallelComputeEntry() → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_PARALLEL_COMPUTE_V0)
    entry.contractParallelCompute.ledgerMaxDependentTxClusters =
        INITIAL.LEDGER_MAX_DEPENDENT_TX_CLUSTERS
    return entry
```

---

### Helper: initialLedgerCostExtEntry

```
fn initialLedgerCostExtEntry(txMaxDiskReadEntries) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_CONTRACT_LEDGER_COST_EXT_V0)
    "Initialize txMaxFootprintEntries with the older txMaxDiskReadEntries
     to ensure no transactions become invalid due to this limit"
    entry.contractLedgerCostExt.txMaxFootprintEntries = txMaxDiskReadEntries
    entry.contractLedgerCostExt.feeWrite1KB = INITIAL.FEE_LEDGER_WRITE_1KB
    return entry
```

---

### Helper: initialScpTimingEntry

```
fn initialScpTimingEntry() → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_SCP_TIMING)
    t = entry.contractSCPTiming
    t.ledgerTargetCloseTimeMilliseconds       = INITIAL.LEDGER_TARGET_CLOSE_TIME_MILLISECONDS
    t.nominationTimeoutInitialMilliseconds    = INITIAL.NOMINATION_TIMEOUT_INITIAL_MILLISECONDS
    t.nominationTimeoutIncrementMilliseconds  = INITIAL.NOMINATION_TIMEOUT_INCREMENT_MILLISECONDS
    t.ballotTimeoutInitialMilliseconds        = INITIAL.BALLOT_TIMEOUT_INITIAL_MILLISECONDS
    t.ballotTimeoutIncrementMilliseconds      = INITIAL.BALLOT_TIMEOUT_INCREMENT_MILLISECONDS
    return entry
```

---

### Helper: initialliveSorobanStateSizeWindow

```
fn initialliveSorobanStateSizeWindow(app) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_LIVE_SOROBAN_STATE_SIZE_WINDOW)

    "Populate 30-day sliding window with current BucketList size"
    blSize = app.bucketManager.liveBucketList.getSize()
    for i in 0..INITIAL.BUCKET_LIST_SIZE_WINDOW_SAMPLE_SIZE:
        entry.liveSorobanStateSizeWindow.push(blSize)

    return entry
```

---

### Helper: initialEvictionIterator

```
fn initialEvictionIterator(cfg) → ConfigSettingEntry:
    entry = ConfigSettingEntry(CONFIG_SETTING_EVICTION_ITERATOR)
    entry.evictionIterator.bucketFileOffset = 0
    entry.evictionIterator.bucketListLevel =
        if cfg.OVERRIDE_EVICTION_PARAMS_FOR_TESTING:
            cfg.TESTING_STARTING_EVICTION_SCAN_LEVEL
        else:
            INITIAL.STARTING_EVICTION_SCAN_LEVEL
    entry.evictionIterator.isCurrBucket = true
    return entry
```

---

### Helper: updateRentCostParamsForV23

```
fn updateRentCostParamsForV23(ltxRoot):
    "Update rent-related cost settings for protocol 23"
    load CONFIG_SETTING_CONTRACT_LEDGER_COST_V0 from ledger
    ASSERT: entry exists

    MUTATE ledgerCostSettings:
        sorobanStateTargetSizeBytes   = P23.SOROBAN_STATE_TARGET_SIZE_BYTES      // 3 GB
        rentFee1KBSorobanStateSizeLow = P23.RENT_FEE_1KB_SOROBAN_STATE_SIZE_LOW  // -17000
        rentFee1KBSorobanStateSizeHigh= P23.RENT_FEE_1KB_SOROBAN_STATE_SIZE_HIGH // 10000

    load CONFIG_SETTING_STATE_ARCHIVAL from ledger
    ASSERT: entry exists

    MUTATE archivalSettings:
        persistentRentRateDenominator = P23.PERSISTENT_RENT_RATE_DENOMINATOR     // 1215
        tempRentRateDenominator       = P23.TEMP_RENT_RATE_DENOMINATOR           // 2430

    commit
```

---

### updateStateSizeWindowSetting

```
fn updateStateSizeWindowSetting(ltxRoot, updateFn):
    "Load and mutate the live Soroban state size window"
    load CONFIG_SETTING_LIVE_SOROBAN_STATE_SIZE_WINDOW from ledger
    ASSERT: entry exists
    ASSERT: window is not empty
    updateFn(window)
    commit
```

---

### isValidConfigSettingEntry

```
fn isValidConfigSettingEntry(cfg, ledgerVersion) → bool:
    valid = false

    switch cfg.configSettingID:

        case CONFIG_SETTING_CONTRACT_MAX_SIZE_BYTES:
            valid = cfg.contractMaxSizeBytes >= MIN.MAX_CONTRACT_SIZE

        case CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS:
            valid = isValidCostParams(cfg.contractCostParamsCpuInsns, ledgerVersion)

        case CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES:
            valid = isValidCostParams(cfg.contractCostParamsMemBytes, ledgerVersion)

        case CONFIG_SETTING_CONTRACT_DATA_KEY_SIZE_BYTES:
            valid = cfg.contractDataKeySizeBytes >= MIN.MAX_CONTRACT_DATA_KEY_SIZE_BYTES

        case CONFIG_SETTING_CONTRACT_DATA_ENTRY_SIZE_BYTES:
            valid = cfg.contractDataEntrySizeBytes >= MIN.MAX_CONTRACT_DATA_ENTRY_SIZE_BYTES

        case CONFIG_SETTING_CONTRACT_EXECUTION_LANES:
            valid = true

        case CONFIG_SETTING_CONTRACT_BANDWIDTH_V0:
            valid = cfg.contractBandwidth.feeTxSize1KB >= 0
                AND cfg.contractBandwidth.txMaxSizeBytes >= MIN.TX_MAX_SIZE_BYTES
                AND cfg.contractBandwidth.ledgerMaxTxsSizeBytes >= cfg.contractBandwidth.txMaxSizeBytes

        case CONFIG_SETTING_CONTRACT_COMPUTE_V0:
            valid = cfg.contractCompute.feeRatePerInstructionsIncrement >= 0
                AND cfg.contractCompute.txMaxInstructions >= MIN.TX_MAX_INSTRUCTIONS
                AND cfg.contractCompute.ledgerMaxInstructions >= cfg.contractCompute.txMaxInstructions
                AND cfg.contractCompute.txMemoryLimit >= MIN.MEMORY_LIMIT

        case CONFIG_SETTING_CONTRACT_HISTORICAL_DATA_V0:
            valid = cfg.contractHistoricalData.feeHistorical1KB >= 0

        case CONFIG_SETTING_CONTRACT_LEDGER_COST_V0:
            valid = cfg.contractLedgerCost.txMaxDiskReadEntries >= MIN.TX_MAX_READ_LEDGER_ENTRIES
                AND ledgerMax >= txMax for each read/write entries/bytes pair
                AND all fee fields >= 0
                AND sorobanStateTargetSizeBytes > 0
                AND rentFee1KBSorobanStateSizeHigh >= 0
                AND sorobanStateRentFeeGrowthFactor >= 0

        case CONFIG_SETTING_CONTRACT_EVENTS_V0:
            valid = cfg.contractEvents.txMaxContractEventsSizeBytes >= MIN.TX_MAX_CONTRACT_EVENTS_SIZE_BYTES
                AND cfg.contractEvents.feeContractEvents1KB >= 0

        case CONFIG_SETTING_STATE_ARCHIVAL:
            valid = cfg.stateArchivalSettings.maxEntryTTL >= MIN.MAXIMUM_ENTRY_LIFETIME
                AND minTemporaryTTL >= MIN.MINIMUM_TEMP_ENTRY_LIFETIME
                AND minPersistentTTL >= MIN.MINIMUM_PERSISTENT_ENTRY_LIFETIME
                AND persistentRentRateDenominator > 0
                AND tempRentRateDenominator > 0
                AND maxEntriesToArchive >= MIN.MAX_ENTRIES_TO_ARCHIVE
                AND liveSorobanStateSizeWindowSampleSize >= MIN.BUCKETLIST_SIZE_WINDOW_SAMPLE_SIZE
                AND evictionScanSize >= MIN.EVICTION_SCAN_SIZE
                AND startingEvictionScanLevel >= MIN.STARTING_EVICTION_LEVEL
                AND startingEvictionScanLevel < NUM_BUCKET_LIST_LEVELS
                AND liveSorobanStateSizeWindowSamplePeriod >= MIN.BUCKETLIST_WINDOW_SAMPLE_PERIOD
                AND maxEntryTTL > minPersistentTTL
                AND maxEntryTTL > minTemporaryTTL

        case CONFIG_SETTING_LIVE_SOROBAN_STATE_SIZE_WINDOW:
        case CONFIG_SETTING_EVICTION_ITERATOR:
            valid = true

        case CONFIG_SETTING_CONTRACT_PARALLEL_COMPUTE_V0:
            valid = protocolVersion >= PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION
                AND ledgerMaxDependentTxClusters > 0
                AND ledgerMaxDependentTxClusters < MAX_LEDGER_DEPENDENT_TX_CLUSTERS  // 128

        case CONFIG_SETTING_CONTRACT_LEDGER_COST_EXT_V0:
            valid = protocolVersion >= V_23
                AND txMaxFootprintEntries >= MIN.TX_MAX_READ_LEDGER_ENTRIES
                AND feeWrite1KB >= 0

        case CONFIG_SETTING_SCP_TIMING:
            valid = protocolVersion >= V_23
                AND each timing field is within [MIN, MAX] bounds for:
                    ledgerTargetCloseTimeMilliseconds
                    nominationTimeoutInitialMilliseconds
                    nominationTimeoutIncrementMilliseconds
                    ballotTimeoutInitialMilliseconds
                    ballotTimeoutIncrementMilliseconds

    return valid
```

**Calls**: [isValidCostParams](#isvalidcostparams)

---

### isNonUpgradeableConfigSettingEntry

```
fn isNonUpgradeableConfigSettingEntry(cfg) → bool:
    "BucketList size window and eviction iterator are defined by the BucketList,
     should never be changed via upgrade"
    return cfg.configSettingID == CONFIG_SETTING_LIVE_SOROBAN_STATE_SIZE_WINDOW
        OR cfg.configSettingID == CONFIG_SETTING_EVICTION_ITERATOR
```

---

### createLedgerEntriesForV20

```
fn createLedgerEntriesForV20(ltx, app):
    "Creates all initial Soroban config setting entries for protocol 20"
    "Validation pinned to v20 — a jump from <19 to >20 would fail validation
     for v21 cost types that are created later in createCostTypesForV21"
    CONST versionToValidateAgainst = 20

    cfg = app.config
    createConfigSettingEntry(initialMaxContractSizeEntry(cfg), ...)
    createConfigSettingEntry(initialMaxContractDataKeySizeEntry(cfg), ...)
    createConfigSettingEntry(initialMaxContractDataEntrySizeEntry(cfg), ...)
    createConfigSettingEntry(initialContractComputeSettingsEntry(cfg), ...)
    createConfigSettingEntry(initialContractLedgerAccessSettingsEntry(cfg), ...)
    createConfigSettingEntry(initialContractHistoricalDataSettingsEntry(), ...)
    createConfigSettingEntry(initialContractEventsSettingsEntry(cfg), ...)
    createConfigSettingEntry(initialContractBandwidthSettingsEntry(cfg), ...)
    createConfigSettingEntry(initialContractExecutionLanesSettingsEntry(cfg), ...)
    createConfigSettingEntry(initialCpuCostParamsEntryForV20(), ...)
    createConfigSettingEntry(initialMemCostParamsEntryForV20(), ...)
    createConfigSettingEntry(initialStateArchivalSettings(cfg), ...)
    createConfigSettingEntry(initialliveSorobanStateSizeWindow(app), ...)
    createConfigSettingEntry(initialEvictionIterator(cfg), ...)
```

**Calls**: [createConfigSettingEntry](#helper-createconfigsettingentry) | [initialMaxContractSizeEntry](#helper-initialmaxcontractsizeentry) | [initialMaxContractDataKeySizeEntry](#helper-initialmaxcontractdatakeysizeentry) | [initialMaxContractDataEntrySizeEntry](#helper-initialmaxcontractdataentrysizeentry) | [initialContractComputeSettingsEntry](#helper-initialcontractcomputesettingsentry) | [initialContractLedgerAccessSettingsEntry](#helper-initialcontractledgeraccesssettingsentry) | [initialContractHistoricalDataSettingsEntry](#helper-initialcontracthistoricaldatasettingsentry) | [initialContractEventsSettingsEntry](#helper-initialcontracteventssettingsentry) | [initialContractBandwidthSettingsEntry](#helper-initialcontractbandwidthsettingsentry) | [initialContractExecutionLanesSettingsEntry](#helper-initialcontractexecutionlanessettingsentry) | [initialCpuCostParamsEntryForV20](#helper-initialcpucostparamsentryforv20) | [initialMemCostParamsEntryForV20](#helper-initialmemcostparamsentryforv20) | [initialStateArchivalSettings](#helper-initialstatearchivalsettings) | [initialliveSorobanStateSizeWindow](#helper-initialliveSorobanStateSizeWindow) | [initialEvictionIterator](#helper-initialevictioniterator)

---

### createCostTypesForV21

```
fn createCostTypesForV21(ltx, app):
    updateCpuCostParamsEntryForV21(ltx)
    updateMemCostParamsEntryForV21(ltx)
```

**Calls**: [updateCpuCostParamsEntryForV21](#helper-updatecpucostparamsentryforv21) | [updateMemCostParamsEntryForV21](#helper-updatemecostparamsentryforv21)

---

### createCostTypesForV22

```
fn createCostTypesForV22(ltx, app):
    updateCpuCostParamsEntryForV22(ltx)
    updateMemCostParamsEntryForV22(ltx)
```

**Calls**: [updateCpuCostParamsEntryForV22](#helper-updatecpucostparamsentryforv22) | [updateMemCostParamsEntryForV22](#helper-updatemecostparamsentryforv22)

---

### createCostTypesForV25

```
fn createCostTypesForV25(ltx, app):
    updateCpuCostParamsEntryForV25(ltx)
    updateMemCostParamsEntryForV25(ltx)
```

**Calls**: [updateCpuCostParamsEntryForV25](#helper-updatecpucostparamsentryforv25) | [updateMemCostParamsEntryForV25](#helper-updatemecostparamsentryforv25)

---

### createAndUpdateLedgerEntriesForV23

```
fn createAndUpdateLedgerEntriesForV23(ltx, app):
    "Creates new entries and updates existing ones for protocol 23"
    createConfigSettingEntry(initialParallelComputeEntry(), ltx, V_23)
    createConfigSettingEntry(initialScpTimingEntry(), ltx, V_23)

    "Read existing ledger cost v0 to get txMaxDiskReadEntries for the new ext entry"
    load CONFIG_SETTING_CONTRACT_LEDGER_COST_V0 from ledger (without record)
    ASSERT: entry exists
    txMaxDiskReadEntries = ledgerCostSetting.txMaxDiskReadEntries

    createConfigSettingEntry(initialLedgerCostExtEntry(txMaxDiskReadEntries), ltx, V_23)

    updateRentCostParamsForV23(ltx)
```

**Calls**: [createConfigSettingEntry](#helper-createconfigsettingentry) | [initialParallelComputeEntry](#helper-initialparallelcomputeentry) | [initialScpTimingEntry](#helper-initialscptimingentry) | [initialLedgerCostExtEntry](#helper-initialledgercostextentry) | [updateRentCostParamsForV23](#helper-updaterentcostparamsforv23)

---

### initializeGenesisLedgerForTesting

```
fn initializeGenesisLedgerForTesting(genesisLedgerProtocol, ltx, app):
    "Test-only: initialize config bypassing normal upgrade process"

    if genesisLedgerProtocol >= SOROBAN_PROTOCOL_VERSION:
        "Sandwich: pin to v20 for validation, create v20 entries, restore version"
        MUTATE header.ledgerVersion = SOROBAN_PROTOCOL_VERSION
        createLedgerEntriesForV20(ltx, app)
        NOTE: "Protocol 20 released with incorrect costs, re-calibrated after"
        [TEST_ONLY] updateRecalibratedCostTypesForV20(ltx)
        MUTATE header.ledgerVersion = genesisLedgerProtocol

    if genesisLedgerProtocol >= V_21:
        createCostTypesForV21(ltx, app)

    if genesisLedgerProtocol >= V_22:
        createCostTypesForV22(ltx, app)

    if genesisLedgerProtocol >= V_23:
        createAndUpdateLedgerEntriesForV23(ltx, app)

    if genesisLedgerProtocol >= V_25:
        createCostTypesForV25(ltx, app)
```

**Calls**: [createLedgerEntriesForV20](#createledgerentriesforv20) | [createCostTypesForV21](#createcosttypesforv21) | [createCostTypesForV22](#createcosttypesforv22) | [createAndUpdateLedgerEntriesForV23](#createandupdateledgerentriesforv23) | [createCostTypesForV25](#createcosttypesforv25)

---

### loadFromLedger

```
fn loadFromLedger(ls) → SorobanNetworkConfig:
    config = new SorobanNetworkConfig
    config.loadMaxContractSize(ls)
    config.loadMaxContractDataKeySize(ls)
    config.loadMaxContractDataEntrySize(ls)
    config.loadComputeSettings(ls)
    config.loadLedgerAccessSettings(ls)
    config.loadHistoricalSettings(ls)
    config.loadContractEventsSettings(ls)
    config.loadBandwidthSettings(ls)
    config.loadCpuCostParams(ls)
    config.loadMemCostParams(ls)
    config.loadStateArchivalSettings(ls)
    config.loadExecutionLanesSettings(ls)
    config.loadLiveSorobanStateSizeWindow(ls)
    config.loadEvictionIterator(ls)

    protocolVersion = ls.ledgerHeader.ledgerVersion

    @version(≥23):
        config.loadParallelComputeConfig(ls)
        config.loadLedgerCostExtConfig(ls)
        config.loadSCPTimingConfig(ls)

    "Must follow loading state size window and state archival settings"
    config.computeRentWriteFee(protocolVersion)
    return config
```

**Calls**: [loadMaxContractSize](#loadmaxcontractsize) | [loadComputeSettings](#loadcomputesettings) | [loadLedgerAccessSettings](#loadledgeraccesssettings) | [loadHistoricalSettings](#loadhistoricalsettings) | [loadContractEventsSettings](#loadcontracteventssettings) | [loadBandwidthSettings](#loadbandwidthsettings) | [loadCpuCostParams](#loadcpucostparams) | [loadMemCostParams](#loadmemcostparams) | [loadStateArchivalSettings](#loadstatearchivalsettings) | [loadExecutionLanesSettings](#loadexecutionlanessettings) | [loadLiveSorobanStateSizeWindow](#loadlivesorobanstatesizewindow) | [loadEvictionIterator](#loadevictioniterator) | [loadParallelComputeConfig](#loadparallelcomputeconfig) | [loadLedgerCostExtConfig](#loadledgercostextconfig) | [loadSCPTimingConfig](#loadscptimingconfig) | [computeRentWriteFee](#computerentwritefee)

---

### loadMaxContractSize

```
fn loadMaxContractSize(ls):
    load CONFIG_SETTING_CONTRACT_MAX_SIZE_BYTES from ledger
    ASSERT: entry exists
    MUTATE self.mMaxContractSizeBytes = entry.contractMaxSizeBytes
```

---

### loadMaxContractDataKeySize

```
fn loadMaxContractDataKeySize(ls):
    load CONFIG_SETTING_CONTRACT_DATA_KEY_SIZE_BYTES from ledger
    ASSERT: entry exists
    MUTATE self.mMaxContractDataKeySizeBytes = entry.contractDataKeySizeBytes
```

---

### loadMaxContractDataEntrySize

```
fn loadMaxContractDataEntrySize(ls):
    load CONFIG_SETTING_CONTRACT_DATA_ENTRY_SIZE_BYTES from ledger
    ASSERT: entry exists
    MUTATE self.mMaxContractDataEntrySizeBytes = entry.contractDataEntrySizeBytes
```

---

### loadComputeSettings

```
fn loadComputeSettings(ls):
    load CONFIG_SETTING_CONTRACT_COMPUTE_V0 from ledger
    ASSERT: entry exists
    s = entry.contractCompute

    MUTATE self.mLedgerMaxInstructions            = s.ledgerMaxInstructions
    MUTATE self.mTxMaxInstructions                = s.txMaxInstructions
    MUTATE self.mFeeRatePerInstructionsIncrement  = s.feeRatePerInstructionsIncrement
    MUTATE self.mTxMemoryLimit                    = s.txMemoryLimit
```

---

### loadLedgerAccessSettings

```
fn loadLedgerAccessSettings(ls):
    load CONFIG_SETTING_CONTRACT_LEDGER_COST_V0 from ledger
    ASSERT: entry exists
    s = entry.contractLedgerCost

    MUTATE self.mLedgerMaxDiskReadEntries        = s.ledgerMaxDiskReadEntries
    MUTATE self.mLedgerMaxDiskReadBytes          = s.ledgerMaxDiskReadBytes
    MUTATE self.mLedgerMaxWriteLedgerEntries     = s.ledgerMaxWriteLedgerEntries
    MUTATE self.mLedgerMaxWriteBytes             = s.ledgerMaxWriteBytes
    MUTATE self.mTxMaxDiskReadEntries            = s.txMaxDiskReadEntries
    MUTATE self.mTxMaxDiskReadBytes              = s.txMaxDiskReadBytes
    MUTATE self.mTxMaxWriteLedgerEntries         = s.txMaxWriteLedgerEntries
    MUTATE self.mTxMaxWriteBytes                 = s.txMaxWriteBytes
    MUTATE self.mFeeDiskReadLedgerEntry          = s.feeDiskReadLedgerEntry
    MUTATE self.mFeeWriteLedgerEntry             = s.feeWriteLedgerEntry
    MUTATE self.mFeeDiskRead1KB                  = s.feeDiskRead1KB
    MUTATE self.mSorobanStateTargetSizeBytes     = s.sorobanStateTargetSizeBytes
    MUTATE self.mRentFee1KBSorobanStateSizeLow   = s.rentFee1KBSorobanStateSizeLow
    MUTATE self.mRentFee1KBSorobanStateSizeHigh  = s.rentFee1KBSorobanStateSizeHigh
    MUTATE self.mSorobanStateRentFeeGrowthFactor = s.sorobanStateRentFeeGrowthFactor

    @version(≥23):
        load CONFIG_SETTING_CONTRACT_LEDGER_COST_EXT_V0 from ledger
        ASSERT: entry exists
        MUTATE self.mTxMaxFootprintEntries = ext.txMaxFootprintEntries
        MUTATE self.mFeeFlatRateWrite1KB   = ext.feeWrite1KB
```

---

### loadHistoricalSettings

```
fn loadHistoricalSettings(ls):
    load CONFIG_SETTING_CONTRACT_HISTORICAL_DATA_V0 from ledger
    ASSERT: entry exists
    MUTATE self.mFeeHistorical1KB = entry.contractHistoricalData.feeHistorical1KB
```

---

### loadContractEventsSettings

```
fn loadContractEventsSettings(ls):
    load CONFIG_SETTING_CONTRACT_EVENTS_V0 from ledger
    ASSERT: entry exists
    MUTATE self.mFeeContractEvents1KB         = entry.contractEvents.feeContractEvents1KB
    MUTATE self.mTxMaxContractEventsSizeBytes = entry.contractEvents.txMaxContractEventsSizeBytes
```

---

### loadBandwidthSettings

```
fn loadBandwidthSettings(ls):
    load CONFIG_SETTING_CONTRACT_BANDWIDTH_V0 from ledger
    ASSERT: entry exists
    MUTATE self.mLedgerMaxTransactionsSizeBytes = entry.contractBandwidth.ledgerMaxTxsSizeBytes
    MUTATE self.mTxMaxSizeBytes                 = entry.contractBandwidth.txMaxSizeBytes
    MUTATE self.mFeeTransactionSize1KB          = entry.contractBandwidth.feeTxSize1KB
```

---

### loadCpuCostParams

```
fn loadCpuCostParams(ls):
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS from ledger
    ASSERT: entry exists
    MUTATE self.mCpuCostParams = entry.contractCostParamsCpuInsns
```

---

### loadMemCostParams

```
fn loadMemCostParams(ls):
    load CONFIG_SETTING_CONTRACT_COST_PARAMS_MEMORY_BYTES from ledger
    ASSERT: entry exists
    MUTATE self.mMemCostParams = entry.contractCostParamsMemBytes
```

---

### loadExecutionLanesSettings

```
fn loadExecutionLanesSettings(ls):
    load CONFIG_SETTING_CONTRACT_EXECUTION_LANES from ledger
    ASSERT: entry exists
    MUTATE self.mLedgerMaxTxCount = entry.contractExecutionLanes.ledgerMaxTxCount
```

---

### loadLiveSorobanStateSizeWindow

```
fn loadLiveSorobanStateSizeWindow(ls):
    load CONFIG_SETTING_LIVE_SOROBAN_STATE_SIZE_WINDOW from ledger
    ASSERT: entry exists

    sizeSum = 0
    for each size in window:
        "Sanity check for overflow"
        if sizeSum >= UINT64_MAX - size:
            sizeSum = UINT64_MAX
        else:
            sizeSum += size

    MUTATE self.mAverageSorobanStateSize = sizeSum / window.length
```

---

### loadEvictionIterator

```
fn loadEvictionIterator(ls):
    load CONFIG_SETTING_EVICTION_ITERATOR from ledger
    ASSERT: entry exists
    MUTATE self.mEvictionIterator = entry.evictionIterator
```

---

### loadParallelComputeConfig

```
fn loadParallelComputeConfig(ls):
    load CONFIG_SETTING_CONTRACT_PARALLEL_COMPUTE_V0 from ledger
    ASSERT: entry exists
    MUTATE self.mLedgerMaxDependentTxClusters =
        entry.contractParallelCompute.ledgerMaxDependentTxClusters
```

---

### loadLedgerCostExtConfig

```
fn loadLedgerCostExtConfig(ls):
    load CONFIG_SETTING_CONTRACT_LEDGER_COST_EXT_V0 from ledger
    ASSERT: entry exists
    MUTATE self.mTxMaxFootprintEntries = entry.contractLedgerCostExt.txMaxFootprintEntries
    MUTATE self.mFeeFlatRateWrite1KB   = entry.contractLedgerCostExt.feeWrite1KB
```

---

### loadSCPTimingConfig

```
fn loadSCPTimingConfig(ls):
    load CONFIG_SETTING_SCP_TIMING from ledger
    ASSERT: entry exists
    s = entry.contractSCPTiming

    MUTATE self.mLedgerTargetCloseTimeMilliseconds      = s.ledgerTargetCloseTimeMilliseconds
    MUTATE self.mNominationTimeoutInitialMilliseconds    = s.nominationTimeoutInitialMilliseconds
    MUTATE self.mNominationTimeoutIncrementMilliseconds  = s.nominationTimeoutIncrementMilliseconds
    MUTATE self.mBallotTimeoutInitialMilliseconds        = s.ballotTimeoutInitialMilliseconds
    MUTATE self.mBallotTimeoutIncrementMilliseconds      = s.ballotTimeoutIncrementMilliseconds
```

---

### loadStateArchivalSettings

```
fn loadStateArchivalSettings(ls):
    load CONFIG_SETTING_STATE_ARCHIVAL from ledger
    ASSERT: entry exists
    MUTATE self.mStateArchivalSettings = entry.stateArchivalSettings
```

---

### maybeUpdateSorobanStateSizeWindowSize

```
fn maybeUpdateSorobanStateSizeWindowSize(ltx):
    "If BucketList size window setting has changed, update the window contents"
    ASSERT: protocolVersion >= SOROBAN_PROTOCOL_VERSION

    load CONFIG_SETTING_STATE_ARCHIVAL from ledger (without record)
    ASSERT: entry exists
    newSize = entry.stateArchivalSettings.liveSorobanStateSizeWindowSampleSize

    updateStateSizeWindowSetting(ltx, fn(window):
        currSize = window.length

        if newSize == currSize:
            return  // no change

        if newSize < currSize:
            "Shrink: remove oldest entries"
            window.removeFirst(currSize - newSize)
        else:
            "Grow: backfill with oldest value so they are first to be replaced"
            oldestSize = window.first
            window.insertAtFront(newSize - currSize copies of oldestSize)

        ASSERT: window.length == newSize
    )
```

**Calls**: [updateStateSizeWindowSetting](#updatestatesizewindowsetting)

---

### maybeSnapshotSorobanStateSize

```
fn maybeSnapshotSorobanStateSize(currLedger, inMemoryStateSize, ltxRoot, app):
    ledgerVersion = ltxRoot.header.ledgerVersion

    @version(<20):
        return  // snapshots don't exist before Soroban

    load CONFIG_SETTING_STATE_ARCHIVAL from ledger (without record)
    samplePeriod = entry.stateArchivalSettings.liveSorobanStateSizeWindowSamplePeriod

    GUARD currLedger % samplePeriod != 0 → return

    @version(<23):
        sorobanStateSize = app.bucketManager.liveBucketList.getSize()
    @version(≥23):
        sorobanStateSize = inMemoryStateSize

    updateStateSizeWindowSetting(ltxRoot, fn(window):
        window.removeFirst(1)
        window.push(sorobanStateSize)
    )
```

**Calls**: [updateStateSizeWindowSetting](#updatestatesizewindowsetting)

---

### updateRecomputedSorobanStateSize

```
fn updateRecomputedSorobanStateSize(newSize, ltx):
    "Rewrite all snapshots with newSize after recomputing Soroban state size"
    updateStateSizeWindowSetting(ltx, fn(window):
        for each entry in window:
            entry = newSize
    )
```

**Calls**: [updateStateSizeWindowSetting](#updatestatesizewindowsetting)

---

### updateEvictionIterator

```
fn updateEvictionIterator(ltxRoot, newIter):
    load CONFIG_SETTING_EVICTION_ITERATOR from ledger
    ASSERT: entry exists
    MUTATE entry.evictionIterator = newIter
    commit
```

---

### maxLedgerResources

```
fn maxLedgerResources() → Resource:
    "Starting in p23, ledgerMaxInstructions is per-cluster.
     Prior to p23, mLedgerMaxDependentTxClusters == 0, so use max(clusters, 1)"

    limits = [
        ledgerMaxTxCount,
        saturatingMultiply(ledgerMaxInstructions, max(mLedgerMaxDependentTxClusters, 1)),
        ledgerMaxTransactionSizesBytes,
        ledgerMaxDiskReadBytes,
        ledgerMaxWriteBytes,
        ledgerMaxDiskReadEntries,
        ledgerMaxWriteLedgerEntries
    ]
    return Resource(limits)
```

---

### isValidCostParams

```
fn isValidCostParams(params, ledgerVersion) → bool:
    "Determine expected number of cost types based on protocol version"
    @version(<21):
        expectedCount = ChaCha20DrawBytes + 1
    @version(≥21, <22):
        expectedCount = VerifyEcdsaSecp256r1Sig + 1
    @version(≥22, <25):
        expectedCount = Bls12381FrInv + 1
    @version(≥25):
        expectedCount = Bn254FrInv + 1

    GUARD params.length != expectedCount → false

    for each param in params:
        GUARD param.constTerm < 0 OR param.linearTerm < 0 → false

    return true
```

---

### rustBridgeFeeConfiguration

```
fn rustBridgeFeeConfiguration(ledgerVersion) → CxxFeeConfiguration:
    res = CxxFeeConfiguration{}
    res.fee_per_instruction_increment = feeRatePerInstructionsIncrement()
    res.fee_per_disk_read_entry       = feeDiskReadLedgerEntry()
    res.fee_per_write_entry           = feeWriteLedgerEntry()
    res.fee_per_disk_read_1kb         = feeDiskRead1KB()

    @version(≥23):
        res.fee_per_write_1kb = feeFlatRateWrite1KB()
    @version(<23):
        res.fee_per_write_1kb = feeRent1KB()

    res.fee_per_transaction_size_1kb  = feeTransactionSize1KB()
    res.fee_per_contract_event_1kb    = feeContractEventsSize1KB()
    res.fee_per_historical_1kb        = feeHistorical1KB()

    return res
```

---

### rustBridgeRentFeeConfiguration

```
fn rustBridgeRentFeeConfiguration() → CxxRentFeeConfiguration:
    res = CxxRentFeeConfiguration{}
    cfg = stateArchivalSettings()
    res.fee_per_rent_1kb                   = feeRent1KB()
    "While only introduced in p23, passing 0 prior to p23 is safe (ignored)"
    res.fee_per_write_1kb                  = feeFlatRateWrite1KB()
    res.fee_per_write_entry                = feeWriteLedgerEntry()
    res.persistent_rent_rate_denominator   = cfg.persistentRentRateDenominator
    res.temporary_rent_rate_denominator    = cfg.tempRentRateDenominator
    return res
```

---

### computeRentWriteFee

```
fn computeRentWriteFee(protocolVersion):
    feeConfig = CxxRentWriteFeeConfiguration{
        state_target_size_bytes           = mSorobanStateTargetSizeBytes,
        state_size_rent_fee_growth_factor = mSorobanStateRentFeeGrowthFactor,
        rent_fee_1kb_state_size_low       = mRentFee1KBSorobanStateSizeLow,
        rent_fee_1kb_state_size_high      = mRentFee1KBSorobanStateSizeHigh,
    }

    "May error if core is mis-configured"
    MUTATE self.mFeeRent1KB = rust_bridge::compute_rent_write_fee_per_1kb(
        CURRENT_LEDGER_PROTOCOL_VERSION,
        protocolVersion,
        mAverageSorobanStateSize,
        feeConfig
    )
```

---

## Summary

| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~2578 | ~780 |
| Functions | ~52 (incl. getters, helpers) | ~42 (omitting trivial getters, test-only equality) |
| Protocol upgrades | v20, v21, v22, v23, v25 | All covered |
| Cost param tables | CPU + Mem × 5 versions | All captured |
