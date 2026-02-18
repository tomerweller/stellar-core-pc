## Pseudocode: stellar-core/src/crypto/StrKey.cpp

Base32 StrKey encoding and decoding with a 5-bit version
byte and CRC-16 checksum, as specified in SEP-0023.

### toStrKey

```
function toStrKey(ver, bin):
  ver = ver << 3
    NOTE: "promote to 8 bits"

  toEncode = [ver] || bin

  crc = crc16(toEncode)
  append (crc & 0xFF) to toEncode
  append ((crc >> 8) & 0xFF) to toEncode

  res = encode_b32(toEncode)
  → SecretValue{res}
```

**Calls**: [crc16](../util/crc16.pc.md#crc16)

### getStrKeySize

```
function getStrKeySize(dataSize):
  dataSize = dataSize + 3
    NOTE: "version byte + 2-byte crc"
  → encoded_size32(dataSize)
```

### fromStrKey

```
function fromStrKey(strKey,
    out outVersion, out decoded):
  s = strKey.size

  "base 32 data size is (s * 5)/8
   => has to be a multiple of 8"
  GUARD (s & 0x07) != 0 → false

  decoded = decode_b32(strKey)

  GUARD decoded.size < 3 → false

  "extract trailing CRC (little-endian)"
  crc = decoded.pop_back()
  crc = crc << 8
  crc = crc | decoded.pop_back()

  GUARD crc16(decoded) != crc → false

  "only keep 5 bits from the version"
  outVersion = decoded[0] >> 3
  remove first byte from decoded

  → true
```

**Calls**: [crc16](../util/crc16.pc.md#crc16)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 45     | 32         |
| Functions     | 3      | 3          |
