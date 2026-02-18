# crypto

Cryptographic primitives and key management for stellar-core. This module provides hashing (SHA-256, BLAKE2b, SipHash), Ed25519 and Curve25519 key operations, signature creation/verification with caching, and StrKey encoding/decoding per SEP-0023. All implementations delegate to libsodium.

## Key Files

- [SecretKey.pc.md](SecretKey.pc.md) — Ed25519 key management, signing, signature verification with a process-wide cache
- [StrKey.pc.md](StrKey.pc.md) — Base32 StrKey encoding/decoding with version bytes and CRC-16 checksums
- [SHA.pc.md](SHA.pc.md) — SHA-256 one-shot and streaming hash, HMAC-SHA256, and HKDF operations
- [SignerKey.pc.md](SignerKey.pc.md) — KeyFunctions specialization mapping StrKey versions to SignerKey types

## Architecture

The module is split into low-level cryptographic primitives (SHA-256, BLAKE2b, SipHash, random byte generation) and higher-level key abstractions (SecretKey, SignerKey, Curve25519). Key types use a common `KeyFunctions` trait pattern for StrKey serialization, with `KeyUtils` providing shared validation of version bytes and payload sizes. Hex and StrKey utilities handle all binary-to-text conversions throughout the codebase.

## All Files

| File | Description |
|------|-------------|
| [BLAKE2.pc.md](BLAKE2.pc.md) | BLAKE2b one-shot and streaming hash via libsodium generichash |
| [Curve25519.pc.md](Curve25519.pc.md) | X25519 key generation, Diffie-Hellman key exchange, and authenticated decryption |
| [Hex.pc.md](Hex.pc.md) | Hex encoding/decoding between binary byte slices and hex strings |
| [KeyUtils.pc.md](KeyUtils.pc.md) | Maps StrKey version bytes to expected key payload sizes for validation |
| [Random.pc.md](Random.pc.md) | Cryptographically random byte vector generation via libsodium |
| [SecretKey.pc.md](SecretKey.pc.md) | Ed25519 secret/public key management, signing, and cached signature verification |
| [SHA.pc.md](SHA.pc.md) | SHA-256 hashing, HMAC-SHA256, and HKDF extract/expand operations |
| [ShortHash.pc.md](ShortHash.pc.md) | SipHash-2-4 short hashing for hash tables with process-wide random key |
| [SignerKey.pc.md](SignerKey.pc.md) | KeyFunctions specialization for SignerKey StrKey version/type mapping |
| [SignerKeyUtils.pc.md](SignerKeyUtils.pc.md) | Factory functions for pre-auth tx, hash-x, and signed payload SignerKeys |
| [StrKey.pc.md](StrKey.pc.md) | Base32 StrKey encoding/decoding with CRC-16 checksum per SEP-0023 |
