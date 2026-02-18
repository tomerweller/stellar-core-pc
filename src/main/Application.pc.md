## Pseudocode: stellar-core/src/main/Application.cpp

Factory and validation for the Application object.

### validateNetworkPassphrase

```
function validateNetworkPassphrase(app):
  passphrase = app.config.NETWORK_PASSPHRASE
  GUARD passphrase is empty
    → error "NETWORK_PASSPHRASE not configured"

  prev = persistentState.getState(
    kNetworkPassphrase)

  if prev is empty:
    persistentState.setState(
      kNetworkPassphrase, passphrase)
  else if passphrase != prev:
    → error "NETWORK_PASSPHRASE does not match
             previous NETWORK_PASSPHRASE"
```

### Application::create

```
function create(clock, cfg, newDB, forceRebuild):
  → create<ApplicationImpl>(
      clock, cfg, newDB, forceRebuild)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 35     | 18         |
| Functions     | 2      | 2          |
