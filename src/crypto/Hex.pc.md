## Pseudocode: stellar-core/src/crypto/Hex.cpp

Hex encoding/decoding utilities converting between binary
byte slices and hexadecimal string representations.

### binToHex

```
function binToHex(bin):
  GUARD bin is empty → ""

  hex = new char[bin.size * 2 + 1]
  "NB: use vector<char> to write to,
   not const string data"
  status = sodium_bin2hex(
    hex, hex.size, bin.data, bin.size
  )
  GUARD status != hex.data
    → error "binToHex"
  → string(hex, excluding null terminator)
```

### hexAbbrev

```
function hexAbbrev(bin):
  sz = min(bin.size, 3)
  → binToHex(bin[0..sz])
```

**Calls**: [binToHex](#bintohex)

### hexToBin

```
function hexToBin(hex):
  bin = new byte[hex.size / 2]
  if hex is not empty:
    status = sodium_hex2bin(
      bin, bin.size, hex.data, hex.size
    )
    GUARD status != 0
      → error "hexToBin"
  → bin
```

### hexToBin256

```
function hexToBin256(hex):
  out = new uint256
  bin = hexToBin(hex)
  GUARD bin.size != 32
    → error "wrong number of hex bytes"
  copy bin → out
  → out
```

**Calls**: [hexToBin](#hextobin)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 38     | 30         |
| Functions     | 4      | 4          |
