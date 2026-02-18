# Pseudocode: stellar-core/src/util/JitterInjection.cpp

## Module: Thread jitter injection for testing (BUILD_THREAD_JITTER only)

---

### JitterInjector::initialize

```
ASSERT: threadIsMain()
gJitterRandEngineSeed = testSeed
gJitterRandEngine.seed(testSeed)
resetStats()
```

**Calls**: [threadIsMain](GlobalChecks.pc.md#threadIsMain) | [resetStats](#resetStats)

### JitterInjector::resetStats

```
sInjectionCount = 0
sDelayCount = 0
```

### JitterInjector::configure

```
gJitterConfig = cfg
```

### JitterInjector::injectDelay

```
if RNG not initialized for this thread:
  seed thread-local RNG from global seed
  mark initialized

if probability < 0: use config default
if minNs == 0: use config default
if maxNs == 0: use config default

GUARD maxNs < minNs → ERROR "invalid delay range"
sInjectionCount++

probability = clamp(probability, 0, 100)
roll = rand_uniform(0, 100)
GUARD roll >= probability → return false

delayNs = rand_uniform(minNs, maxNs)
sDelayCount++
sleep_for(delayNs nanoseconds)
→ true
```

### JitterInjector::yield

```
sInjectionCount++
thread_yield()
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~70    | ~30        |
| Functions    | 5      | 5          |
