## Pseudocode: main/Config.cpp

### Helper: computeDefaultThreshold

```
FUNCTION computeDefaultThreshold(qset, thresholdLevel) -> uint
    topSize = len(qset.validators) + len(qset.innerSets)
    GUARD topSize == 0 → return 0

    IF thresholdLevel == SIMPLE_MAJORITY AND qset.innerSets is empty:
        "n=2f+1, compute res = n - f"
        res = topSize - (topSize - 1) / 2
    ELSE IF thresholdLevel == ALL_REQUIRED:
        res = topSize
    ELSE:
        "n=3f+1, compute res = n - f (byzantine)"
        res = topSize - (topSize - 1) / 3

    return res
```

---

### Config (constructor)

```
FUNCTION Config::new() -> Config
    "Initialize with random NODE_SEED"

    "Non-configurable defaults"
    MUTATE MODE_STORES_HISTORY_MISC = true
    MUTATE MODE_DOES_CATCHUP = true
    MUTATE MODE_AUTO_STARTS_OVERLAY = true

    MUTATE FORCE_SCP = false
    MUTATE LEDGER_PROTOCOL_VERSION = CURRENT_LEDGER_PROTOCOL_VERSION
    MUTATE LEDGER_PROTOCOL_MIN_VERSION_INTERNAL_ERROR_REPORT = 18

    MUTATE OVERLAY_PROTOCOL_MIN_VERSION = 35
    MUTATE OVERLAY_PROTOCOL_VERSION = 38

    "Configurable defaults"
    MUTATE RUN_STANDALONE = false
    MUTATE MANUAL_CLOSE = false
    MUTATE CATCHUP_COMPLETE = false
    MUTATE CATCHUP_RECENT = 0
    MUTATE BACKGROUND_OVERLAY_PROCESSING = true
    MUTATE EXPERIMENTAL_PARALLEL_LEDGER_APPLY = false
    MUTATE BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT = 14  // 2^14 == 16 kb
    MUTATE BUCKETLIST_DB_INDEX_CUTOFF = 20              // 20 mb
    MUTATE BUCKETLIST_DB_MEMORY_FOR_CACHING = 0
    MUTATE BUCKETLIST_DB_PERSIST_INDEX = true
    MUTATE PUBLISH_TO_ARCHIVE_DELAY = 0 seconds

    "Short and prime with 1 hour to avoid conflicting with scheduled tasks"
    MUTATE AUTOMATIC_MAINTENANCE_PERIOD = 359 seconds
    "Count picked to catchup with 1 month of ledgers in about 1 week"
    MUTATE AUTOMATIC_MAINTENANCE_COUNT = 400
    MUTATE AUTOMATIC_SELF_CHECK_PERIOD = 10800 seconds  // 3 hours

    MUTATE FAILURE_SAFETY = -1
    MUTATE UNSAFE_QUORUM = false
    MUTATE DISABLE_BUCKET_GC = false
    MUTATE DISABLE_XDR_FSYNC = false
    MUTATE MAX_SLOTS_TO_REMEMBER = 12
    MUTATE TRANSACTION_QUEUE_SIZE_MULTIPLIER = 2
    MUTATE SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER = 2

    "Configure MAXIMUM_LEDGER_CLOSETIME_DRIFT based on MAX_SLOTS_TO_REMEMBER
     plus a small buffer. Limit to 90 seconds to not overwhelm the node."
    CONST CLOSETIME_DRIFT_LIMIT = 90
    MUTATE MAXIMUM_LEDGER_CLOSETIME_DRIFT = min(
        (MAX_SLOTS_TO_REMEMBER + 2) * LEDGER_TARGET_CLOSE_TIME_MS / 1000,
        CLOSETIME_DRIFT_LIMIT)

    MUTATE METADATA_DEBUG_LEDGERS = 100  // 1 checkpoint + buffer

    MUTATE BUCKET_DIR_PATH = "buckets"

    MUTATE HTTP_PORT = DEFAULT_PEER_PORT + 1
    MUTATE QUERY_THREAD_POOL_SIZE = 4
    MUTATE QUERY_SNAPSHOT_LEDGERS = 5
    MUTATE HTTP_QUERY_PORT = 0
    MUTATE PUBLIC_HTTP_PORT = false
    MUTATE HTTP_MAX_CLIENT = 128
    MUTATE PEER_PORT = DEFAULT_PEER_PORT
    MUTATE TARGET_PEER_CONNECTIONS = 8
    MUTATE MAX_PENDING_CONNECTIONS = 500
    MUTATE MAX_ADDITIONAL_PEER_CONNECTIONS = -1
    MUTATE MAX_OUTBOUND_PENDING_CONNECTIONS = 0
    MUTATE MAX_INBOUND_PENDING_CONNECTIONS = 0
    MUTATE PEER_AUTHENTICATION_TIMEOUT = 2
    MUTATE PEER_TIMEOUT = 30
    MUTATE PEER_STRAGGLER_TIMEOUT = 120

    MUTATE FLOOD_OP_RATE_PER_LEDGER = 1.0
    MUTATE FLOOD_TX_PERIOD_MS = 200
    MUTATE FLOOD_SOROBAN_RATE_PER_LEDGER = 1.0
    MUTATE FLOOD_SOROBAN_TX_PERIOD_MS = 200
    MUTATE FLOOD_ARB_TX_BASE_ALLOWANCE = 5
    MUTATE FLOOD_ARB_TX_DAMPING_FACTOR = 0.8
    MUTATE FLOOD_DEMAND_PERIOD_MS = 200ms
    MUTATE FLOOD_ADVERT_PERIOD_MS = 100ms
    MUTATE FLOOD_DEMAND_BACKOFF_DELAY_MS = 500ms
    MUTATE EXPERIMENTAL_TX_BATCH_MAX_SIZE = 0

    MUTATE MAX_BATCH_WRITE_COUNT = 1024
    MUTATE MAX_BATCH_WRITE_BYTES = 1 MB
    MUTATE PREFERRED_PEERS_ONLY = false

    MUTATE PEER_READING_CAPACITY = 201
    MUTATE PEER_FLOOD_READING_CAPACITY = 200
    MUTATE FLOW_CONTROL_SEND_MORE_BATCH_SIZE = 40

    "If set to 0, calculate automatically after application startup
     when soroban configs are loaded"
    MUTATE PEER_FLOOD_READING_CAPACITY_BYTES = 0
    MUTATE FLOW_CONTROL_SEND_MORE_BATCH_SIZE_BYTES = 0
    MUTATE OUTBOUND_TX_QUEUE_BYTE_LIMIT = 3 MB

    "Worst case = 10 concurrent merges + 1 quorum intersection calculation"
    MUTATE WORKER_THREADS = 11
    "Compilation peaks around 6 threads due to coordination overhead"
    MUTATE COMPILATION_THREADS = 6

    MUTATE MAX_CONCURRENT_SUBPROCESSES = 16
    MUTATE NODE_IS_VALIDATOR = false
    MUTATE QUORUM_INTERSECTION_CHECKER = true
    MUTATE USE_QUORUM_INTERSECTION_CHECKER_V2 = false
    MUTATE QUORUM_INTERSECTION_CHECKER_TIME_LIMIT_MS = 5000
    MUTATE QUORUM_INTERSECTION_CHECKER_MEMORY_LIMIT_BYTES = 100 MB

    MUTATE DATABASE = "sqlite3://:memory:"
    MUTATE ENTRY_CACHE_SIZE = 100000
    MUTATE PREFETCH_BATCH_SIZE = 1000
    MUTATE HISTOGRAM_WINDOW_SIZE = 30 seconds

    MUTATE HALT_ON_INTERNAL_TRANSACTION_ERROR = false
    MUTATE MAX_DEX_TX_OPERATIONS_IN_TX_SET = none
    MUTATE ENABLE_SOROBAN_DIAGNOSTIC_EVENTS = false
    MUTATE ENABLE_DIAGNOSTICS_FOR_TX_SUBMISSION = false

    MUTATE EMIT_SOROBAN_TRANSACTION_META_EXT_V1 = false
    MUTATE EMIT_LEDGER_CLOSE_META_EXT_V1 = false
    MUTATE FORCE_OLD_STYLE_LEADER_ELECTION = false
    "Not configurable. Not a network-wide setting."
    MUTATE SOROBAN_PHASE_MIN_STAGE_COUNT = 1
    MUTATE SOROBAN_PHASE_MAX_STAGE_COUNT = 4

    MUTATE EMIT_CLASSIC_EVENTS = false
    MUTATE BACKFILL_STELLAR_ASSET_EVENTS = false
    MUTATE BACKFILL_RESTORE_META = false

    MUTATE INVARIANT_EXTRA_CHECKS = false
    MUTATE STATE_SNAPSHOT_INVARIANT_LEDGER_FREQUENCY = 300  // 5 minutes

    MUTATE TESTING_UPGRADE_LEDGER_PROTOCOL_VERSION = LEDGER_PROTOCOL_VERSION
    MUTATE TESTING_UPGRADE_DESIRED_FEE = GENESIS_LEDGER_BASE_FEE
    MUTATE TESTING_UPGRADE_RESERVE = GENESIS_LEDGER_BASE_RESERVE
    MUTATE TESTING_UPGRADE_MAX_TX_SET_SIZE = 50
```

