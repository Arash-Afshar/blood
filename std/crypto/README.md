# std.crypto

> [!WARNING]
> **`std.crypto` is early pre-alpha and unaudited. Do not use it in production.** APIs will change.
> The automated checks below are not an independent audit.

## Using an audited native library

`std.crypto` is plain functions and types. There is no service to provide, so you can't swap its
implementation. To use an audited library such as AWS-LC or libsodium, bind it in your own package
with an `extern service` and an `ffi` block. [`pkg/bls`](../../pkg/bls/) (`blst`) and
[`pkg/secp256k1`](../../pkg/secp256k1/) (`libsecp256k1`) show the pattern; their Blood bindings are
unaudited too.

## Not for security

- **`md5` and `sha1`** have broken collision resistance and exist only for older formats and
  protocols that require them. Use `sha256` or `hmac_sha256` instead.
- **`pbkdf2_hmac_sha1`** (`pbkdf2_hmac_sha1_into`) is legacy/migration-only for older formats and
  existing hashes. Prefer `argon2id` for new passwords, or `pbkdf2_hmac_sha256` when PBKDF2 is
  required.
- **`std.rand.Rng`** is a seeded, predictable generator. Take keys and other secrets from
  `std.sys.Random`, and follow each algorithm's own rules for nonces.

## What CI checks

| Check | What it does | Limits |
| --- | --- | --- |
| BINSEC/Rel | Looks for secret-dependent branches and memory addresses in the compiled code | Linux baseline `x86-64` (SSE2), `BLOOD_LTO=off`, hardware acceleration off, fixed public lengths |
| `ctgrind` | Runs the code under Valgrind with secrets marked | Linux `x86-64`, only the inputs it runs; `arm64` gets a static `udiv`/`sdiv` check |
| Wycheproof | Compares results with known test vectors | Skips cases with unsupported parameters |
| OpenSSL `kdf` | Byte-compares Blood output with `openssl kdf` over a fixed corpus (`tools/openssl-diff`, CI `crypto-openssl-diff.yml`) | Skips only when the initial PBKDF2 probe fails; ARGON2 requires OpenSSL 3.2+ (CI builds 3.4.1); SCRYPT may skip if missing |

[`pkg/tls/README.md`](../../pkg/tls/README.md#ci-verification-coverage) has the exact counts and gaps.

- **PBKDF2** (`pbkdf2_hmac_sha{1,256,512}`, `pbkdf2_hmac_sha{1,256,512}_into`) is in BINSEC/Rel
  (11 password-secret targets, `secure`/`none`, including HMAC 32-byte SHA-256 and 64-byte SHA-512
  paths), `ctgrind` (35-suite fail-closed run, 0 Memcheck
  errors; CI `ubuntu-24.04`), and the OpenSSL `kdf` differential (17 corpus cases including
  empty/NUL/64/65-byte passwords). RFC 6070 /
  RFC 7914 unit tests remain the arbiter.
- **scrypt** (`scrypt`, `scrypt_into`) is in BINSEC/Rel for the Salsa20/8 core and BlockMix
  (`r=1` and `r=2`) only (`secure`/`none`; the even/odd BlockMix split is on the public block index).
  Full `scrypt_into` is a `ctgrind` known-leak (`--known-scrypt-romix`): RFC 7914 `ROMix`
  indexes `V` at `j = Integerify(X) mod N`, which is a password-dependent address and an accepted
  cache-timing channel, not a bug. Full LTO may fold `scrypt_romix` into `scrypt_into`. The check
  admits only the three `scrypt_romix` lines marked `ctgrind:allow(scrypt_v_*)`, each with its own
  cap. Any other leak is a bug to fix. OpenSSL `kdf` SCRYPT (`n`/`r`/`p`) covers five small corpus
  cases including `p = 2`;
  RFC 7914 unit tests remain the arbiter. Full `scrypt_into` is not a BINSEC target.
- **Argon2** (`argon2`, `argon2_into`, `argon2id`, `argon2id_into`) is in BINSEC/Rel for
  compression `G`, seed `H_0` (empty `K`, packed secret `K`, packed associated data `X`),
  branchless `std.crypto.internal.argon2_mod_u64_into`, and `H'` (32/96/128-byte
  tags) (`secure`/`none`). `ctgrind` runs Argon2i fail-closed at `p = 1`, `p = 2`, secret `K`,
  associated data `X`, and a 96-byte tag. Argon2d and Argon2id are a known-leak (`--known-argon2-fill`,
  including `p = 2`, secret `K`, and `X`): RFC 9106 data-dependent `fill_memory` indexing (Argon2id
  after the first two slices of pass 0) is an accepted cache-timing channel. The check admits only
  the ten lines marked `ctgrind:allow(argon2_*)`: branches on index overflow and bounds checks, and
  the four reference-block loads. Any other leak in the row or column pass, H₀, H′, BLAKE2b, or
  `a2_mod_u64` is a bug to fix. OpenSSL `kdf` `ARGON2I`/`ARGON2D`/`ARGON2ID` uses `memcost`/`iter`
  at `p = 1` (omit `threads`/`lanes`; `threads > 1` needs a thread pool; CI OpenSSL 3.4.1) plus `hexsecret`/`hexad`. RFC 9106 unit tests
  remain the arbiter. Full `argon2_into` is not a BINSEC target.
- **Erasing secrets** has limits. Runtime traps skip `defer`, so a wipe in a `defer` does not run
  after a trap. Copies can also remain in registers, spill slots or a caller's stack.
- **`--dev` builds:** never use real secrets. The direct `--dev` backends compile `black_box` to a
  plain copy, and neither constant-time check covers them.
