## Pseudocode: stellar-core/src/herder/Herder.cpp

Constants definition file for the Herder subsystem. Defines timing
parameters, validity brackets, and resource limits used across SCP
consensus and transaction flooding.

### Constants

```
CONST TARGET_LEDGER_CLOSE_TIME_BEFORE_V23_MS = 5000
    // 5s target close time for protocols < 23

CONST MAX_SCP_TIMEOUT_SECONDS = 240
    // Maximum SCP nomination/ballot timeout

CONST CONSENSUS_STUCK_TIMEOUT_SECONDS = 35
    // Threshold for detecting stuck consensus

CONST OUT_OF_SYNC_RECOVERY_TIMER = 10s
    // Delay before attempting out-of-sync recovery

CONST SEND_LATEST_CHECKPOINT_DELAY = 2s
    // Delay before sending latest checkpoint

CONST NODE_EXPIRATION_SECONDS = 240
    // Time before a node is considered expired

CONST LEDGER_VALIDITY_BRACKET = 100
    // "the value should be in the order of how many
    //  ledgers can close ahead given
    //  CONSENSUS_STUCK_TIMEOUT_SECONDS"

CONST TIMERS_THRESHOLD_NANOSEC = 5_000_000
    // 5ms threshold for timer warnings

CONST SCP_EXTRA_LOOKBACK_LEDGERS = 3
    // Extra ledgers to keep for SCP state

CONST TX_SET_GC_DELAY = 1 minute
    // Delay before garbage-collecting tx sets

CONST CHECK_FOR_DEAD_NODES_MINUTES = 15
    // Interval for dead node detection

CONST FLOW_CONTROL_BYTES_EXTRA_BUFFER = 2000
    // Extra buffer bytes for flow control
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 18     | 18         |
| Functions     | 0      | 0          |
