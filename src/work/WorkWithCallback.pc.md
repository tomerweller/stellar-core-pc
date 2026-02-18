## Pseudocode: stellar-core/src/work/WorkWithCallback.cpp

A BasicWork subclass that executes a user-provided callback function.

### WorkWithCallback (constructor)

```
fn WorkWithCallback(app, name, callback):
  super BasicWork(app, name, RETRY_NEVER)
  mCallback = callback

  GUARD !mCallback → error
    "Must provide a valid function.
     Use BasicWork if a callback is not needed."
```

### onRun

```
fn onRun():
  res = mCallback(mApp)

  if callback threw runtime error:
    → WORK_FAILURE

  if !res:
    → WORK_FAILURE

  → WORK_SUCCESS
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 14         |
| Functions     | 2      | 2          |
