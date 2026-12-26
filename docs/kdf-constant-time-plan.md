# KDF Constant-Time Coverage Plan

Status: complete (2026-12-26). This is the plan. It covers exactly three functions in
`std/crypto/` — PBKDF2, scrypt, and Argon2 — and nothing else. It is not a
general cryptography audit plan, and it does not claim any of these functions
are audited. Passing the gates below means: no secret-dependent branch,
memory address, or division in the abstract ISA model for the inputs tested,
plus byte-identical output against OpenSSL and the RFC vectors.

## Scope

| Phase | Function | Files | Secret |
|---|---|---|---|
| 1 | PBKDF2-HMAC-SHA1/SHA256/SHA512 | `std/crypto/pbkdf2.blood` | password |
| 2 | scrypt | `std/crypto/scrypt.blood` | password |
| 3 | Argon2d / Argon2i / Argon2id | `std/crypto/argon2.blood` | password |

Out of scope: TLS, X.509, AEADs, curves, `pkg/*`, dudect, ARM dynamic
coverage, and any function not listed above. `pkg/auth` (open PR #1110) is a
consumer of these KDFs, not part of this plan.

## Task list

Work top to bottom. Each task is one commit (subject prefix `kdf:`), then
tick its box in the same commit. A task is done only when its Done-when
criterion holds; if a gate fails, fix `std/crypto/` (or the harness) in a
follow-up commit for that task and tick only after it passes. Do not push
unless explicitly asked. On resume, the first unchecked task is the next
task — no other state is needed.

State when this list was written: Phase 1 harness code is written but
uncommitted in the working tree (ctgrind, BINSEC, `tools/openssl-diff/`).
Tasks T2–T6 commit those slices one at a time; nothing has been verified
passing yet.

### Phase 1 — PBKDF2

- [x] T1. Add this task list to the plan. Done when: this section is
  committed.
- [x] T2. Commit ctgrind PBKDF2 harness only (`tools/ctgrind/harness/edges.blood`,
  `tools/ctgrind/harness/main.blood`, `tools/ctgrind/src/main.blood`).
  Done when: committed; no gate run required yet.
- [x] T3. Run ctgrind PBKDF2 suite; fix failures in `std/crypto/` or the
  harness. Done when: ctgrind passes with 0 Memcheck errors (34 suites).
  CI `.github/workflows/crypto-ctgrind.yml` (`ubuntu-24.04`) is the gate;
  it passed: 34 suites, 0 Memcheck errors.
- [x] T4. Commit BINSEC PBKDF2 harness only (`tools/binsec/harness/pbkdf2.blood`,
  `tools/binsec/harness/main.blood`, `tools/binsec/targets.tsv`,
  `tools/binsec/scripts/pbkdf2_*.ini`). Done when: committed.
- [x] T5. Validate BINSEC targets/scripts and build the harness ELF.
  Done when: `tools/binsec` validation passes and the harness builds.
- [x] T6. Run BINSEC/Rel on the 9 PBKDF2 targets. Done when: all rows are
  `secure`/`none`; negative-control selftests still caught.
- [x] T7. Commit `tools/openssl-diff/` (tool only, no README yet).
  Done when: committed.
- [x] T8. Add `tools/openssl-diff/README.md` (build/run from a disposable
  workspace, OpenSSL skip behaviour). Done when: committed.
- [x] T9. Run `openssl-diff` against the installed OpenSSL. Done when: all
  12 corpus cases byte-identical, or clean skip if OpenSSL/`kdf` absent.
- [x] T10. Run existing PBKDF2 RFC-vector tests. Done when: all pass.
- [x] T11. Update `std/crypto/README.md` CI table for PBKDF2 and remove
  its "in none of the gates" sentence. Done when: committed.
- [x] T12. Phase 1 close-out: re-run T3, T6, T9, T10 in one pass.
  Done when: all green; Phase 1 marked done in this section.

Phase 1 done (2026-12-26): T3 via CI ctgrind (34/0), T6 local and CI
BINSEC (9 PBKDF2 rows `secure`; CI 500/0), T9 12 OpenSSL cases, T10 RFC
tests.

### Phase 2 — scrypt

- [x] T13. Add BINSEC targets for the Salsa20/8 core and BlockMix.
  Done when: committed; targets validate.
- [x] T14. Run BINSEC on the scrypt core targets. Done when: all
  `secure`/`none`. Local Rel: `scrypt_salsa20_8` and `scrypt_blockmix_r1`
  both `secure`/`none` (686 and 1517 insns); negative-control selftests
  still caught (`summary: pass`, 31/0).
- [x] T15. Add ctgrind scrypt suite (minimum params + realistic set) with
  the ROMix `V`-indexing cap scoped to that one taint context.
  Done when: committed. `--known-scrypt-romix` (`log_n=1,r=1,p=1`,
  `log_n=4,r=1,p=1`, `log_n=2,r=2,p=1`); cap admits only `scrypt_romix`
  frames.
- [x] T16. Run ctgrind scrypt suite. Done when: passes with 0 Memcheck
  errors; only the ROMix cap is tracked. CI `crypto-ctgrind.yml`
  (`ubuntu-24.04`, `fe94bec10`): fail-closed 35 suites, 0 Memcheck
  errors; `--known-scrypt-romix` 1886 errors / 31 contexts (pinned).
- [x] T17. Add scrypt to `tools/openssl-diff` (`SCRYPT` kdfopts).
  Done when: committed. OpenSSL 4.1.1 accepts `n`/`r`/`p` (`N` is
  rejected). Four small cases; RFC vectors 2–3 stay in unit tests.
- [x] T18. Run `openssl-diff` scrypt cases. Done when: byte-identical
  (or clean skip). Local OpenSSL 4.1.1: 12 PBKDF2 + 4 SCRYPT cases
  byte-identical.
- [x] T19. Update `std/crypto/README.md` CI table for scrypt and document
  the accepted cache-timing channel. Done when: committed.
- [x] T20. Phase 2 close-out: re-run T14, T16, T18 in one pass.
  Done when: all green.

Phase 2 done (2026-12-26): T14 local Rel (`scrypt_salsa20_8` /
`scrypt_blockmix_r1` `secure`/`none`), T16 CI ctgrind (35/0 fail-closed;
ROMix cap 1886/31 only), T18 local OpenSSL 4.1.1 (12 PBKDF2 + 4 SCRYPT).

### Phase 3 — Argon2

- [x] T21. Probe installed OpenSSL for Argon2 `kdfopt` names
  (memory/threads); record the result in the plan. Done when: committed
  note — either correct names or an explicit OpenSSL gap (no guessing).
  OpenSSL 4.1.1 (`openssl kdf`): `ARGON2I` / `ARGON2D` / `ARGON2ID` accept
  `memcost` (KiB), `iter`, `threads`, and `lanes`. Unknown (rejected):
  `m_cost`, `mem`, `memory`, `t_cost`, `p`, `parallelism`. `threads:1`
  matches omitting `threads`; `threads > 1` fails (`invalid thread pool
  size ... available: 0`). `lanes:1` matches omit; `lanes:2` requires
  `memcost >= 16`. Differential cases stay at `p = 1` (`threads`/`lanes`
  omitted or `1`).
- [x] T22. Add BINSEC targets for compression function G, H₀, and H′.
  Done when: committed; targets validate. `argon2_g`, `argon2_h0`,
  `argon2_h_prime`; pub kernels `argon2_g_into`, `argon2_h0_into`,
  `argon2_h_prime_into`.
- [x] T23. Run BINSEC on the Argon2 targets. Done when: all `secure`/`none`.
  Local Rel: `argon2_g`, `argon2_h0`, `argon2_h_prime` all `secure`/`none`
  (3364, 2879, 14319 insns); negative-control selftests still caught
  (`summary: pass`, 32/0).
- [x] T24. Add ctgrind Argon2i suite, fully fail-closed at minimum params
  (`mem_kib=8·p`, `t=1`, `p=1`). Done when: committed. Fail-closed banner
  is 35 suites. Argon2 floor-div/`mod` uses a restoring loop (no `div`/`idiv`).
- [x] T25. Run ctgrind Argon2i suite. Done when: passes, 0 Memcheck
  errors, no cap. CI `crypto-ctgrind.yml` (`ubuntu-24.04`, `fe94bec10`):
  fail-closed 35 suites, 0 Memcheck errors; Argon2i has no known-leak cap.
- [x] T26. Add ctgrind Argon2d/Argon2id suites with the `fill_memory`
  indexing cap scoped to that context only. Done when: committed.
  `--known-argon2-fill` (`mem_kib=8`, `t=1`, `p=1` Argon2d and Argon2id);
  cap admits `a2_run_with_mem` / `a2_index_alpha` / compress frames, not
  `argon2_g_into` or BLAKE2b.
- [x] T27. Run ctgrind Argon2d/Argon2id suites. Done when: passes;
  only the `fill_memory` cap is tracked. CI `crypto-ctgrind.yml`
  (`ubuntu-24.04`): `--known-argon2-fill` later 1300 errors / 56
  contexts (pinned, including `p = 2`, secret `K`, and associated data `X`); fail-closed 35/0.
- [x] T28. Add Argon2 to `tools/openssl-diff` using the T21 result, or
  fall back to RFC 9106 vectors only and record the gap. Done when:
  committed. Three `p = 1` cases (`ARGON2ID`/`ARGON2I`/`ARGON2D`) with
  `memcost`/`iter`; `threads`/`lanes` omitted.
- [x] T29. Run `openssl-diff` Argon2 cases (or RFC 9106 vectors).
  Done when: byte-identical (or clean skip). Local OpenSSL 4.1.1:
  12 PBKDF2 + 4 SCRYPT + 3 ARGON2 cases byte-identical.
- [x] T30. Update `std/crypto/README.md` CI table for Argon2. Done when:
  committed. Argon2i fail-closed (35-suite banner); Argon2d/id
  `--known-argon2-fill`; BINSEC `G`/`H_0`/`H'`; OpenSSL `memcost`/`iter`.
- [x] T31. Phase 3 close-out: re-run T23, T25, T27, T29 in one pass.
  Done when: all green; plan marked complete.

Phase 3 done (2026-12-26): T23 local Rel (`argon2_g` / `argon2_h0` /
`argon2_h_prime` `secure`/`none`), T25 CI ctgrind Argon2i fail-closed
(35/0, no cap), T27 CI `--known-argon2-fill` later re-pinned to 1300/56
  after `p = 2` / secret `K` / associated data `X`, T29 local
OpenSSL 4.1.1 (12 PBKDF2 + 4 SCRYPT + 3 ARGON2). Plan complete.

### Audit follow-ups (2026-12-26)

- [x] Branchless Argon2 `a2_mod_u64` / `a2_index_alpha` wrap (secret `j2 % p`, `j1` wrap).
- [x] Tighten ctgrind caps: named `scrypt_romix` 384..=389 only; Argon2 fill-index lines only
  (`a2_mod_u64` / G helpers / inlined H₀/H′/G/BLAKE2b rejected).
- [x] ctgrind Argon2i/d/id at `p = 2` and packed secret `K` (fail-closed i; fill cap d/id).
- [x] openssl-diff: empty/NUL/64/65-byte PBKDF2 passwords; mid-run I/O is FAIL; CI workflow.
- [x] BINSEC: `H'` 96/128, `H_0` with packed `K`, BlockMix `r = 2`.
- [x] openssl-diff CI builds OpenSSL 3.4.1; ARGON2 is required (no skip on 3.0).
- [x] ctgrind poisons Argon2 associated data `X` (fail-closed i; fill cap d/id).
- [x] argon2-fill cap: fill-index lines only (not `requires` on secret `ref_off`); CI pin 1300/56 after associated data `X`.
- [x] `tools/ctgrind/README.md` 35 fail-closed suites / 6 known-leaks.

## Verification layers (all three, per phase)

1. **BINSEC/Rel** (`tools/binsec/`) — symbolic proof over the compiled ELF
   that no branch condition, load/store address, or division operand depends
   on secret data. Fixed public sizes only; baseline `x86-64`, LTO off,
   hardware acceleration forced off. Negative-control selftests must still
   be caught.
2. **ctgrind** (`tools/ctgrind/`) — Valgrind taint on real runs. Zero
   Memcheck errors, fail-closed, no caps for fully constant-time parts.
3. **OpenSSL differential** — a standalone tool workspace (pattern:
   `tools/wycheproof/`) that shells out to `openssl kdf` via
   `std.sys.Process.run_status` over a fixed corpus and byte-compares with
   Blood. Skips only when the initial PBKDF2 probe fails. RFC vectors in
   `*_tests.blood` arbitrate any disagreement. Wycheproof manifest entries
   are added if the pinned C2SP vectors include the KDF suites.

## Phase 1 — PBKDF2 (fully constant-time, no known leaks)

PBKDF2 is a pure HMAC loop; the iteration count and output length are
public. Any secret-dependent branch, address, or division is a bug, not an
accepted leak.

- BINSEC targets for all three digests: secret password, public salt,
  small fixed `c` (1, 2, 3), single-block and multi-block `dklen`, plus a
  long-password case (> block size, exercising the pre-hash path).
- ctgrind suite covering larger `c`, salt lengths, and all three variants.
- OpenSSL differential corpus: RFC 6070 / RFC 7914 vectors, empty
  password/salt, embedded NULs, 64/65-byte passwords, `c ∈ {1, 2, 3, 100,
  4096}`, multi-block `dklen`.
- Success: new BINSEC rows `secure`/`none` pass; ctgrind suite passes with
  0 errors; differential harness passes (or skips) on the test machine;
  all existing RFC vector tests still pass.

## Phase 2 — scrypt (split coverage)

scrypt's ROMix indexes a memory table at positions derived from secret
state. That data-dependent access is the algorithm's design, not a bug —
it cannot be made constant-time and is accepted as a known leak, following
the existing capped `tls-record-open` pattern.

- BINSEC on the Salsa20/8 core and BlockMix: fixed rounds, fixed addresses,
  secret input — fully provable.
- ctgrind suite at minimum params (`log_n=1, r=1, p=1`) and a realistic
  set; ROMix `V` indexing is a capped known-leak scoped to that one taint
  context. Any leak outside ROMix indexing is a bug to fix, not to cap.
- OpenSSL differential: `SCRYPT` with `n`, `r`, `p` kdfopts.
- Success: as Phase 1, plus the ROMix cap is the only tracked leak and the
  accepted cache-timing channel is documented in `std/crypto/README.md`.

## Phase 3 — Argon2 (split coverage, variant-aware)

`a2_index_alpha` computes the reference position with pure arithmetic on
`j1` (no branch on `j1`); only the final `mem[ref_pos]` load is
secret-indexed. Argon2i derives the index from a hash of a zero block, so
it is data-independent and fully provable. Argon2d, and Argon2id after the
first two slices of pass 0, index from previous block data — accepted
known-leaks.

- BINSEC on the compression function G, H₀, and H′.
- ctgrind: Argon2i fully fail-closed at minimum params (`mem_kib=8·p`,
  `t=1`, `p=1`); Argon2d/Argon2id as capped known-leaks scoped to
  `fill_memory` indexing only.
- OpenSSL differential: OpenSSL 4.1.1 `kdfopt` names are `memcost` (KiB),
  `iter`, `threads`, and `lanes` on `ARGON2I` / `ARGON2D` / `ARGON2ID`.
  `m_cost`, `mem`, `memory`, `t_cost`, `p`, and `parallelism` are unknown.
  This host's OpenSSL thread pool reports `available: 0`, so `threads > 1`
  fails; keep `p = 1` (omit `threads`/`lanes`, or set them to `1`). RFC
  9106 vectors in `argon2_tests.blood` remain the arbiter.
- Success: as Phase 2, plus Argon2i is fail-closed with no cap.

## Rules

- No `unsafe` in `.blood`; no new runtime-trapping `pub` constructors.
- Never widen `Host`/`std.os.Libc`; use granular `std.sys.*`.
- A leak in a fully constant-time part is fixed in `std/crypto/`, never
  capped or suppressed. Caps are only for the data-dependent indexing
  that is inherent to scrypt and Argon2d/Argon2id.
- Update the `std/crypto/README.md` CI table as each phase lands; remove
  the "in none of the gates" sentence incrementally.
- Work on the `crypto/kdf-pbkdf2-ct-coverage-wt` branch in the
  `blood-kdf` worktree, pushed to the `Arash-Afshar/blood` fork.