---

### loadQset

```
FUNCTION Config::loadQset(group, qset, level)
    GUARD group is null → error "invalid entry in quorum set definition"
    GUARD level > MAXIMUM_QUORUM_NESTING_LEVEL → error "too many levels in quorum set"

    thresholdPercent = 67
    MUTATE qset.threshold = 0

    FOR EACH item IN group:
        IF item.key == "THRESHOLD_PERCENT":
            f = readInt(item)
            GUARD f <= 0 OR f > 100 → error "invalid THRESHOLD_PERCENT"
            thresholdPercent = f

        ELSE IF item.key == "VALIDATORS":
            values = readStringArray(item)
            FOR EACH v IN values:
                nodeID = parseNodeID(v)
                MUTATE qset.validators += nodeID

        ELSE:
            "Must be a subset"
            GUARD item is not a table → error "invalid quorum set, should be a group"
            MUTATE qset.innerSets += new empty set
            loadQset(item.as_table, qset.innerSets[last], level + 1)

    "Round up: n*percent/100"
    MUTATE qset.threshold = 1 + ((len(validators) + len(innerSets)) * thresholdPercent - 1) / 100

    GUARD qset.threshold == 0 OR (validators empty AND innerSets empty)
        → error "invalid quorum set definition"
```

**Calls**: [parseNodeID](#parsenodeid)

---

### addHistoryArchive

```
FUNCTION Config::addHistoryArchive(name, get, put, mkdir)
    result = HISTORY.insert(name → {name, get, put, mkdir})
    GUARD result.already_existed → error "Conflicting archive name"
```

---

### parseQuality

```
FUNCTION Config::parseQuality(q) -> ValidatorQuality
    CONST QUALITIES = ["LOW", "MEDIUM", "HIGH", "CRITICAL"]
    GUARD q not in QUALITIES → error "Unknown QUALITY"
    return index of q in QUALITIES as ValidatorQuality
```

---

### parseValidators

```
FUNCTION Config::parseValidators(validators, domainQualityMap) -> list of ValidatorEntry
    res = []
    GUARD validators not a table_array → error "malformed VALIDATORS"

    FOR EACH valRaw IN validators:
        GUARD valRaw not a table → error "malformed VALIDATORS"
        ve = new ValidatorEntry
        pubKey = ""
        hist = ""
        qualitySet = false
        address = ""

        FOR EACH field IN validator:
            IF field.key == "NAME":        ve.mName = readString(field)
            ELSE IF field.key == "HOME_DOMAIN": ve.mHomeDomain = readString(field)
            ELSE IF field.key == "QUALITY":
                ve.mQuality = parseQuality(readString(field))
                qualitySet = true
            ELSE IF field.key == "PUBLIC_KEY": pubKey = readString(field)
            ELSE IF field.key == "ADDRESS":   address = readString(field)
            ELSE IF field.key == "HISTORY":   hist = readString(field)
            ELSE: error "unknown element"

        GUARD ve.mName is empty → error "missing NAME"
        GUARD pubKey is empty OR ve.mHomeDomain is empty → error "malformed entry"

        "Check if quality was set at domain level"
        IF domainQualityMap contains ve.mHomeDomain:
            GUARD qualitySet → error "quality already defined in home domain"
            ve.mQuality = domainQualityMap[ve.mHomeDomain]
            qualitySet = true

        GUARD NOT qualitySet → error "missing quality"

        addValidatorName(pubKey, ve.mName)
        ve.mKey = fromStrKey(pubKey)
        ve.mHasHistory = hist is not empty

        IF ve.mHasHistory:
            addHistoryArchive(ve.mName, hist, "", "")

        IF NOT skipHighCriticalValidatorChecks()
           AND (ve.mQuality == HIGH OR ve.mQuality == CRITICAL)
           AND hist is empty:
            error "critical and high quality must have an archive"

        IF address is not empty:
            IF NODE_HOME_DOMAIN == ve.mHomeDomain:
                MUTATE PREFERRED_PEERS += address
            ELSE:
                MUTATE KNOWN_PEERS += address

        res += ve

    return res
```

**Calls**: [parseQuality](#parsequality) | [addValidatorName](#addvalidatorname) | [addHistoryArchive](#addhistoryarchive) | [skipHighCriticalValidatorChecks](#skiphighcriticalvalidatorchecks)

---

### parseDomainsQuality

```
FUNCTION Config::parseDomainsQuality(domainsQuality) -> map of (domain → quality)
    res = {}
    GUARD domainsQuality not a table_array → error "malformed HOME_DOMAINS"

    FOR EACH entry IN domainsQuality:
        GUARD entry not a table → error "malformed HOME_DOMAINS"
        domain = ""
        quality = unset
        qualitySet = false

        FOR EACH field IN entry:
            IF field.key == "QUALITY":
                quality = parseQuality(readString(field))
                qualitySet = true
            ELSE IF field.key == "HOME_DOMAIN":
                domain = readString(field)
            ELSE:
                error "Unknown field in HOME_DOMAINS"

        GUARD NOT qualitySet OR domain is empty → error "Malformed HOME_DOMAINS"
        result = res.insert(domain → quality)
        GUARD result.already_existed → error "duplicate domain"

    return res
```

**Calls**: [parseQuality](#parsequality)

---

### load (filename)

```
FUNCTION Config::load(filename)
    GUARD filename != STDIN_SPECIAL_NAME AND file does not exist
        → error "No config file found"

    IF filename == STDIN_SPECIAL_NAME:
        load(stdin_stream)
    ELSE:
        stream = open(filename)
        GUARD stream failed → error "Error opening file"
        load(stream)
```

**Calls**: [load (stream)](#load-stream)

---

### load (stream)

```
FUNCTION Config::load(stream)
    t = toml_parse(stream)
    processConfig(t)
```

**Calls**: [processConfig](#processconfig)

---

### addSelfToValidators

```
FUNCTION Config::addSelfToValidators(validators, domainQualityMap)
    GUARD NODE_HOME_DOMAIN is empty → error "NODE_HOME_DOMAIN must be set"

    self = new ValidatorEntry
    self.mKey = NODE_SEED.getPublicKey()
    self.mHomeDomain = NODE_HOME_DOMAIN
    self.mName = "self"
    self.mHasHistory = false

    IF domainQualityMap contains NODE_HOME_DOMAIN:
        self.mQuality = domainQualityMap[NODE_HOME_DOMAIN]
    ELSE:
        error "no matching HOME_DOMAINS for NODE_HOME_DOMAIN"

    MUTATE validators += self
```

---

### verifyHistoryValidatorsBlocking

```
FUNCTION Config::verifyHistoryValidatorsBlocking(validators)
    archives = []
    FOR EACH v IN validators:
        IF v.mHasHistory:
            archives += v.mKey

    IF NOT isVBlocking(QUORUM_SET, archives):
        "Quorum can be reached without validators with an archive"
        GUARD NOT UNSAFE_QUORUM → error "SCP unsafe"
```

**Calls**: [isVBlocking](../scp/LocalNode.pc.md#isvblocking)

---

### verifyLoadGenDistribution

```
FUNCTION Config::verifyLoadGenDistribution(values, distribution, valuesName, distributionName)
    GUARD len(values) != len(distribution)
        → error "must be defined together and have the exact same size"

    GUARD values is empty → return

    GUARD NOT ARTIFICIALLY_GENERATE_LOAD_FOR_TESTING
        → error "ARTIFICIALLY_GENERATE_LOAD_FOR_TESTING must be set true"

    GUARD any element in distribution == 0
        → error "All elements must be positive integers"
```

---

### processOpApplySleepTimeForTestingConfigs

```
FUNCTION Config::processOpApplySleepTimeForTestingConfigs()
    GUARD len(OP_APPLY_SLEEP_TIME_WEIGHT) != len(OP_APPLY_SLEEP_TIME_DURATION)
        → error "must be defined together and have the same size"

    GUARD OP_APPLY_SLEEP_TIME_WEIGHT is empty → return

    GUARD any weight == 0 → error "must be positive integers"

    sum = sum_of(OP_APPLY_SLEEP_TIME_WEIGHT)
    "Log percentages for each sleep time"
```

---

### processConfig

```
FUNCTION Config::processConfig(t)
    GUARD t is null → error "Could not parse toml"

    validators = []
    domainQualityMap = {}

    "cpptoml returns items in non-deterministic order,
     so process potential dependencies first"

    FOR EACH item IN toml_table:
        "Warn if item is a testing-only or testing-suggested option"

        "Process config items via lookup table. Key items include:"
        "--- Flow control ---"
        PEER_READING_CAPACITY:      readInt(min=1)
        PEER_FLOOD_READING_CAPACITY: readInt(min=1)
        FLOW_CONTROL_SEND_MORE_BATCH_SIZE: readInt(min=1)
        PEER_FLOOD_READING_CAPACITY_BYTES: readInt(min=0)
        FLOW_CONTROL_SEND_MORE_BATCH_SIZE_BYTES: readInt(min=0)
        OUTBOUND_TX_QUEUE_BYTE_LIMIT: readInt(min=1)

        "--- Network ---"
        PEER_PORT:      readInt(min=1)
        HTTP_PORT:      readInt
        HTTP_QUERY_PORT: readInt
        HTTP_MAX_CLIENT: readInt(min=0)
        PUBLIC_HTTP_PORT: readBool
        TARGET_PEER_CONNECTIONS: readInt(min=1)
        MAX_ADDITIONAL_PEER_CONNECTIONS: readInt(min=-1)
        MAX_PENDING_CONNECTIONS: readInt(min=1)
        PEER_AUTHENTICATION_TIMEOUT: readInt(min=1)
        PEER_TIMEOUT: readInt(min=1)
        PEER_STRAGGLER_TIMEOUT: readInt(min=1)
        MAX_BATCH_WRITE_COUNT: readInt(min=1)
        MAX_BATCH_WRITE_BYTES: readInt(min=1)
        PREFERRED_PEERS: readStringArray
        KNOWN_PEERS: prepend readStringArray to existing
        PREFERRED_PEERS_ONLY: readBool

        "--- Flood ---"
        FLOOD_OP_RATE_PER_LEDGER: readDouble, GUARD <= 0
        FLOOD_TX_PERIOD_MS: readInt(min=1)
        FLOOD_SOROBAN_RATE_PER_LEDGER: readDouble, GUARD <= 0
        FLOOD_SOROBAN_TX_PERIOD_MS: readInt(min=1)
        FLOOD_DEMAND_PERIOD_MS: readInt(min=1) as milliseconds
        FLOOD_ADVERT_PERIOD_MS: readInt(min=1) as milliseconds
        FLOOD_DEMAND_BACKOFF_DELAY_MS: readInt(min=1) as milliseconds
        FLOOD_ARB_TX_BASE_ALLOWANCE: readInt(min=-1)
        FLOOD_ARB_TX_DAMPING_FACTOR: readDouble, GUARD <= 0 OR > 1

        "--- Consensus ---"
        FAILURE_SAFETY: readInt(min=-1)
        UNSAFE_QUORUM: readBool
        MAX_SLOTS_TO_REMEMBER: readInt
        NODE_IS_VALIDATOR: readBool
        NODE_HOME_DOMAIN: readString
        NODE_SEED: parseNodeID(string, NODE_SEED, isSeed=true)
        FORCE_OLD_STYLE_LEADER_ELECTION: readBool
        QUORUM_INTERSECTION_CHECKER: readBool
        USE_QUORUM_INTERSECTION_CHECKER_V2: readBool
        QUORUM_INTERSECTION_CHECKER_TIME_LIMIT_MS: readInt(min=1)
        QUORUM_INTERSECTION_CHECKER_MEMORY_LIMIT_BYTES: readInt(min=1024)

        "--- Storage ---"
        DATABASE: readString as secret
        BUCKET_DIR_PATH: readString
        DISABLE_XDR_FSYNC: readBool
        BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT: readInt
        BUCKETLIST_DB_MEMORY_FOR_CACHING: readInt
        BUCKETLIST_DB_INDEX_CUTOFF: readInt
        BUCKETLIST_DB_PERSIST_INDEX: readBool
        ENTRY_CACHE_SIZE: readInt
        PREFETCH_BATCH_SIZE: readInt

        "--- Catchup ---"
        CATCHUP_COMPLETE: readBool
        CATCHUP_RECENT: readInt(min=0)

        "--- Ledger ---"
        METADATA_OUTPUT_STREAM: readString
        METADATA_DEBUG_LEDGERS: readInt
        MAXIMUM_LEDGER_CLOSETIME_DRIFT: readInt(min=0)

        "--- Maintenance ---"
        AUTOMATIC_MAINTENANCE_PERIOD: readInt as seconds
        AUTOMATIC_MAINTENANCE_COUNT: readInt
        AUTOMATIC_SELF_CHECK_PERIOD: readInt as seconds
        PUBLISH_TO_ARCHIVE_DELAY: readInt as seconds

        "--- History ---"
        HISTORY: parse as table of archives, each with get/put/mkdir commands
            FOR EACH archive IN table:
                addHistoryArchive(archive.name, get, put, mkdir)

        "--- Meta ---"
        EMIT_SOROBAN_TRANSACTION_META_EXT_V1: readBool
        EMIT_LEDGER_CLOSE_META_EXT_V1: readBool
        EMIT_CLASSIC_EVENTS: readBool
        BACKFILL_STELLAR_ASSET_EVENTS: readBool
        BACKFILL_RESTORE_META: readBool

        "--- Soroban ---"
        ENABLE_SOROBAN_DIAGNOSTIC_EVENTS: readBool
        ENABLE_DIAGNOSTICS_FOR_TX_SUBMISSION: readBool
        TESTING_MINIMUM_PERSISTENT_ENTRY_LIFETIME: readInt,
            GUARD == 0 → error "must be positive"
            GUARD < MINIMUM_PERSISTENT_ENTRY_LIFETIME → error
        OVERRIDE_EVICTION_PARAMS_FOR_TESTING: readBool
        TESTING_SOROBAN_HIGH_LIMIT_OVERRIDE: readBool
        EXCLUDE_TRANSACTIONS_CONTAINING_OPERATION_TYPE: readXdrEnumArray

        "--- Miscellaneous ---"
        NETWORK_PASSPHRASE: readString
        INVARIANT_CHECKS: readStringArray
        INVARIANT_EXTRA_CHECKS: readBool
        STATE_SNAPSHOT_INVARIANT_LEDGER_FREQUENCY: readInt(min=1)
        WORKER_THREADS: readInt(min=2, max=1000)
        COMPILATION_THREADS: readInt(min=2, max=1000)
        QUERY_THREAD_POOL_SIZE: readInt(min=1, max=1000)
        QUERY_SNAPSHOT_LEDGERS: readInt(min=0)
        MAX_CONCURRENT_SUBPROCESSES: readInt(min=1)
        RUN_STANDALONE: readBool
        MANUAL_CLOSE: readBool
        LOG_FILE_PATH: readString
        LOG_COLOR: readBool
        BACKGROUND_OVERLAY_PROCESSING: readBool
        EXPERIMENTAL_PARALLEL_LEDGER_APPLY: readBool
        HALT_ON_INTERNAL_TRANSACTION_ERROR: readBool

        "--- QUORUM_SET / VALIDATORS / HOME_DOMAINS ---"
        HOME_DOMAINS: domainQualityMap = parseDomainsQuality(item)
        VALIDATORS: deferred to second pass
        QUORUM_SET: deferred to second pass
        PREFERRED_PEER_KEYS: deferred to second pass
        SURVEYOR_KEYS: deferred to second pass
        NODE_NAMES: parse node names (registers aliases)

        "--- HISTOGRAM ---"
        HISTOGRAM_WINDOW_SIZE: readInt,
            GUARD 300 % value != 0 → error "must divide 300 evenly"
            store as seconds

        "--- MAX_DEX ---"
        MAX_DEX_TX_OPERATIONS_IN_TX_SET: readInt,
            GUARD value > 0 AND value < MAX_OPS_PER_TX + 2 → error
            IF value == 0: store none, ELSE: store value

        "--- APPLY_LOAD config items ---"
        APPLY_LOAD_DATA_ENTRY_SIZE: readInt, align to 4 bytes
        "... (many APPLY_LOAD_* items read as int/intArray)"

        "--- Deprecated/ignored ---"
        BACKGROUND_EVICTION_SCAN: ignored (deprecated)
        FILTERED_SOROBAN_KEYS_PATH: ignored (deprecated)

        "Unknown item → error"

    "--- Post-loop validations ---"

    IF OP_APPLY_SLEEP_TIME configs are non-empty:
        processOpApplySleepTimeForTestingConfigs()

    GUARD FLOW_CONTROL_SEND_MORE_BATCH_SIZE > PEER_FLOOD_READING_CAPACITY
        → error "can't be greater"

    GUARD PEER_READING_CAPACITY <= PEER_FLOOD_READING_CAPACITY
        → error "must be greater"

    GUARD FLOW_CONTROL_SEND_MORE_BATCH_SIZE_BYTES > PEER_FLOOD_READING_CAPACITY_BYTES
        → error "can't be greater"

    GUARD EXPERIMENTAL_PARALLEL_LEDGER_APPLY AND NOT parallelLedgerClose()
        → error "does not support SQLite or RUN_STANDALONE mode"

    GUARD INVARIANT_EXTRA_CHECKS AND NODE_IS_VALIDATOR
        → error "cannot be enabled on a validator node"

    GUARD BACKFILL_STELLAR_ASSET_EVENTS AND NOT EMIT_CLASSIC_EVENTS
        → error "requires EMIT_CLASSIC_EVENTS"

    "Check all loadgen distributions"
    verifyLoadGenDistribution(LOADGEN_BYTE_COUNT, LOADGEN_BYTE_COUNT_DISTRIBUTION, ...)
    verifyLoadGenDistribution(LOADGEN_WASM_BYTES, LOADGEN_WASM_BYTES_DISTRIBUTION, ...)
    verifyLoadGenDistribution(LOADGEN_NUM_DATA_ENTRIES, LOADGEN_NUM_DATA_ENTRIES_DISTRIBUTION, ...)
    verifyLoadGenDistribution(LOADGEN_IO_KILOBYTES, LOADGEN_IO_KILOBYTES_DISTRIBUTION, ...)
    verifyLoadGenDistribution(LOADGEN_TX_SIZE_BYTES, LOADGEN_TX_SIZE_BYTES_DISTRIBUTION, ...)
    verifyLoadGenDistribution(LOADGEN_INSTRUCTIONS, LOADGEN_INSTRUCTIONS_DISTRIBUTION, ...)

    gIsProductionNetwork = (NETWORK_PASSPHRASE == "Public Global Stellar Network ; September 2015")

    "Validators default to starting from local state"
    MUTATE FORCE_SCP = NODE_IS_VALIDATOR

    "--- Process deferred items ---"

    IF toml contains "VALIDATORS":
        validators = parseValidators(vals, domainQualityMap)

    "If only QUORUM_SET specified: don't populate validators at all"
    IF NODE_IS_VALIDATOR AND NOT (validators is empty AND toml contains "QUORUM_SET"):
        addSelfToValidators(validators, domainQualityMap)

    parseNodeIDsIntoSet(t, "PREFERRED_PEER_KEYS", PREFERRED_PEER_KEYS)
    parseNodeIDsIntoSet(t, "SURVEYOR_KEYS", SURVEYOR_KEYS)

    autoQSet = generateQuorumSet(validators)

    IF toml contains "QUORUM_SET":
        loadQset(qset_table, QUORUM_SET, 0)
        IF QUORUM_SET differs from autoQSet AND validators is non-empty:
            GUARD NOT UNSAFE_QUORUM
                → error "Can't override VALIDATORS with QUORUM_SET unless UNSAFE_QUORUM=true"
        thresholdLevel = BYZANTINE_FAULT_TOLERANCE

    ELSE:
        MUTATE QUORUM_SET = autoQSet
        verifyHistoryValidatorsBlocking(validators)
        setValidatorWeightConfig(validators)
        "Count number of distinct domains"
        domains = unique home domains from validators
        IF len(domains) > 1:
            thresholdLevel = BYZANTINE_FAULT_TOLERANCE
        ELSE:
            thresholdLevel = SIMPLE_MAJORITY

    adjust()
    validateConfig(thresholdLevel)
```

**Calls**: [processOpApplySleepTimeForTestingConfigs](#processopapplysleeptimefortestingconfigs) | [verifyLoadGenDistribution](#verifyloadgendistribution) | [parseValidators](#parsevalidators) | [addSelfToValidators](#addselftovalidators) | [parseNodeIDsIntoSet](#parsenodeidsintoset) | [generateQuorumSet](#generatequorumset) | [loadQset](#loadqset) | [verifyHistoryValidatorsBlocking](#verifyhistoryvalidatorsblocking) | [setValidatorWeightConfig](#setvalidatorweightconfig) | [adjust](#adjust) | [validateConfig](#validateconfig) | [parseDomainsQuality](#parsedomainsquality) | [addHistoryArchive](#addhistoryarchive) | [parallelLedgerClose](#parallelledgerclose)

---

### adjust

```
FUNCTION Config::adjust()
    "Auto-calculate MAX_ADDITIONAL_PEER_CONNECTIONS if set to -1"
    IF MAX_ADDITIONAL_PEER_CONNECTIONS == -1:
        IF TARGET_PEER_CONNECTIONS <= USHORT_MAX / 8:
            MUTATE MAX_ADDITIONAL_PEER_CONNECTIONS = TARGET_PEER_CONNECTIONS * 8
        ELSE:
            MUTATE MAX_ADDITIONAL_PEER_CONNECTIONS = USHORT_MAX

    "Ensure outbound connections are capped based on inbound rate"
    limit = MAX_ADDITIONAL_PEER_CONNECTIONS / MIN_INBOUND_FACTOR + MIN_INBOUND_FACTOR
    IF TARGET_PEER_CONNECTIONS > limit:
        MUTATE TARGET_PEER_CONNECTIONS = limit

    save originals of MAX_ADDITIONAL, TARGET, MAX_PENDING

    maxFsConnections = min(USHORT_MAX, getMaxHandles())
    totalAuthenticatedConnections = TARGET_PEER_CONNECTIONS + MAX_ADDITIONAL_PEER_CONNECTIONS
    maxPendingConnections = MAX_PENDING_CONNECTIONS

    IF totalAuthenticatedConnections > 0:
        outboundPendingRate = TARGET_PEER_CONNECTIONS / totalAuthenticatedConnections

        "Reduce maxPendingConnections if total exceeds OS file handle limit"
        IF totalAuthenticated + maxPending > maxFsConnections:
            maxPendingConnections = max(1, maxFsConnections - totalAuthenticated)

        "If still over, scale everything proportionally"
        IF totalAuthenticated + maxPending > maxFsConnections:
            maxPendingConnections = max(MAX_PENDING_CONNECTIONS, 1)
            totalRequired = totalAuthenticated + maxPending
            outboundRate = TARGET / totalRequired
            inboundRate = MAX_ADDITIONAL / totalRequired
            MUTATE TARGET_PEER_CONNECTIONS = ceil(maxFsConnections * outboundRate)
            MUTATE MAX_ADDITIONAL_PEER_CONNECTIONS = ceil(maxFsConnections * inboundRate)
            authenticated = TARGET + MAX_ADDITIONAL
            maxPendingConnections = max(1, maxFsConnections - authenticated)

        MUTATE MAX_PENDING_CONNECTIONS = min(USHORT_MAX, maxPendingConnections)

        "Derive outbound/inbound pending from MAX_PENDING using in/out ratio"
        IF MAX_OUTBOUND_PENDING == 0 AND MAX_INBOUND_PENDING == 0:
            MUTATE MAX_OUTBOUND_PENDING_CONNECTIONS =
                max(1, ceil(MAX_PENDING * outboundPendingRate))
            MUTATE MAX_INBOUND_PENDING_CONNECTIONS =
                max(1, MAX_PENDING - MAX_OUTBOUND_PENDING)
    ELSE:
        MUTATE MAX_OUTBOUND_PENDING_CONNECTIONS = 0
        MUTATE MAX_INBOUND_PENDING_CONNECTIONS = 0

    "Warn if any values were adjusted due to OS limits"
```

---

### validateConfig

```
FUNCTION Config::validateConfig(thresholdLevel)
    nodes = set of all NodeIDs in QUORUM_SET
    GUARD nodes is empty → error "no validators defined"

    selfID = NODE_SEED.getPublicKey()
    r = findClosestVBlocking(QUORUM_SET, nodes, null)

    minSize = computeDefaultThreshold(QUORUM_SET, thresholdLevel)

    IF FAILURE_SAFETY == -1:
        "Calculate default: top level entities get same weight"
        topLevelCount = len(QUORUM_SET.validators) + len(QUORUM_SET.innerSets)
        MUTATE FAILURE_SAFETY = topLevelCount - minSize

    GUARD FAILURE_SAFETY >= len(r)
        → error "FAILURE_SAFETY incompatible with QUORUM_SET"

    IF NOT UNSAFE_QUORUM:
        GUARD FAILURE_SAFETY == 0
            → error "Can't have FAILURE_SAFETY=0 unless UNSAFE_QUORUM=true"
        GUARD QUORUM_SET.threshold < minSize
            → error "THRESHOLD_PERCENTAGE is too low"

    errString = null
    GUARD NOT isQuorumSetSane(QUORUM_SET, !UNSAFE_QUORUM, errString)
        → error "Invalid QUORUM_SET"
```

**Calls**: [computeDefaultThreshold](#helper-computedefaultthreshold) | [findClosestVBlocking](../scp/LocalNode.pc.md#findclostestvblocking) | [isQuorumSetSane](../scp/QuorumSetUtils.pc.md#isquorumsetsane)

---

### parseNodeID (short form)

```
FUNCTION Config::parseNodeID(configStr, retKey)
    parseNodeID(configStr, retKey, unused_key, isSeed=false)
```

**Calls**: [parseNodeID (full)](#parsenodeid-full-form)

---

### addValidatorName

```
FUNCTION Config::addValidatorName(pubKeyStr, name)
    testName = "$" + name
    GUARD resolveNodeID(testName) succeeds → error "name already used"
    GUARD VALIDATOR_NAMES.insert(pubKeyStr → name) fails → error "naming node twice"
```

**Calls**: [resolveNodeID](#resolvenodeid)

---

### parseNodeID (full form)

```
FUNCTION Config::parseNodeID(configStr, retKey, sKey, isSeed)
    GUARD len(configStr) < 2 → error "invalid key"

    IF configStr starts with '$':
        "Alias lookup"
        GUARD isSeed → error "aliases only store public keys"
        GUARD NOT resolveNodeID(configStr, retKey) → error "unknown key"
    ELSE:
        nodestr = first token of configStr
        IF isSeed:
            sKey = SecretKey.fromStrKeySeed(nodestr)
            retKey = sKey.getPublicKey()
            nodestr = sKey.getStrKeyPublic()
        ELSE:
            retKey = fromStrKey(nodestr)

        "Parse optional common name after the key"
        IF more tokens remain:
            commonName = next token
            IF commonName is non-empty:
                addValidatorName(nodestr, commonName)
```

**Calls**: [resolveNodeID](#resolvenodeid) | [addValidatorName](#addvalidatorname)

---

### parseNodeIDsIntoSet

```
FUNCTION Config::parseNodeIDsIntoSet(t, configStr, keySet)
    IF toml contains configStr:
        nodes = t.get(configStr)
        IF nodes is not null:
            values = readStringArray(configStr, nodes)
            FOR EACH v IN values:
                nodeID = parseNodeID(v)
                MUTATE keySet += nodeID
```

**Calls**: [parseNodeID](#parsenodeid-short-form)

---

### toShortString

```
FUNCTION Config::toShortString(pk) -> string
    ret = toStrKey(pk)
    IF VALIDATOR_NAMES contains ret:
        return VALIDATOR_NAMES[ret]
    ELSE:
        return ret[0..5]
```

---

### toStrKey

```
FUNCTION Config::toStrKey(pk, fullKey) -> string
    IF fullKey:
        return KeyUtils::toStrKey(pk)
    ELSE:
        return toShortString(pk)
```

**Calls**: [toShortString](#toshortstring)

---

### resolveNodeID

```
FUNCTION Config::resolveNodeID(s, retKey) -> bool
    expanded = expandNodeID(s)
    GUARD expanded is empty → return false

    retKey = fromStrKey(expanded)
    "Returns false if key parsing fails"
    return true
```

**Calls**: [expandNodeID](#expandnodeid)

---

### expandNodeID

```
FUNCTION Config::expandNodeID(s) -> string
    GUARD len(s) < 2 → return s
    GUARD s[0] != '$' AND s[0] != '@' → return s

    arg = s[1..]
    IF s[0] == '$':
        "Match by validator name (exact)"
        matcher = (pair) → pair.name == arg
    ELSE:
        "Match by key prefix"
        matcher = (pair) → pair.key starts with arg

    it = find in VALIDATOR_NAMES using matcher
    IF found:
        return it.key
    ELSE:
        return ""
```

---

### modeDoesCatchupWithBucketList

```
FUNCTION Config::modeDoesCatchupWithBucketList() -> bool
    return MODE_DOES_CATCHUP
```

---

### allBucketsInMemory

```
FUNCTION Config::allBucketsInMemory() -> bool
    return BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT == 0
```

---

### parallelLedgerClose

```
FUNCTION Config::parallelLedgerClose() -> bool
    "Standalone mode expects synchronous ledger application"
    return EXPERIMENTAL_PARALLEL_LEDGER_APPLY
       AND DATABASE is not sqlite3
       AND NOT RUN_STANDALONE
```

---

### setNoListen

```
FUNCTION Config::setNoListen()
    "Prevent opening up a port for other peers"
    MUTATE RUN_STANDALONE = true
    MUTATE HTTP_PORT = 0
    MUTATE HTTP_QUERY_PORT = 0
    MUTATE MANUAL_CLOSE = true
```

---

### setNoPublish

```
FUNCTION Config::setNoPublish()
    FOR EACH item IN HISTORY:
        MUTATE item.mPutCmd = ""
```

---

### skipHighCriticalValidatorChecks

```
FUNCTION Config::skipHighCriticalValidatorChecks() -> bool
    "In test builds: return SKIP_HIGH_CRITICAL_VALIDATOR_CHECKS_FOR_TESTING"
    "In production builds: return false"
```

---

### generateQuorumSetHelper

```
FUNCTION Config::generateQuorumSetHelper(begin, end, curQuality) -> SCPQuorumSet
    it = begin
    ret = new SCPQuorumSet

    WHILE it != end AND it.mQuality == curQuality:
        innerSet = new SCPQuorumSet
        it2 = it
        WHILE it2 != end AND it2.mHomeDomain == it.mHomeDomain:
            GUARD it2.mQuality != it.mQuality
                → error "validators must have same quality"
            innerSet.validators += it2.mKey
            advance it2

        IF NOT skipHighCriticalValidatorChecks()
           AND len(innerSet.validators) < 3
           AND (quality is HIGH OR CRITICAL):
            error "must have redundancy of at least 3"

        innerSet.threshold = computeDefaultThreshold(innerSet, SIMPLE_MAJORITY)
        ret.innerSets += innerSet
        it = it2

    IF it != end:
        GUARD it.mQuality > curQuality → error "quality must be ascending"
        lowQ = generateQuorumSetHelper(it, end, it.mQuality)
        ret.innerSets += lowQ

    thresholdLevel = IF curQuality == CRITICAL:
                         ALL_REQUIRED
                     ELSE:
                         BYZANTINE_FAULT_TOLERANCE

    ret.threshold = computeDefaultThreshold(ret, thresholdLevel)
    return ret
```

**Calls**: [computeDefaultThreshold](#helper-computedefaultthreshold) | [skipHighCriticalValidatorChecks](#skiphighcriticalvalidatorchecks)

---

### generateQuorumSet

```
FUNCTION Config::generateQuorumSet(validators) -> SCPQuorumSet
    todo = copy of validators
    "Sort by quality descending, then home domain ascending"
    sort(todo, by quality DESC, then by homeDomain ASC)

    res = generateQuorumSetHelper(todo.begin, todo.end, CRITICAL)
    normalizeQSet(res)
    return res
```

**Calls**: [generateQuorumSetHelper](#generatequorumsethelper) | [normalizeQSet](../scp/QuorumSetUtils.pc.md#normalizeqset)

---

### toString (SCPQuorumSet)

```
FUNCTION Config::toString(qset) -> string
    json = LocalNode::toJson(qset, shortStringMapper)
    return json.prettyPrint()
```

**Calls**: [toShortString](#toshortstring)

---

### getSorobanByteAllowance

```
FUNCTION Config::getSorobanByteAllowance() -> size
    "In test builds:"
    IF IGNORE_MESSAGE_LIMITS_FOR_TESTING:
        return SIZE_MAX / 2
    IF TESTING_MAX_SOROBAN_BYTE_ALLOWANCE > 0:
        return TESTING_MAX_SOROBAN_BYTE_ALLOWANCE
    return MAX_SOROBAN_BYTE_ALLOWANCE
```

---

### getClassicByteAllowance

```
FUNCTION Config::getClassicByteAllowance() -> size
    "In test builds:"
    IF IGNORE_MESSAGE_LIMITS_FOR_TESTING:
        return SIZE_MAX / 2
    IF TESTING_MAX_CLASSIC_BYTE_ALLOWANCE > 0:
        return TESTING_MAX_CLASSIC_BYTE_ALLOWANCE
    return MAX_CLASSIC_BYTE_ALLOWANCE
```

---

### setValidatorWeightConfig

```
FUNCTION Config::setValidatorWeightConfig(validators)
    ASSERT: VALIDATOR_WEIGHT_CONFIG has no value

    GUARD NOT NODE_IS_VALIDATOR → return
        "No reason to populate if node is not a validator"

    vwc = new ValidatorWeightConfig
    highestQuality = LOW
    lowestQuality = CRITICAL
    homeDomainsByQuality = {}

    FOR EACH v IN validators:
        GUARD vwc.mValidatorEntries.insert(v.mKey → v) fails
            → error "Duplicate validator entry"
        MUTATE vwc.mHomeDomainSizes[v.mHomeDomain] += 1
        highestQuality = max(highestQuality, v.mQuality)
        lowestQuality = min(lowestQuality, v.mQuality)
        homeDomainsByQuality[v.mQuality] += v.mHomeDomain

    GUARD NODE_IS_VALIDATOR AND highestQuality == LOW
        → error "At least one validator must have quality higher than LOW"

    "Highest quality level has weight UINT64_MAX"
    MUTATE vwc.mQualityWeights[highestQuality] = UINT64_MAX

    "Assign weights to remaining quality levels"
    FOR q FROM (highestQuality - 1) DOWN TO lowestQuality:
        higherQuality = q + 1
        higherWeight = vwc.mQualityWeights[higherQuality]
        "Add 1 for the virtual org containing this quality level"
        higherOrgs = len(homeDomainsByQuality[higherQuality]) + 1
        "Weight = higher weight / (higherOrgs * 10)"
        MUTATE vwc.mQualityWeights[q] = higherWeight / (higherOrgs * 10)

    "Special case: LOW quality level always has weight 0"
    MUTATE vwc.mQualityWeights[LOW] = 0

    MUTATE VALIDATOR_WEIGHT_CONFIG = vwc
```

---

### getExpectedLedgerCloseTimeTestingOverride

```
FUNCTION Config::getExpectedLedgerCloseTimeTestingOverride() -> optional milliseconds
    IF ARTIFICIALLY_SET_CLOSE_TIME_FOR_TESTING != 0:
        return ARTIFICIALLY_SET_CLOSE_TIME_FOR_TESTING * 1000 milliseconds

    IF ARTIFICIALLY_ACCELERATE_TIME_FOR_TESTING:
        return 1000 milliseconds

    return none
```

---

## Constants

```
CONST CURRENT_LEDGER_PROTOCOL_VERSION = 25  // +1 if ENABLE_NEXT_PROTOCOL_VERSION
CONST STDIN_SPECIAL_NAME = "stdin"
CONST TESTING_ONLY_OPTIONS = { ... }  // set of config keys only valid for testing
CONST TESTING_SUGGESTED_OPTIONS = { "ALLOW_LOCALHOST_FOR_TESTING" }
```

---

## Summary

| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~2776 | ~580 |
| Functions | ~30 | 30 |
