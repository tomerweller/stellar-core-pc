## Pseudocode: stellar-core/src/bucket/BucketMergeMap.cpp

Tracks bucket merge mappings: which input buckets (curr + snap +
shadows) produce which output buckets. Used to avoid re-running
merges whose outputs are already known.

### Helper: getMergeKeyHashes

```
getMergeKeyHashes(key):
  hashes = {}
  hashes.insert(key.inputCurrBucket)
  hashes.insert(key.inputSnapBucket)
  for each shadow in key.inputShadowBuckets:
    hashes.insert(shadow)
  → hashes
```

### recordMerge

```
recordMerge(input, output):
  mMergeKeyToOutput[input] = output
  mOutputToMergeKey[output] = input

  for each inputHash in getMergeKeyHashes(input):
    mInputToOutput[inputHash] = output
```

### forgetAllMergesProducing

```
forgetAllMergesProducing(outputBeingDropped):
  ret = {}

  for each merge where output == outputBeingDropped
      in mOutputToMergeKey:
    ASSERT: output == outputBeingDropped
    ret.insert(mergeKey)

    "It's possible for the same output to occur
     for multiple merge keys (e.g. a+b and b+a)"
    if mOutputToMergeKey.size > mMergeKeyToOutput.size
       or mMergeKeyToOutput.size > mInputToOutput.size:
      warn "inconsistent map sizes"

    "Remove all (in, out) pairs from decomposed
     mapping mInputToOutput"
    for each inputHash in getMergeKeyHashes(mergeKey):
      for each mergeUsingInput where
          input == inputHash in mInputToOutput:
        if mergeUsingInput.output == outputBeingDropped:
          mInputToOutput.erase(mergeUsingInput)
          break

    "Erase forward mapping mergeKey => output;
     loop step erases reverse output => mergeKey"
    mMergeKeyToOutput.erase(mergeKey)

  → ret
```

### findMergeFor

```
findMergeFor(input, out output):
  i = mMergeKeyToOutput.find(input)
  if found:
    output = i.second
    → true
  → false
```

### getOutputsUsingInput

```
getOutputsUsingInput(input, out outputs):
  for each (hash, output) where hash == input
      in mInputToOutput:
    outputs.insert(output)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~100   | ~55        |
| Functions     | 5      | 5          |
