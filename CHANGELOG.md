# Changelog

All notable changes to the Label 309 standard repository are documented in this
file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

> **Pre-1.0 notice.** Label 309 is a working draft. All releases are pre-1.0, and
> the wire format, registries, and conformance vectors may change in
> backward-incompatible ways until a 1.0 release. Pre-1.0 versions do not carry
> the stability guarantees of [Semantic Versioning](https://semver.org/).

> **CIP status.** On 2026-07-08 the specification was accepted into the Cardano
> CIP repository as
> [CIP-0190](https://github.com/cardano-foundation/CIPs/tree/master/CIP-0190)
> (CIP lifecycle status: Proposed). Acceptance records the milestone; it is not a
> release and does not change the wire format, so it carries no version bump.

## [Unreleased]

### Added

- `conformance/cardano/tx-envelope-encodings.json`: whole transactions in the encodings the ledger accepts outside the record (indefinite lengths, deeply nested Plutus data, integers above 2^53), with the exact spans a verifier must find.
- `conformance/cbor/canonical-decode-negative.json`: 21 vectors for integers and lengths that are not in their shortest form, semantic tags, trailing bytes, and reserved additional information, and 8 more for text that is not valid UTF-8 or starts with a byte-order mark and for map keys sorted by length.
- `conformance/cbor/canonical-reencode.json`: items that must keep their bytes when decoded and encoded again, among them maps whose keys some languages merge or reorder.
- `conformance/cose/header-forms.json`: which encodings and labels of the two COSE header maps a verifier reads.
- `conformance/sealed-poe/low-order-points.json`: small-order X25519 points in hybrid slots, which decapsulate to a pinned secret and never abort the scan, and in recipient keys, which are refused at seal time.
- `conformance/uri/cid-profile.json`: CIDs inside and outside the closed profile of `ipfs://` URIs, and whole URIs with and without a path.
- `conformance/validator/issue-lists.json`: records with several defects, each with the complete list of issues in the order a validator reports them.
- `conformance/carriage`, `conformance/merkle/leaves-list-negative.json`, `conformance/validator/validator-negative.json`: chunk arrays with several defects, leaves-list documents outside the closed map, and records with null fields, repeated defects, and names that look like registered ones.

## [0.10.0] - 2026-07-05

### Changed

- `spec/inclusion-certificate.md` §4: the certificate's `verification` object gains two OPTIONAL informative members, specified vendor-neutrally. `independent_tools` names independent tooling a verifier can use to recheck the claim; `requires_issuer_trust` states whether validating the claim requires trusting the issuing service — `false` for a public-blockchain anchor, where any party recomputes the proof from the certificate file and a public explorer. Both are informative: trust is established by the §6 recomputation, never by these fields. Existing certificates stay valid, since verifiers already tolerate unknown members.

## [0.9.0] - 2026-07-03

### Changed

- Version alignment with the coordinated 0.9.0 release; no changes to the specification, registries, or conformance vectors.

## [0.8.0] - 2026-07-02

### Changed

- Version alignment with the coordinated 0.8.0 release; no changes to the specification, registries, or conformance vectors.

## [0.7.0] - 2026-06-16

### Added

- Inclusion-certificate companion (`spec/inclusion-certificate.md`): an informative document specifying a portable, standalone-verifiable certificate that composes the existing top-level Merkle list commitment, the RFC 9162 inclusion proof, and the COSE verifiable-data-structure encoding the normative specification already defines. It introduces no new on-chain field, metadata label, or algorithm identifier; a conforming verifier needs nothing from it to verify an on-chain record.
- Conformance vector for the inclusion certificate (`conformance/certificate/inclusion-certificate-kat.json`): byte-pinned RFC 9162 root, bare IETF inclusion-proof CBOR, and the COSE / RFC 9162-aligned proof map, reproduced byte-for-byte by the TypeScript, Python, and Rust reference implementations.

### Changed

- The existing `rfc9162-sha256` Merkle root, inclusion-proof, and leaves-list known-answer vectors are now loaded directly by the cross-language conformance tests and are recorded as byte-identical in the parity matrix. No change to the specification text, registries, or wire format.

## [0.6.0] - 2026-06-13

### Added

- Negative-case conformance vectors for the CIDv1 URI profile: a multibase body whose case disagrees with the prefix it advertises is non-canonical and is rejected. No change to the specification text, registries, or wire format.

## [0.5.0] - 2026-06-12

### Changed

- Version alignment with the coordinated 0.5.0 release; no changes to the specification, registries, or conformance vectors.

## [0.4.0] - 2026-06-11

### Changed

- **BREAKING (wire format):** The sealed-PoE construction is finalized: nonce-salted key derivation, a content-hash-bound slot transcript, segmented STREAM content encryption (`chacha20-poly1305-stream64k`), an in-ciphertext passphrase commitment, and passphrase normalization pinned to Unicode 16.0 NFKC. Records sealed under earlier releases do not decrypt or verify under 0.4.0, and vice versa.
- **BREAKING (wire format):** Record fields are de-chunked: `kem_ct` is a single byte string, URIs are plain text strings, and COSE fields are single byte strings. The only remaining chunking is the ledger-imposed ≤64-byte segmentation of the whole record body for transport.
- **BREAKING (verifier):** Verification concludes in a four-state verdict — `valid`, `pending`, `unverifiable`, or `failed` — with paired exit codes (0/3/2/1) and a defined report schema (camelCase fields, positional `items`/`merkle` results, severity-tagged issues). Verifiers enforce transaction-hash and auxiliary-data binding, never fabricate confirmation depth, never follow redirects, and treat a deny-host violation as terminal on the resolve path and per-attempt on the content path. Bytes that fail a URI's own content address are attributed to the provider as `URI_PROVIDER_INTEGRITY_MISMATCH`, distinct from a content-hash failure.
- Conformance vectors regenerated under the finalized wire format; every transaction vector is fully bound (transaction hash and auxiliary-data hash).

### Added

- Identity-seed string encoding: a checksummed bech32 form rendered uppercase as `L309-SEED-1…` (HRP `l309-seed-`), accepted alongside raw hex, with a byte-pinned conformance vector.
- The error-code registry now holds 76 codes.
- New conformance families: carriage, Cardano, KDF, Unicode normalization, seed encoding, and recipient-scan negatives.

## [0.3.0] - 2026-06-06

### Changed

- **BREAKING (wire format):** Finalized the sealed-PoE scheme-1 construction. `slots_mac` now authenticates a header-bound slots transcript hash (`slots_hash`); content is encrypted under an HKDF-derived `payload_key` (never the CEK directly) with structured AAD on both the recipient-slots and passphrase paths (`AD_CONTENT_SLOTS`, `AD_CONTENT_PASSPHRASE`); the X-Wing per-slot KEK salt binds the reassembled `kem_ct` and the recipient public key. Envelopes sealed under 0.2.0 do not decrypt under 0.3.0.
- Hardened recipient trial-decrypt: explicit all-zero X25519 shared-secret rejection folded into a constant-time `kem_ok` bit, CEK-conflict detection across matching slots, duplicate-encapsulation-material rejection, and slot-count / envelope-size bounds checked before any cryptographic work.
- Pinned the passphrase normalization profile `cardano-poe-pw-norm-v1` (NFKC, `White_Space` collapse, trim; Unicode 16.0) with a 4096-byte pre-KDF input bound.

### Added

- New normative sections: `canonicalEncode` (deterministic encoding of protocol context objects), sealed-PoE internal labels, the passphrase normalization profile, and forbidden producer patterns.
- Error codes `ENC_SLOTS_DUPLICATE_KEM_MATERIAL`, `ENC_SLOTS_TOO_MANY`, and `ENC_ENVELOPE_TOO_LARGE` in the error-code registry.
- Conformance vectors for the finalized construction: transcript bytes, hybrid KEK salt, the first passphrase-path positives, construction negatives, duplicate-KEM-material cases, an X-Wing draft-10 deterministic-encapsulation KAT, an HKDF empty-salt KAT, and recipient-string round-trips.

## [0.2.0] - 2026-06-04

### Changed

- Renamed the standard to **Label 309** (from the earlier working name), anchored to the reserved Cardano transaction-metadata label 309. The wire format, registries, and conformance vectors are unchanged.

## [0.1.0] - 2026-06-02

### Added

- Initial public release of the Label 309 standard: specification, conformance vectors, and reference examples.
