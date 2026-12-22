# `strict_der` — Verified Non-Malleable ASN.1 DER, RFC 3279 ECDSA, & Bitcoin BIP-66 Library in Rattle

A practical demonstration library written in [Rattle](https://github.com/anthropics/rattle) and [AnTT](https://github.com/anthropics/rattle/tree/main/antt) implementing a strict, canonical ASN.1 DER parser/encoder (ITU-T X.690 §10–§11), a strict RFC 3279 §2.2.3 / ANSI X9.62 `ECDSA-Sig-Value` codec, and a consensus-exact Bitcoin BIP-66 (`IsValidSignatureEncoding`) validator/codec.

## Usage Example

```rust
use strict_der::{
    Bip66Sig, DEFAULT_MAX_DEPTH, DerValue, EcdsaSig,
    check_bip66_signature_encoding, decode_bip66, decode_der, decode_ecdsa,
    encode_der, try_encode_der,
};

// 1. Strict RFC 3279 / ANSI X9.62 ECDSA signature (P-256, P-384, P-521, secp256k1)
if let Some(sig) = decode_ecdsa(der_bytes) {
    let raw_r: &[u8] = sig.r_unsigned_be(); // minimal big-endian scalar (no 0x00 sign pad)
    let raw_s: &[u8] = sig.s_unsigned_be();
    let rebuilt = EcdsaSig::from_unsigned_be(raw_r, raw_s); // normalizes & enforces r, s > 0
}

// 2. Consensus-exact Bitcoin BIP-66 (`DER || [sighash]`, 9..=73 bytes)
if check_bip66_signature_encoding(script_sig_bytes) {
    if let Some(bip66) = decode_bip66(script_sig_bytes) {
        let sighash: u8 = bip66.sighash();
        let canonical_wire: Vec<u8> = bip66.encode(); // provably == script_sig_bytes
    }
}

// 3. Depth-bounded general ASN.1 DER (including X.690 §11.6 SET OF & context tags [0]..[30])
if let Some(val) = decode_der(DEFAULT_MAX_DEPTH, key_or_cert_der) {
    let reencoded: Vec<u8> = encode_der(&val); // ValidDer guaranteed by decode_der's contract
}
// Runtime-constructed ASTs use `try_encode_der`, which validates canonicality & SET sorting:
let maybe_wire: Option<Vec<u8>> = try_encode_der(DEFAULT_MAX_DEPTH, &DerValue::Null);
```

## Why Formal Verification Matters Here

ASN.1 DER parsing is one of the highest-impact sources of real-world cryptographic CVEs (OpenSSL, GnuTLS, NSS, Bitcoin BIP-66):

| CVE / Attack Class | How `strict_der` Eliminates It |
|---|---|
| **BER / DER length malleability** (`0x80` indefinite, `81 05` non-minimal, `82 00 80` leading zeros) | `Length.antt` proves `length_canonical`: only the unique minimal length form parses. |
| **ECDSA signature malleability** (OpenSSL / RFC 3279 leading-zero, negative, or zero `r`/`s`; Bitcoin BIP-66 strict DER) | `Ecdsa.antt` enforces strict RFC 3279 / ANSI X9.62 (`r, s > 0`, supports P-521 multi-byte lengths); `Bip66.antt` matches Bitcoin Core's consensus-exact BIP-66 `IsValidSignatureEncoding` (`9..=73` bytes, 1-byte lengths, non-negative `r`/`s`, trailing `sighash`). |
| **Trailing-garbage injection** (signature forgery via extra bytes after `SEQUENCE` or inside body) | `all_of` requires zero remaining bytes at every boundary. |
| **BOOLEAN & BIT STRING malleability** (`0x01` instead of `0xFF`, non-zero ignored trailing bits) | `Primitives.antt` proves `bool_canonical` and `bit_string_canonical`. |
| **OID base-128 padding malleability** (leading `0x80` VLQ octets, truncated arcs) | `Oid.antt` proves `oid_canonical` and `oid_dotted_semantic_injective` (full X.690 §8.19.4 dotted OIDs). |
| **SET OF reordering malleability** (X.509 `RelativeDistinguishedName` / `SET OF` element permutation) | `Der.antt` enforces X.690 §11.6 ascending byte order (`bytes_le`) on tag `0x31`, proves `der_bytes_le_eq_zpad` (equivalence with trailing-0-padded comparison), and proves `der_set_permutation_non_malleable`: any permutation of element meanings has a unique wire encoding. |
| **Integer overflow / OOB / Stack-bomb DoS** (64-bit length overflow, deeply nested `SEQUENCE`/`SET`/context containers) | `#![total]` crate, `< 2^32` length cap, static contract `max_depth ≤ MAX_DER_DEPTH` (`64`) enforced on `src/der.rt` (spec theorems hold for all `depth : ℕ`). |

## Top-Level Machine-Checked Theorems

All mathematical specifications, semantic injectivity theorems, and concrete RFC/BIP-66 regression vectors in `specs/` are **machine-checked by AnTT with zero holes and zero axioms**:

- **Primitive Semantic Injectivity (`specs/Primitives.antt`, `specs/Oid.antt`)**:
  - `pos_int_positive`, `pos_int_semantic_injective`, & `normalize_pos_int_valid`: canonical positive integers are strictly `> 0` and uniquely determined by their mathematical value (`be_nat a ≡ be_nat b → a ≡ b`); unsigned big-endian normalization (`normalize_pos_int`) preserves `be_nat` and produces canonical positive DER bytes (rejecting zero/empty).
  - `int_semantic_injective`: canonical two's-complement `INTEGER`s are uniquely determined by their signed value (`twos_comp a ≡ twos_comp b → a ≡ b`).
  - `bit_string_semantic_injective`: canonical `BIT STRING`s are uniquely determined by their mathematical bit sequence (`to_bits u1 p1 ≡ to_bits u2 p2 → (u1 ≡ u2) × (p1 ≡ p2)`).
  - `oid_semantic_injective` & `oid_dotted_semantic_injective`: canonical `OBJECT IDENTIFIER`s are uniquely determined by their ITU-T X.690 §8.19.4 dotted arc sequence (`decode_dotted_oid a ≡ decode_dotted_oid b → a ≡ b`).
- **General DER (`specs/Der.antt`)**:
  - `der_roundtrip`: `ValidDer depth v → decode_der depth (encode_der v) ≡ some v`
  - `der_canonical`: `IsBytes bs → decode_der depth bs ≡ some v → ValidDer depth v × (encode_der v ≡ bs)`
  - `try_encode_der_sound` & `try_encode_der_complete`: given `DerBytes v`, runtime validating encoder `try_encode_der` succeeds iff `ValidDer depth v`, producing `encode_der v`.
  - `der_semantic_non_malleable`: `IsBytes bs1 → IsBytes bs2 → decode_der d1 bs1 ≡ some v1 → decode_der d2 bs2 ≡ some v2 → der_meaning v1 ≡ der_meaning v2 → bs1 ≡ bs2` (cross-depth, with full dotted OIDs in `DerMeaning`).
  - `der_bytes_le_eq_zpad`: on any two valid DER values, `bytes_le (encode_der v1) (encode_der v2) ≡ bytes_le_zpad (encode_der v1) (encode_der v2)` (proving our prefix-free byte comparison coincides with ITU-T X.690 §11.6 trailing-0-padded comparison).
  - `der_set_permutation_non_malleable`: `IsBytes bs1 → IsBytes bs2 → decode_der d1 bs1 ≡ some (der_set xs) → decode_der d2 bs2 ≡ some (der_set ys) → Perm (meaning_to_list (der_meaning_list xs)) (meaning_to_list (der_meaning_list ys)) → bs1 ≡ bs2` (cross-depth semantic `SET`-reordering non-malleability).
- **RFC 3279 §2.2.3 / ANSI X9.62 `ECDSA-Sig-Value` (`specs/Ecdsa.antt`)**:
  - `ecdsa_roundtrip`: `ValidEcdsaSig sig → decode_ecdsa (encode_ecdsa sig) ≡ some sig`
  - `ecdsa_canonical`: `IsBytes bs → decode_ecdsa bs ≡ some sig → ValidEcdsaSig sig × (encode_ecdsa sig ≡ bs)`
  - `make_ecdsa_unsigned_sound`: `IsBytes r_be → IsBytes s_be → make_ecdsa_unsigned r_be s_be ≡ some sig → ValidEcdsaSig sig × (be_nat sig.r ≡ be_nat r_be) × (be_nat sig.s ≡ be_nat s_be)`
  - `ecdsa_components_positive`: `IsBytes bs → decode_ecdsa bs ≡ some sig → (0 < be_nat sig.r) × (0 < be_nat sig.s)`
  - `ecdsa_semantic_non_malleable`: `IsBytes bs1 → IsBytes bs2 → decode_ecdsa bs1 ≡ some sig1 → decode_ecdsa bs2 ≡ some sig2 → be_nat sig1.r ≡ be_nat sig2.r → be_nat sig1.s ≡ be_nat sig2.s → bs1 ≡ bs2`
- **Exact Bitcoin BIP-66 (`specs/Bip66.antt`)**:
  - `bip66_roundtrip` & `bip66_canonical`: bijectivity of `decode_bip66` / `encode_bip66` over `DER || [sighash]` (`9..=73` bytes).
  - `bip66_decode_implies_valid` & `bip66_valid_implies_decode`: exact equivalence (`IsBytes bs`) between structured `decode_bip66` and verbatim Bitcoin Core `is_valid_bip66_encoding`.
  - `bip66_semantic_non_malleable`: `IsBytes bs1 → IsBytes bs2 → decode_bip66 bs1 ≡ some sig1 → decode_bip66 bs2 ≡ some sig2 → be_nat sig1.r ≡ be_nat sig2.r → be_nat sig1.s ≡ be_nat sig2.s → sig1.sighash ≡ sig2.sighash → bs1 ≡ bs2`.
  - `bip66_positive_implies_rfc3279`: every BIP-66 signature with `r > 0, s > 0` strips its trailing `sighash` into a valid RFC 3279 `EcdsaSig`.
- **Concrete ITU-T X.690 / RFC 3279 / RFC 5480 / BIP-66 Vectors (`specs/Vectors.antt`)**: 96 concrete valid and adversarial byte vectors proved directly by `refl` in the AnTT kernel.

> **Scope & crypto notes:**
> - Following Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md), these proofs guarantee memory safety, totality (termination + no panics), and canonical functional correctness — not constant-time execution. Because ASN.1 certificates, public keys, OIDs, and ECDSA signatures are public wire formats, timing side channels are out of scope.
> - `EcdsaSig` (`decode_ecdsa`) proves **strict RFC 3279 §2.2.3 + ANSI X9.62 (`r, s > 0`) DER wire-format non-malleability** (up to `MAX_ECDSA_INT_LEN = 2^30` bytes per component, supporting P-256 / P-384 / P-521). Curve-order upper bounds (`r, s < n`) and algebraic **low-S** (`s ≤ n/2`) normalization are the caller's responsibility.
> - `Bip66Sig` (`new`, `from_unsigned_be`, `from_ecdsa`, `to_ecdsa`, `decode_bip66`, `encode`) and `is_valid_bip66_encoding` match Bitcoin Core's consensus-critical BIP-66 `IsValidSignatureEncoding` (`9..=73` bytes, 1-byte lengths, non-negative `r`/`s` allowing `02 01 00`, trailing 1-byte `sighash`). Use `check_bip66_signature_encoding` for Bitcoin Core's `CheckSignatureEncoding` empty-signature exemption (`&[]` → `true`).
> - Schema-free DER covering 8 universal single-byte tags (`BOOLEAN`, `INTEGER`, `BIT STRING`, `OCTET STRING`, `NULL`, `OID`, `SEQUENCE`, `SET`/`SET OF` `0x31` under X.690 §11.6 `SET OF` octet-string order) plus single-byte context-specific tags (`[0]..[30]` primitive `0x80..=0x9E` and constructed `0xA0..=0xBE`) with lengths `< 2^32`. Schema-dependent rules—X.690 §10.3 `SET` tag-order sorting (which ignores the P/C bit across mixed primitive/constructed tags and orders untagged `CHOICE`s by smallest alternative tag), §11.2.2 `NamedBitList`, §11.5 `SEQUENCE`/`SET` `DEFAULT` omission, and `IMPLICIT SET OF` sorting on context-tagged containers—plus string/time types (`UTF8String`, `UTCTime`, `GeneralizedTime`), high-tag-number form (§8.1.2.4 `(tag & 0x1F) == 0x1F`), and reserved UNIVERSAL-0 / BER EOC tags (`0x00`, `0x20`) are out of scope (and high-tag/EOC octets are explicitly rejected by `tlv::{parse_tlv, encode_tlv, push_tlv, try_encode_tlv, try_push_tlv}`).
> - `MAX_DER_DEPTH` (`64`) is enforced statically via Rattle's `requires { max_depth ≤ twin.MAX_DER_DEPTH }` contract boundary (unverified FFI callers must uphold this bound).

