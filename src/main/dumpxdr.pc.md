## Pseudocode: stellar-core/src/main/dumpxdr.cpp

CLI utilities for reading, printing, and signing
XDR-encoded data (transactions, ledger entries, etc.).

### dumpXdrStream

```
function dumpXdrStream(filename, compact):
  match filename against regex for XDR stream types

  switch matched type:
    case "debug-tx-set":
      dumpstream<StoredDebugTransactionSet>(compact)
    case "ledger":
      dumpstream<LedgerHeaderHistoryEntry>(compact)
    case "bucket":
      dumpstream<BucketEntry>(compact)
    case "transactions":
      dumpstream<TransactionHistoryEntry>(compact)
    case "results":
      dumpstream<TransactionHistoryResultEntry>()
    case "meta":
      dumpstream<LedgerCloseMeta>(compact)
    case "scp":
      dumpstream<SCPHistoryEntry>(compact)
    default:
      → error "unrecognized XDR type"
```

### Helper: dumpstream<T>

```
function dumpstream<T>(stream, compact):
  archive = JSONOutputArchive(compact)
  archive.makeArray()
  while stream.readOne(entry):
    archive(entry)
```

### readFile

```
function readFile(filename, base64, proc):
  if filename is stdin or empty:
    in = stdin
  else:
    in = open(filename)

  if base64:
    "process line by line until empty line/space"
    loop:
      read b64 token
      if empty: return
      decode base64 → bytes
      proc(bytes)
    until EOF
  else:
    read entire input → bytes
    proc(bytes)
```

### printXdr

```
function printXdr(filename, filetype, base64,
    compact, rawMode):
  dumpMap = {
    "asset"       → printOneXdr<Asset>,
    "ledgerentry" → printOneXdr<LedgerEntry>,
    "ledgerheader"→ printOneXdr<LedgerHeader>,
    "meta"        → rawMode
      ? printOneXdr<TransactionMeta>
      : printTransactionMeta,
    "result"      → printOneXdr<TransactionResult>,
    "resultpair"  → printOneXdr<ResultPair>,
    "tx"          → printOneXdr<TransactionEnvelope>,
    "txfee"       → printOneXdr<LedgerEntryChanges>,
    "scval"       → printOneXdr<SCVal>
  }

  readFile(filename, base64, data →
    if filetype == "auto":
      for each printer in dumpMap:
        try: printer(data); break
      if none succeeded:
        → error "Could not detect type"
    else:
      find filetype in dumpMap
      GUARD not found
        → error "unknown filetype"
      printer(data))
```

### printTransactionMeta

```
function printTransactionMeta(data, compact):
  meta = deserialize<TransactionMeta>(data)
  normalizeMeta(meta)
    REF: MetaUtils::normalizeMeta
  print as cereal JSON string
```

### readSecret

```
function readSecret(prompt, forceTTY):
  if not isatty(stdin) and not forceTTY:
    → getline(stdin)

  (platform-specific):
  open /dev/tty
  disable echo
  write prompt
  read line (max 256 bytes)
  re-enable echo
  → line
```

### signtxns

```
function signtxns(txEnvs, netId, base64,
    txnStdin, dumpHexTxId):
  sk = SecretKey.fromStrKeySeed(
    readSecret(prompt, txnStdin))

  for each txEnv in txEnvs:
    GUARD signatures at max size
      → error "max signatures"

    payload.networkId = sha256(netId)
    switch txEnv.type:
      case ENVELOPE_TYPE_TX_V0:
        "TransactionV0 and Transaction always
         have the same signatures"
        payload.tx = convertForV13(txEnv).v1.tx
      case ENVELOPE_TYPE_TX:
        payload.tx = txEnv.v1.tx
      case ENVELOPE_TYPE_TX_FEE_BUMP:
        payload.feeBump = txEnv.feeBump.tx

    payloadHash = sha256(xdr_serialize(payload))
    signatures.append(
      hint: getHint(sk.publicKey),
      sig: sk.sign(payloadHash))

    if base64:
      print base64(xdr_serialize(txEnv))
    else:
      write raw bytes

    if dumpHexTxId:
      print hex(payloadHash)
```

### signtxn

```
function signtxn(filename, netId, base64):
  if netId empty:
    netId = env("STELLAR_NETWORK_ID")
  GUARD netId still empty
    → error "missing --netid"

  GUARD not base64 and stdout is terminal
    → error "Refusing binary to terminal"

  readFile(filename, base64, data →
    txEnv = deserialize<TransactionEnvelope>(data)
    signtxns([txEnv], netId, base64, isStdin, false))
```

### priv2pub

```
function priv2pub():
  sk = SecretKey.fromStrKeySeed(
    readSecret("Secret key seed: ", false))
  print sk.publicKey
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 455    | 130        |
| Functions     | 9      | 9          |
