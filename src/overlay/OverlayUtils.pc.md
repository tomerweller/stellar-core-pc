## Pseudocode: stellar-core/src/overlay/OverlayUtils.cpp

### logErrorOrThrow

"Logs an error. In testing, also throw an exception. Otherwise, add a note to report the bug."

```
log error: message
@testing:
  throw runtime_error(message)
@production:
  log error: REPORT_INTERNAL_BUG
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 19     | 6          |
| Functions     | 1      | 1          |