## Project Layout

```text
.
├── MODULE.bazel / BUILD.bazel   # External Rattle Bazel module (`rattle_library` + `rattle_test`)
├── .bazelignore / .bazelrc      # Bazel workspace configuration
├── src/                         # #![total] Rattle implementation + contracts & #[test] vectors
│   ├── lib.rt                   # Crate root & RFC/BIP-66 runtime test suite
│   ├── length.rt                # Canonical DER length codec (< 2^32)
│   ├── tlv.rt                   # Strict TLV framing (atomic on failure)
│   ├── primitives.rt            # BOOLEAN, NULL, INTEGER, Pos-INTEGER, BIT STRING
│   ├── oid.rt                   # Canonical base-128 VLQ OID validator
│   ├── der.rt                   # Recursive DerValue AST, depth-capped decoder, encode_der & try_encode_der
│   ├── ecdsa.rt                 # RFC 3279 / ANSI X9.62 EcdsaSig (`new`, `from_unsigned_be`, `r_unsigned_be`, `encode`, `decode_ecdsa`)
│   └── bip66.rt                 # Exact Bitcoin BIP-66 (`is_valid_bip66_encoding`, `check_bip66_signature_encoding`, `Bip66Sig`, `decode_bip66`)
├── specs/                       # Pure AnTT specification + bijectivity/non-malleability proofs
│   ├── Lib.antt
│   ├── Parser.antt
│   ├── Length.antt
│   ├── Tlv.antt
│   ├── Primitives.antt
│   ├── Oid.antt
│   ├── Der.antt
│   ├── Ecdsa.antt
│   ├── Bip66.antt               # Exact BIP-66 spec, equivalence & non-malleability theorems
│   └── Vectors.antt             # 96 kernel-checked X.690/RFC/BIP-66 vectors
├── proofs/                      # Rattle MIR proof glue (loop invariants, measures, ruleset)
│   ├── Invariants.antt
│   └── Lib.antt
├── tests/e2e/                   # External consumer E2E crate (real OpenSSL 3 keys & sigs, pub API only)
│   ├── BUILD.bazel
│   └── src/lib.rt
├── spec-check/                  # Standalone AnTT project for checking `specs/` directly
│   ├── antt-project.json
│   └── src -> ../specs
├── tree-sitter-antt/            # Self-contained Tree-sitter grammar for AnTT
├── tree-sitter-rattle/          # Tree-sitter grammar + C11 scanner for Rattle
└── zed-rattle/                  # Zed dev extension for Rattle + injected AnTT highlighting
```

## Verifying

### 1. Machine-Check All DER & ECDSA Specifications and Theorems (macOS or Linux)

With `anthropics/rattle` cloned as a sibling directory (`../rattle`, matching `MODULE.bazel`) and `antt` built (`cargo build --release -p antt` inside `../rattle/antt`):

```sh
antt check spec-check/src
```

Exit code `0` means every definition and theorem in `specs/` type-checked with zero holes and zero axioms.

### 2. Full Rattle Verification & Compilation (x86-64 Linux with Rattle)

With `anthropics/rattle` at `../rattle` (or passing `--override_module=rattle=/path/to/rattle/rattle`), run:

```sh
# Full local verification (checks Rattle's logic, stdlib, strict_der, and E2E consumer crate from scratch):
bazel build //:strict_der
bazel test --test_output=all //...

# Fast mode (reuses pre-verified stdlib proofs in rattle/build/checked/*.tar,
# while still proving strict_der and tests/e2e from scratch):
bazel test --define checked=take --test_output=all //...
```
