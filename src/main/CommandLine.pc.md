# Pseudocode: main/CommandLine.cpp

CLI argument parsing and subcommand dispatch for stellar-core.

---

CONST MAINTENANCE_LEDGER_COUNT = 1000000 // aggressive maintenance count during bulk catchup

## Internal Types

### ConfigOption

```
ConfigOption:
    logLevel = INFO
    metrics = []
    configFile = ""
    consoleLog = false

CONST COMMON_OPTIONS = [
    ("--conf", has_value=true),
    ("--ll", has_value=true),
    ("--metric", has_value=true),
    ("--help", has_value=false),
    ("--console", has_value=false)
]
```

### ConfigOption::getConfig

```
FUNCTION getConfig(logToFile = true) -> Config:
    configFile = IF mConfigFile is empty THEN "stellar-core.cfg" ELSE mConfigFile

    "yes you really have to do this 3 times"
    setLogLevel(mLogLevel)
    config = loadConfig(configFile)

    setLogFormat(shortKey(config.NODE_SEED.publicKey))
    setLogLevel(mLogLevel)

    IF logToFile:
        IF config.LOG_FILE_PATH is not empty:
            setLoggingToFile(config.LOG_FILE_PATH)
        IF config.LOG_COLOR:
            setLoggingColor(true)

    consoleLogging = (NOT logToFile) OR config.LOG_FILE_PATH is empty OR mConsoleLog
    setLoggingToConsole(consoleLogging)
    setLogLevel(mLogLevel)

    config.REPORT_METRICS = mMetrics
    RETURN config
```

### CommandLine (dispatcher)

```
FUNCTION CommandLine(commands):
    mCommands = commands
    ADD Command("help", "display list of available commands", writeToStream)
    SORT mCommands by name alphabetically
```

### adjustCommandLine

```
FUNCTION adjustCommandLine(args) -> (commandName, remainingTokens):
    command = ""
    remainingTokens = []
    found = false
    optionValue = false

    FOR EACH token IN args:
        IF found OR optionValue:
            APPEND token to remainingTokens
            optionValue = false
        ELSE IF token is an Argument:
            command = token
            found = true
        ELSE:
            "token is an Option"
            commonOption = FIND token in COMMON_OPTIONS
            IF commonOption found:
                APPEND token to remainingTokens
                optionValue = commonOption.has_value
            ELSE:
                RETURN empty  "fallback to deprecated command line syntax"

    RETURN (command, remainingTokens)
```

### selectCommand

```
FUNCTION selectCommand(commandName) -> Command or none:
    command = FIND command in mCommands WHERE name == commandName
    IF found:
        RETURN command

    "fall back to help"
    helpCommand = FIND command in mCommands WHERE name == "help"
    IF found:
        RETURN helpCommand
    RETURN none
```

---

## Helper: runWithHelp

```
FUNCTION runWithHelp(args, parsers, f) -> int:
    isHelp = false
    parser = HelpParser(isHelp)
    FOR EACH p IN parsers:
        parser |= p.parser

    errorMessage = parser.parse(args.commandName, args.args)

    IF errorMessage is empty:
        FOR EACH p IN parsers:
            errorMessage = p.validate()
            IF errorMessage is not empty:
                BREAK

    IF errorMessage is not empty:
        PRINT errorMessage to stderr
        PRINT args.commandDescription to stderr
        PRINT parser usage to stderr
        RETURN 1

    IF isHelp:
        PRINT args.commandDescription to stdout
        PRINT parser usage to stdout
        RETURN 0

    RETURN f()
```

## Helper: parseCatchup

```
FUNCTION parseCatchup(catchupString, hash, extraValidation) -> CatchupConfiguration:
    separatorIndex = FIND "/" in catchupString
    GUARD separatorIndex exists
        → error("catchup value should be <DESTINATION-LEDGER/LEDGER-COUNT>")

    mode = IF extraValidation THEN OFFLINE_COMPLETE ELSE OFFLINE_BASIC
    ledger = parseLedger(catchupString before separator)
    count = parseLedgerCount(catchupString after separator)

    IF hash is empty:
        RETURN CatchupConfiguration(ledger, count, mode)
    ELSE:
        RETURN CatchupConfiguration((ledger, hexToBin256(hash)), count, mode)
```

