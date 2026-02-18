## Pseudocode: stellar-core/src/database/DatabaseConnectionString.cpp

Utility to redact passwords from database connection strings.

### removePasswordFromConnectionString

```
fn removePasswordFromConnectionString(connectionString):
  "Build regex to match connection string format:
   scheme://param=value... password=value param=value..."

  pattern = build regex:
    group1: scheme + "://"
    group2: preceding key=value pairs
    group3: "password" + separator
    (match password value to redact)
    group4: spacing
    group5: trailing key=value pairs

  → regex_replace(connectionString, pattern,
      "$1$2password$3********$4$5")
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 18     | 12         |
| Functions     | 1      | 1          |
