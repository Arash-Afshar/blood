# openssl-diff

> [!WARNING]
> **This is a test harness for `std.crypto`, which is early pre-alpha and not yet independently audited. Do not use it in production.** Byte-identical output against OpenSSL is a functional cross-check, not a security audit.

Standalone Blood verifier that shells out to `openssl kdf` and byte-compares the result with
`std.crypto` PBKDF2 (`pbkdf2_hmac_sha{1,256,512}_into`), scrypt (`scrypt_into`), and Argon2
(`argon2_into`) over a fixed corpus. Passwords and salts are passed as `hexpass`/`hexsalt` so
empty inputs and embedded NULs stay byte-accurate. scrypt uses OpenSSL `kdfopt` names `n`
(RFC 7914 `N`, not `log_n`), `r`, and `p` (including `p = 2`). Argon2 uses `memcost` (KiB) and `iter` on
`ARGON2I`/`ARGON2D`/`ARGON2ID` at `p = 1` (omit `threads`/`lanes`), plus `hexsecret`/`hexad`. It sits outside the root
bootstrap workspace (`Workspace { members: ["."] }`).

A mismatch is a bug to fix in `std.crypto`, never a case to delete. The RFC vectors in
`std/crypto/pbkdf2_tests.blood`, `scrypt_tests.blood`, and `argon2_tests.blood` arbitrate
any disagreement.

## Build and run

Stage a disposable workspace with `std` and `tools/openssl-diff`:

```sh
WORK=$(mktemp -d)
trap 'rm -rf "$WORK"' EXIT
mkdir -p "$WORK/tools"
cp -R std "$WORK/std"
cp -R tools/openssl-diff "$WORK/tools/openssl-diff"
printf 'Workspace { members: ["std", "tools/openssl-diff"] }\n' > "$WORK/workspace.blood"

(
  cd "$WORK"
  export BLOOD_STD_STORE=0
  blood load --stage-only --db .db .
  blood check --db .db tools/openssl-diff/
  blood build --db .db openssl_diff.main -o openssl-diff
  ./openssl-diff
)
```

Use the checkout's compiler (Blood 0.0.23 or later) so `std/` syntax loads. `BLOOD_STD_STORE=0`
forces the staged `std/` instead of the sealed std-store.

## Skip behaviour

The binary exits 0 with `openssl-diff: skipped (openssl kdf not available)` only when the
initial PBKDF2 probe fails (`openssl` missing, or no `kdf` / PBKDF2 support). After that
probe succeeds, a mid-run `openssl kdf` I/O error is a FAIL (exit 1), not a skip.
SCRYPT still skips its section when that algorithm is missing. ARGON2 is required
(OpenSSL 3.2+); Ubuntu 24.04's OpenSSL 3.0 is not enough. CI
`.github/workflows/crypto-openssl-diff.yml` builds OpenSSL 3.4.1 for the Argon2 kdf.

`--strict` turns both skips into failures (exit 1). CI always passes it, so a missing or broken
OpenSSL fails the job.

Where OpenSSL is present and `kdf` works, a mismatch prints Blood vs OpenSSL hex and exits 1.

Success prints `openssl-diff: PASS (N PBKDF2 + M SCRYPT + K ARGON2 cases match OpenSSL)`
(with `SCRYPT skipped` when that `openssl kdf` algorithm is missing; ARGON2 missing is a FAIL).
The current corpus is 17 PBKDF2 cases (empty password/salt, an embedded NUL, and 64- and 65-byte
SHA-256 passwords), 5 SCRYPT cases (including `p = 2`), and 5 ARGON2 cases at `p = 1`
(`ARGON2I`/`ARGON2D`/`ARGON2ID`, plus `hexsecret` and `hexad` on ARGON2ID).
