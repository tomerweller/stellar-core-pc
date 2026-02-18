## Pseudocode: stellar-core/src/ledger/P23HotArchiveBugData.cpp

Static data file containing base64-encoded XDR representations of ledger
entries that were corrupted by a protocol-23 hot archive bug. Used at
runtime by `P23HotArchiveBug.h` to identify and handle these known-bad
entries during archive verification and replay.

---

### Constant Array

```
CONST P23_CORRUPTED_HOT_ARCHIVE_ENTRIES:
  array of P23_CORRUPTED_HOT_ARCHIVE_ENTRIES_COUNT
    base64-encoded XDR strings

  "Each string is a serialized LedgerEntry that was"
  "incorrectly written to the hot archive during"
  "protocol 23. The entries include corrupted Soroban"
  "contract data (balances, staking data, pool"
  "balances, user deposits, LP tokens, smart wallet"
  "configs, listing agreements, user agreements)."
```

NOTE: ~10,059 lines of base64 data. The constant is
referenced by `P23HotArchiveBug.h` to check whether
a given entry matches one of these known-corrupted
entries so it can be excluded or handled specially
during catchup and archive verification.

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 10059  | ~5         |
| Functions     | 0      | 0          |

Pure data file — no logic. A single large constant array of
base64-encoded XDR entries representing known-corrupted hot
archive entries from the protocol-23 bug.