**Calls**: [parseLedger](ApplicationUtils.pc.md#parseLedger) | [parseLedgerCount](ApplicationUtils.pc.md#parseLedgerCount)

## Helper: maybeSetMetadataOutputStream

```
FUNCTION maybeSetMetadataOutputStream(cfg, stream):
    GUARD stream is not empty → return
    GUARD cfg.METADATA_OUTPUT_STREAM is empty
        → error("Command-line --metadata-output-stream conflicts with config-file METADATA_OUTPUT_STREAM")
    MUTATE cfg.METADATA_OUTPUT_STREAM = stream
```

---

## Subcommand: diagBucketStats

```
FUNCTION diagBucketStats(args) -> int:
    bucketFile = ""
    aggAccountStats = false

    RETURN runWithHelp(args, [fileNameParser, aggAccountStatsOpt], {
        diagnostics::bucketStats(bucketFile, aggAccountStats)
        RETURN 0
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [bucketStats](Diagnostics.pc.md#bucketStats)

## Subcommand: runReplayDebugMeta

```
FUNCTION runReplayDebugMeta(args) -> int:
    targetLedger = 0  "0 means replay all available tx meta"
    configOption = ConfigOption()
    metaDir = "."

    RETURN runWithHelp(args, [configurationParser, historyLedgerNumber, metaDirParser], {
        cfg = configOption.getConfig()
        cfg.setNoListen()
        cfg.AUTOMATIC_SELF_CHECK_PERIOD = 0

        app = Application.create(clock, cfg, inMemory=false)
        app.start()

        catchupWork = app.workScheduler.execute(ReplayDebugMetaWork(targetLedger, metaDir))
        IF catchupWork.state == SUCCESS:
            RETURN 0
        ELSE:
            RETURN 1
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [ConfigOption::getConfig](#configoptiongetconfig)

## Subcommand: runCatchup

```
FUNCTION runCatchup(args) -> int:
    configOption = ConfigOption()
    catchupString = ""
    outputFile = ""
    archive = ""
    trustedCheckpointHashesFile = ""
    completeValidation = false
    inMemory = false
    forceUntrusted = false
    hash = ""
    stream = ""

    "validate catchup string by attempting to parse it"
    "validate archive name: 'any', empty, or must exist in config.HISTORY"

    RETURN runWithHelp(args, [...parsers...], {
        config = configOption.getConfig()
        "Don't call setNoListen - might want /info HTTP endpoint during catchup"
        config.RUN_STANDALONE = true
        config.MANUAL_CLOSE = true
        config.DISABLE_BUCKET_GC = disableBucketGC

        IF config.AUTOMATIC_MAINTENANCE_PERIOD > 0 AND config.AUTOMATIC_MAINTENANCE_COUNT > 0:
            "Turn up maintenance aggressiveness during bulk catchup"
            config.AUTOMATIC_MAINTENANCE_PERIOD = 30 seconds
            config.AUTOMATIC_MAINTENANCE_COUNT = MAINTENANCE_LEDGER_COUNT

        maybeSetMetadataOutputStream(config, stream)

        app = Application.create(clock, config, inMemory)
        archivePtr = app.historyArchiveManager.getHistoryArchive(archive)
        IF archive == "any" (case-insensitive):
            archivePtr = selectRandomReadableHistoryArchive()

        cc = parseCatchup(catchupString, hash, completeValidation)

        GUARD NOT (trustedCheckpointHashesFile is not empty AND hash is not empty)
            → error("Either --trusted-checkpoint-hashes or --trusted-hash, not both")

        IF trustedCheckpointHashesFile is not empty:
            GUARD isLastLedgerInCheckpoint(cc.toLedger())
                → error("destination ledger not a checkpoint boundary")
            h = loadHashFromJsonOutput(cc.toLedger(), trustedCheckpointHashesFile)
            GUARD h is not zero
                → error("destination ledger not found in trusted checkpoints file")
            cc = CatchupConfiguration((cc.toLedger(), h), cc.count(), cc.mode())

        result = catchup(app, cc, catchupInfo, archivePtr)
        IF catchupInfo is not null:
            writeCatchupInfo(catchupInfo, outputFile)

        RETURN result
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [parseCatchup](#helper-parsecatchup) | [maybeSetMetadataOutputStream](#helper-maybesetmetadataoutputstream) | [catchup](ApplicationUtils.pc.md#catchup)

## Subcommand: runPublish

```
FUNCTION runPublish(args) -> int:
    configOption = ConfigOption()

    RETURN runWithHelp(args, [configurationParser], {
        config = configOption.getConfig()
        config.setNoListen()
        app = Application.create(clock, config, inMemory=false)
        RETURN publish(app)
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [publish](ApplicationUtils.pc.md#publish)

## Subcommand: runWriteVerifiedCheckpointHashes

```
FUNCTION runWriteVerifiedCheckpointHashes(args) -> int:
    outputFile = ""
    trustedHashFile = none
    startLedger = 0
    startHash = ""
    fromLedger = none
    configOption = ConfigOption()

    RETURN runWithHelp(args, [...parsers...], {
        GUARD outputFile is not empty → error("Must specify --output-file"), RETURN 1
        GUARD NOT (fromLedger AND trustedHashFile both set)
            → error("Cannot specify both --from-ledger and --trusted-hash-file"), RETURN 1

        IF trustedHashFile set:
            "Parse latest hash before starting app for early validation"
            latestTrustedHashPair = loadLatestHashPairFromJsonOutput(trustedHashFile)

        cfg = configOption.getConfig()
        cfg.QUORUM_INTERSECTION_CHECKER = false
        cfg.MODE_DOES_CATCHUP = false

        app = Application.create(clock, cfg, inMemory=false)
        app.start()

        "Crank event loop until authenticated ledger hash pair is available"
        WHILE NOT (io stopped OR authPair.hash set):
            clock.crank()
            setAuthenticatedLedgerHashPair(app, authPair, startLedger, startHash)

        IF authPair.hash set:
            app.overlayManager.shutdown()
            app.herder.shutdown()
            app.workScheduler.execute(WriteVerifiedCheckpointHashesWork(
                authPair, outputFile, trustedHashFile, latestTrustedHashPair, fromLedger))
            app.gracefulStop()
            RETURN 0
        ELSE:
            app.gracefulStop()
            RETURN 1
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [setAuthenticatedLedgerHashPair](ApplicationUtils.pc.md#setAuthenticatedLedgerHashPair)

## Subcommand: runConvertId

```
FUNCTION runConvertId(args) -> int:
    id = ""
    RETURN runWithHelp(args, [requiredArgParser(id, "ID")], {
        logKey(stdout, id)
        RETURN 0
    })
```

## Subcommand: runDumpXDR

```
FUNCTION runDumpXDR(args) -> int:
    xdr = ""
    compact = false
    RETURN runWithHelp(args, [compactParser, fileNameParser], {
        dumpXdrStream(xdr, compact)
        RETURN 0
    })
```

**Calls**: [dumpXdrStream](dumpxdr.pc.md#dumpXdrStream)

## Subcommand: runDumpWasm

```
FUNCTION runDumpWasm(args) -> int:
    configOption = ConfigOption()
    hash = ""
    dir = ""
    RETURN runWithHelp(args, [configurationParser, wasmHashParser, outputDirParser], {
        dumpWasmBlob(configOption.getConfig(), hash, dir)
        RETURN 0
    })
```

**Calls**: [dumpWasmBlob](dumpxdr.pc.md#dumpWasmBlob)

## Subcommand: runEncodeAsset

```
FUNCTION runEncodeAsset(args) -> int:
    code = ""
    issuer = ""

    RETURN runWithHelp(args, [codeParser, issuerParser], {
        IF code is empty AND issuer is empty:
            asset.type = NATIVE
        ELSE IF code is empty OR issuer is empty:
            error("If one of code or issuer is defined, the other must be defined")
        ELSE IF code.length <= 4:
            asset.type = CREDIT_ALPHANUM4
            asset.alphaNum4.assetCode = code
            asset.alphaNum4.issuer = fromStrKey(issuer)
        ELSE IF code.length <= 12:
            asset.type = CREDIT_ALPHANUM12
            asset.alphaNum12.assetCode = code
            asset.alphaNum12.issuer = fromStrKey(issuer)
        ELSE:
            error("Asset code must be <= 12 characters")

        PRINT base64(xdr_encode(asset))
        RETURN 0
    })
```

## Subcommand: runForceSCP

```
FUNCTION runForceSCP(args) -> int:
    configOption = ConfigOption()
    reset = false
    RETURN runWithHelp(args, [configurationParser, resetOption], {
        setForceSCPFlag()
        RETURN 0
    })
```

**Calls**: [setForceSCPFlag](ApplicationUtils.pc.md#setForceSCPFlag)

## Subcommand: runGenSeed

```
FUNCTION runGenSeed(args) -> int:
    RETURN runWithHelp(args, [], {
        genSeed()
        RETURN 0
    })
```

## Subcommand: runHttpCommand

```
FUNCTION runHttpCommand(args) -> int:
    configOption = ConfigOption()
    command = ""
    RETURN runWithHelp(args, [configurationParser, requiredArg(command)], {
        httpCommand(command, configOption.getConfig(logToFile=false).HTTP_PORT)
        RETURN 0
    })
```

## Subcommand: runSelfCheck

```
FUNCTION runSelfCheck(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        RETURN selfCheck(configOption.getConfig())
    })
```

**Calls**: [selfCheck](ApplicationUtils.pc.md#selfCheck)

## Subcommand: runMergeBucketList

```
FUNCTION runMergeBucketList(args) -> int:
    configOption = ConfigOption()
    outputDir = "."
    RETURN runWithHelp(args, [configurationParser, outputDirParser], {
        RETURN mergeBucketList(configOption.getConfig(), outputDir)
    })
```

**Calls**: [mergeBucketList](ApplicationUtils.pc.md#mergeBucketList)

## Subcommand: runDumpStateArchivalStatistics

```
FUNCTION runDumpStateArchivalStatistics(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        RETURN dumpStateArchivalStatistics(configOption.getConfig())
    })
```

## Subcommand: runDumpLedger

```
FUNCTION runDumpLedger(args) -> int:
    configOption = ConfigOption()
    outputFile = ""
    filterQuery = none
    lastModifiedLedgerCount = none
    limit = none
    groupBy = none
    aggregate = none
    dumpHotArchive = false
    includeAllStates = false

    RETURN runWithHelp(args, [...parsers...], {
        RETURN dumpLedger(configOption.getConfig(), outputFile, filterQuery,
                          lastModifiedLedgerCount, limit, groupBy,
                          aggregate, dumpHotArchive, includeAllStates)
    })
```

**Calls**: [dumpLedger](ApplicationUtils.pc.md#dumpLedger)

## Subcommand: runNewDB

```
FUNCTION runNewDB(args) -> int:
    configOption = ConfigOption()
    minimalForInMemoryMode = false  "DEPRECATED, ignored"

    RETURN runWithHelp(args, [configurationParser, minimalDBParser], {
        cfg = configOption.getConfig()
        initializeDatabase(cfg)
        RETURN 0
    })
```

**Calls**: [initializeDatabase](ApplicationUtils.pc.md#initializeDatabase)

## Subcommand: runUpgradeDB

```
FUNCTION runUpgradeDB(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        cfg = configOption.getConfig()
        cfg.setNoListen()
        Application.create(clock, cfg, inMemory=false)
        "creating the application performs the schema upgrade"
        RETURN 0
    })
```

## Subcommand: getSettingsUpgradeTransactions

```
FUNCTION getSettingsUpgradeTransactions(args) -> int:
    netId = ""
    seqNum = 0
    base64Xdr = ""
    additionalResourceFee = 0
    signTxs = false

    RETURN runWithHelp(args, [...parsers...], {
        upgradeSet = xdr_decode(base64_decode(base64Xdr))
        pk = fromStrKey(id)

        "Build 4 transactions for settings upgrade pipeline"
        restoreTx = getWasmRestoreTx(pk, seqNum + 1, additionalResourceFee)
        uploadTx = getUploadTx(pk, seqNum + 2, 0)
        createTx = getCreateTx(pk, uploadTx.contractCodeLedgerKey, netId, seqNum + 3, additionalResourceFee)
        invokeTx = getInvokeTx(pk, ..., contractID, upgradeSet, seqNum + 4, additionalResourceFee)

        IF signTxs:
            signtxns([restoreTx, uploadTx, createTx, invokeTx], netId)
        ELSE:
            "Print each unsigned transaction envelope as base64 with its signing hash"
            FOR EACH tx IN [uploadTx, createTx, invokeTx]:
                PRINT base64(tx)
                PRINT hex(sha256(signaturePayload(netId, tx)))

        PRINT base64(upgradeSetKey)
        RETURN 0
    })
```

**Calls**: [getWasmRestoreTx](SettingsUpgradeUtils.pc.md#getWasmRestoreTx) | [getUploadTx](SettingsUpgradeUtils.pc.md#getUploadTx) | [getCreateTx](SettingsUpgradeUtils.pc.md#getCreateTx) | [getInvokeTx](SettingsUpgradeUtils.pc.md#getInvokeTx) | [signtxns](dumpxdr.pc.md#signtxns)

## Subcommand: runPrintPublishQueue

```
FUNCTION runPrintPublishQueue(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        cfg = configOption.getConfig()
        cfg.setNoListen()
        app = Application.create(clock, cfg, inMemory=false)
        FOR EACH has IN getPublishQueueStates(app.config):
            serialize has as JSON to stdout
        RETURN 0
    })
```

## Subcommand: runCheckQuorumIntersection

```
FUNCTION runCheckQuorumIntersection(args) -> int:
    configOption = ConfigOption()
    cfg = none
    jsonPath = ""
    resultJson = ""
    analyzeCriticalGroups = false
    timeLimitMs = 5000
    memoryLimitBytes = 100 MiB
    v2 = true

    FUNCTION runV2() -> int:
        status = networkEnjoysQuorumIntersection(
            jsonPath, timeLimitMs, memoryLimitBytes, analyzeCriticalGroups, resultJson)
        IF status == UNSAT:
            "Network enjoys quorum intersection"
        ELSE IF status == SAT:
            "Network does not enjoy quorum intersection"
        ELSE:
            "UNKNOWN - checker did not finish"
        RETURN status as int

    FUNCTION runV1() -> int:
        IF checkQuorumIntersectionFromJson(jsonPath, cfg):
            RETURN 0  "enjoys intersection"
        ELSE:
            RETURN 1  "does not enjoy intersection"

    RETURN runWithHelp(args, [...parsers...], {
        IF configFile is empty:
            "Set up logging without config"
            setLoggingToConsole(true)
            setLogLevel(configOption.logLevel)
        ELSE:
            cfg = configOption.getConfig(logToFile=true)

        IF v2 AND resultJson is empty:
            error("When using --v2, --result-json must be specified")
            RETURN -1

        RETURN IF v2 THEN runV2() ELSE runV1()
    })
```

## Subcommand: runNewHist

```
FUNCTION runNewHist(args) -> int:
    configOption = ConfigOption()
    newHistories = []
    RETURN runWithHelp(args, [configurationParser, requiredArg(newHistories)], {
        RETURN initializeHistories(configOption.getConfig(), newHistories)
    })
```

**Calls**: [initializeHistories](ApplicationUtils.pc.md#initializeHistories)

## Subcommand: runOfflineInfo

```
FUNCTION runOfflineInfo(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        showOfflineInfo(configOption.getConfig(), outputAsJson=true)
        RETURN 0
    })
```

**Calls**: [showOfflineInfo](ApplicationUtils.pc.md#showOfflineInfo)

## Subcommand: runPrintXdr

```
FUNCTION runPrintXdr(args) -> int:
    xdr = ""
    fileType = "auto"
    base64 = false
    compact = false
    rawMode = false

    RETURN runWithHelp(args, [fileNameParser, fileTypeOpt, base64Parser, compactParser, rawModeOpt], {
        printXdr(xdr, fileType, base64, compact, rawMode)
        RETURN 0
    })
```

**Calls**: [printXdr](dumpxdr.pc.md#printXdr)

## Subcommand: runReportLastHistoryCheckpoint

```
FUNCTION runReportLastHistoryCheckpoint(args) -> int:
    configOption = ConfigOption()
    outputFile = ""
    RETURN runWithHelp(args, [configurationParser, outputFileParser], {
        reportLastHistoryCheckpoint(configOption.getConfig(), outputFile)
        RETURN 0
    })
```

**Calls**: [reportLastHistoryCheckpoint](ApplicationUtils.pc.md#reportLastHistoryCheckpoint)

## Subcommand: run (main node)

```
FUNCTION run(args) -> int:
    configOption = ConfigOption()
    disableBucketGC = false
    stream = ""
    waitForConsensus = false
    inMemory = false      "DEPRECATED, ignored"
    startAtLedger = 0     "DEPRECATED, ignored"
    startAtHash = ""      "DEPRECATED, ignored"

    RETURN runWithHelp(args, [...parsers...], {
        "First, craft and validate the configuration"
        cfg = configOption.getConfig()
        cfg.DISABLE_BUCKET_GC = disableBucketGC

        IF cfg.OP_APPLY_SLEEP_TIME_DURATION_FOR_TESTING is not empty
                OR cfg.OP_APPLY_SLEEP_TIME_WEIGHT_FOR_TESTING is not empty:
            cfg.MODE_STORES_HISTORY_MISC = false

        maybeSetMetadataOutputStream(cfg, stream)
        cfg.FORCE_SCP = IF cfg.NODE_IS_VALIDATOR THEN (NOT waitForConsensus) ELSE false

        IF cfg.MANUAL_CLOSE:
            GUARD cfg.NODE_IS_VALIDATOR
                → error("MANUAL_CLOSE requires NODE_IS_VALIDATOR"), RETURN 1
            IF cfg.RUN_STANDALONE:
                clockMode = VIRTUAL_TIME
                IF cfg.AUTOMATIC_MAINTENANCE_COUNT != 0
                        OR cfg.AUTOMATIC_MAINTENANCE_PERIOD != 0:
                    "MANUAL_CLOSE + RUN_STANDALONE induces virtual time, which requires"
                    "automatic maintenance to be disabled"
                    cfg.AUTOMATIC_MAINTENANCE_COUNT = 0
                    cfg.AUTOMATIC_MAINTENANCE_PERIOD = 0

        "Second, setup the app with the final configuration"
        clock = VirtualClock(clockMode)
        app = setupApp(cfg, clock)
        GUARD app is not null
            → error("Unable to setup the application to run"), RETURN 1

        "Run the application outside of catch block to properly capture crashes"
        RETURN runApp(app)
    })
```

**Calls**: [runWithHelp](#helper-runwithhelp) | [maybeSetMetadataOutputStream](#helper-maybesetmetadataoutputstream) | [setupApp](ApplicationUtils.pc.md#setupApp) | [runApp](ApplicationUtils.pc.md#runApp)

## Subcommand: runSecToPub

```
FUNCTION runSecToPub(args) -> int:
    RETURN runWithHelp(args, [], {
        priv2pub()
        RETURN 0
    })
```

## Subcommand: runSignTransaction

```
FUNCTION runSignTransaction(args) -> int:
    transaction = ""
    netId = ""
    base64 = false

    RETURN runWithHelp(args, [fileNameParser, netIdParser, base64Parser], {
        signtxn(transaction, netId, base64)
        RETURN 0
    })
```

**Calls**: [signtxn](dumpxdr.pc.md#signtxn)

## Subcommand: runVersion

```
FUNCTION runVersion(args) -> int:
    rustVersions = get_soroban_version_info(CURRENT_LEDGER_PROTOCOL_VERSION)

    PRINT STELLAR_CORE_VERSION
    PRINT "ledger protocol version:" CURRENT_LEDGER_PROTOCOL_VERSION
    PRINT "rust version:" get_rustc_version()

    FOR EACH host IN rustVersions:
        PRINT host package version, git version, ledger protocol version,
              pre-release version, xdr package/git/base-xdr versions

    RETURN 0
```

---

## BUILD_TESTS-only subcommands

### runLoadXDR

```
FUNCTION runLoadXDR(args) -> int:
    configOption = ConfigOption()
    xdr = ""
    RETURN runWithHelp(args, [configurationParser, fileNameParser], {
        loadXdr(configOption.getConfig(), xdr)
        RETURN 0
    })
```

### runRebuildLedgerFromBuckets

```
FUNCTION runRebuildLedgerFromBuckets(args) -> int:
    configOption = ConfigOption()
    RETURN runWithHelp(args, [configurationParser], {
        rebuildLedgerFromBuckets(configOption.getConfig())
        RETURN 0
    })
```

### runFuzz

```
FUNCTION runFuzz(args) -> int:
    logLevel = FATAL
    fileName = ""
    outputFile = ""
    processID = 0
    fuzzerMode = OVERLAY  "default"
    fuzzerModeArg = "overlay"

    RETURN runWithHelp(args, [...parsers...], {
        setLogLevel(logLevel)
        IF outputFile is not empty:
            setLoggingToFile(outputFile)
        fuzz(fileName, metrics, processID, fuzzerMode)
        RETURN 0
    })
```

### runGenFuzz

```
FUNCTION runGenFuzz(args) -> int:
    logLevel = FATAL
    fileName = ""
    outputFile = ""
    fuzzerMode = OVERLAY
    fuzzerModeArg = "overlay"

    RETURN runWithHelp(args, [...parsers...], {
        setLogLevel(logLevel)
        IF outputFile is not empty:
            setLoggingToFile(outputFile)
        createFuzzer(processID, fuzzerMode).genFuzz(fileName)
        RETURN 0
    })
```

### runApplyLoad

```
FUNCTION runApplyLoad(args) -> int:
    configOption = ConfigOption()
    mode = LIMIT_BASED
    modeArg = "ledger-limits"

    RETURN runWithHelp(args, [configurationParser, applyLoadModeParser], {
        config = configOption.getConfig()
        config.RUN_STANDALONE = true
        config.MANUAL_CLOSE = true
        config.USE_CONFIG_FOR_GENESIS = true
        config.TESTING_UPGRADE_MAX_TX_SET_SIZE = 1000
        config.LEDGER_PROTOCOL_VERSION = CURRENT_LEDGER_PROTOCOL_VERSION

        IF mode == MAX_SAC_TPS:
            GUARD config.APPLY_LOAD_MAX_SAC_TPS_MIN_TPS < config.APPLY_LOAD_MAX_SAC_TPS_MAX_TPS
                → error("MIN_TPS must be less than MAX_TPS")
            "For now, metrics are expensive at high parallel load - disable them"
            config.DISABLE_SOROBAN_METRICS_FOR_TESTING = true
            config.METADATA_OUTPUT_STREAM = ""
            config.METADATA_DEBUG_LEDGERS = 0
            "Apply Load may exceed TX_SET byte size limits, so ignore them"
            config.IGNORE_MESSAGE_LIMITS_FOR_TESTING = true

        app = Application.create(clock, config)
        app.start()

        "Construct and set up the apply load benchmarking harness"
        al = ApplyLoad(app, mode)

        IF mode == LIMIT_BASED AND publishEnabled:
            "Publish checkpoint before benchmark so bucket list is observable"
            waitForCheckpointPublish()
            WHILE NOT publishCheckpointOnLedgerClose(lastClosedLedger):
                al.closeLedger([])
            waitForCheckpointPublish()

        "Clear metrics for clean benchmark measurement"

        IF mode == MAX_SAC_TPS:
            al.findMaxSacTps()
            RETURN 0

        GUARD config.APPLY_LOAD_NUM_LEDGERS > 0
            → error("APPLY_LOAD_NUM_LEDGERS must be greater than 0")

        FOR i = 0 TO config.APPLY_LOAD_NUM_LEDGERS - 1:
            app.bucketManager.liveBucketList.resolveAllFutures()
            ASSERT: liveBucketList.futuresAllResolved()
            al.benchmark()

        "Report performance metrics: ledger close times, CPU instruction ratios,"
        "utilization stats (tx count, instruction, tx size, disk read/write)"

        RETURN 0
    })
```

### runGenerateSyntheticLoad

```
FUNCTION runGenerateSyntheticLoad(args) -> int:
    outputFile = "stellar-load-transactions.xdr"
    numTransactions = 1000
    numAccounts = 100
    offset = 0
    configOption = ConfigOption()

    RETURN runWithHelp(args, [...parsers...], {
        cfg = configOption.getConfig()
        cfg.setNoListen()
        cfg.USE_CONFIG_FOR_GENESIS = true

        app = Application.create(clock, cfg, inMemory=true)
        app.start()
        ASSERT: lastClosedLedger.version == CURRENT_LEDGER_PROTOCOL_VERSION

        generateTransactions(app, outputFile, numTransactions, numAccounts, offset)
        RETURN 0
    })
```

---

## Entry Point: handleCommandLine

```
FUNCTION handleCommandLine(argc, argv) -> int:
    commandLine = CommandLine([
        ("catchup",                     runCatchup),
        ("replay-debug-meta",           runReplayDebugMeta),
        ("verify-checkpoints",          runWriteVerifiedCheckpointHashes),
        ("convert-id",                  runConvertId),
        ("diag-bucket-stats",           diagBucketStats),
        ("dump-ledger",                 runDumpLedger),
        ("dump-xdr",                    runDumpXDR),
        ("dump-wasm",                   runDumpWasm),
        ("encode-asset",                runEncodeAsset),
        ("force-scp",                   runForceSCP),
        ("gen-seed",                    runGenSeed),
        ("http-command",                runHttpCommand),
        ("self-check",                  runSelfCheck),
        ("merge-bucketlist",            runMergeBucketList),
        ("dump-archival-stats",         runDumpStateArchivalStatistics),
        ("new-db",                      runNewDB),
        ("new-hist",                    runNewHist),
        ("offline-info",                runOfflineInfo),
        ("print-xdr",                   runPrintXdr),
        ("publish",                     runPublish),
        ("report-last-history-checkpoint", runReportLastHistoryCheckpoint),
        ("run",                         run),
        ("sec-to-pub",                  runSecToPub),
        ("sign-transaction",            runSignTransaction),
        ("upgrade-db",                  runUpgradeDB),
        ("get-settings-upgrade-txs",    getSettingsUpgradeTransactions),
        ("check-quorum-intersection",   runCheckQuorumIntersection),
        ("print-publish-queue",         runPrintPublishQueue),
        BUILD_TESTS_ONLY:
        ("load-xdr",                    runLoadXDR),
        ("rebuild-ledger-from-buckets", runRebuildLedgerFromBuckets),
        ("fuzz",                        runFuzz),
        ("gen-fuzz",                    runGenFuzz),
        ("test",                        runTest),
        ("apply-load",                  runApplyLoad),
        ("pregenerate-loadgen-txs",     runGenerateSyntheticLoad),
        END_BUILD_TESTS
        ("version",                     runVersion)
    ])

    adjustedCommandLine = commandLine.adjustCommandLine(argc, argv)
    command = commandLine.selectCommand(adjustedCommandLine.first)
    didDefaultToHelp = command.name != adjustedCommandLine.first

    args = CommandLineArgs(exeName="stellar-core",
                           commandName=exeName + " " + command.name,
                           description=command.description,
                           remainingArgs=adjustedCommandLine.second)

    IF command.name IN ["run", "fuzz", "test"]:
        "Run outside of catch block so we properly capture crashes"
        RETURN command.run(args)

    result = command.run(args)  "may raise exception"
    RETURN IF didDefaultToHelp THEN 1 ELSE result
```

**Calls**: [adjustCommandLine](#adjustcommandline) | [selectCommand](#selectcommand) | [runCatchup](#subcommand-runcatchup) | [run](#subcommand-run-main-node) | [runVersion](#subcommand-runversion)

---

## Summary

| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~2272 | ~450 |
| Functions | ~40 (incl. parsers + subcommands) | 35 |
| Subcommands | 28 production + 7 test-only | 28 + 7 |
