# Operator overloading — status & completion plan

Branch: `feat/operator-overloading` (base: `6f0edc70`)
Scope: `a + b`, `-a`, `~a`, `!a` and the other arithmetic/bitwise/shift ops
dispatching to user `impl`s of std operator traits (`std.Add`, `std.Mul`,
`std.Neg`, …) when neither operand is a builtin arithmetic type.

This document records what was found in the work tree on 2026-12-26 and the
small, ordered steps that remain. It is a plan only; no code in this commit
changes compiler behaviour.

---

## 1. Status report — what exists

Uncommitted work in the work tree (6 files, +199 / −3 vs HEAD):

| File | State | What it adds |
|---|---|---|
| `std/num.blood` | unstaged | 13 `@prelude` operator traits: `Add<R, Out>`, `Sub`, `Mul`, `Div`, `Rem`, `BitAnd`, `BitOr`, `BitXor`, `Shl`, `Shr` (binary, `fn add(a: Self, b: R) -> Out` etc.), `Neg<Out>`, `BitNot<Out>`, `Not<Out>` (unary), with a design comment. |
| `compiler/ir/sig.blood` | unstaged | 13 `STD_*_ORIGIN: NominalOrigin` constants (`STD_ADD_ORIGIN` … `STD_NOT_ORIGIN`), minted "from `std` and `Add` like `std.Eq`'s". |
| `compiler/check/types/traits/evidence.blood` | unstaged | `op_result_ty` (instantiate the op's `ret` with the impl's trait args), `op_impl_origin` (select an impl via `std_trait_slot` + `select_impl_depth`), `op_call` / `unop_call` (emit `Callee.Op` with wired evidence). |
| `compiler/check/expr/scalar.blood` | **staged** | Dispatch hooks: `scalar_closed_binary` tries `op_impl_origin`/`op_call` for `Numeric`/`Bitwise`/`Shift` families before the same-type builtin join; `scalar_closed_unary` tries `op_impl_origin`/`unop_call` before rejecting with `InvalidOperator`. |
| `compiler/resolve/names.blood` | unstaged | Bumps `PRELUDE_ITEMS` length `25` → `38`. **But the array still contains only the original 25 rows — the 13 operator-trait rows are missing** (verified by counting). This is a compile error waiting to happen / a guaranteed drift-test failure. |
| `compiler/ir/diag.blood` | unstaged | `InvalidOperator` fix text now suggests `impl`ing an operator trait. |

Design decisions already baked in (do not re-litigate without cause):

- Builtin ints/floats/SIMD lanes keep native operators; trait dispatch only
  when the builtin path does not apply.
- Result type need not be `Self` (`Out` is independent).
- `Out` hint is a preference only; an impl whose `Out` differs is still chosen.

## 2. Known defects in the current diff (fix before anything else)

1. **`PRELUDE_ITEMS` length/contents mismatch** — `[(str, str); 38]` with 25
   rows. Add the 13 rows: `("Add", "std.Add")`, `("Sub", "std.Sub")`,
   `("Mul", "std.Mul")`, `("Div", "std.Div")`, `("Rem", "std.Rem")`,
   `("BitAnd", "std.BitAnd")`, `("BitOr", "std.BitOr")`,
   `("BitXor", "std.BitXor")`, `("Shl", "std.Shl")`, `("Shr", "std.Shr")`,
   `("Neg", "std.Neg")`, `("BitNot", "std.BitNot")`, `("Not", "std.Not")`.
2. **Origin constants are unverified.** They were presumably hand-computed;
   `compiler/ir/origins_tests.blood` derives origins with
   `std.hash.blake3_derive_key("blood.origin.v1", …)` over
   `len(ns) ‖ ns ‖ len(name) ‖ name ‖ u32(0)`. Every one of the 13 constants
   must be checked against that derivation (and pinned in `origins_tests.blood`,
   as `std.Vec`/`std.Box`/`std.Eq` already are). If any constant is wrong,
   dispatch silently never matches.
3. **`scalar_closed_binary` passes `Option.None` as the `Out` hint** — the
   comment says "a context type (the hint) is the `Out` preference" but the
   call is `[Option.Some(rt), Option.None]`. Either thread the real expected
   type through (from `scalar_binary`'s `hint`, line ~530) or delete the
   comment claim. Also the `_ => (blood.STD_ADD_ORIGIN, "add")` fallthrough is
   dead-but-dangerous: make the match exhaustive over the 10 handled ops and
   unreachable otherwise (or gate on an explicit op set).
4. **`scalar_closed_unary` hardcodes a fresh `Wiring`** instead of using the
   caller's reach — check whether `scalar_closed_unary` has access to the
   pending op's `reach` (cf. `scalar_finish_pending_op`, which passes
   `p.reach` for binary but not for unary). If not, thread it through.
5. **Dispatch only happens in the closed path.** `scalar_binary` defers open
   ops via `PendingOp` and `scalar_finish_pending_op` re-runs
   `scalar_closed_binary`, so deferred ops are covered *if* the closed path
   is the only entry — verify no other caller bypasses it (grep
   `scalar_closed_binary` / `scalar_closed_unary` call sites).

## 3. Remaining work — step by step

### Phase A — Make the existing diff compile and be honest

- [x] **A1.** Add the 13 missing `PRELUDE_ITEMS` rows (defect 1). Run
      `blood test -k prelude compiler/resolve/prelude_tests.blood`.
- [x] **A2.** Verify all 13 `STD_*_ORIGIN` constants against
      `blake3_derive_key` derivation; fix any wrong value. Add a pinned-origin
      test in `compiler/ir/origins_tests.blood` covering all 13 (defect 2).
      _Verified 2026-12-26 with toolchain 0.0.23: `operator trait origins match
      blood.origin.v1 derivation` passes; no constants needed fixing._
- [ ] **A3.** Fix the `Out`-hint threading and the `_ =>` fallthrough in
      `scalar_closed_binary` (defect 3); thread `reach` through
      `scalar_closed_unary` (defect 4).
- [ ] **A4.** Audit all call sites of `scalar_closed_binary` /
      `scalar_closed_unary` and the `PendingOp` deferral path (defect 5).
- [ ] **A5.** First real build: `blood load --stage-only .` then
      `blood check compiler/` and `blood lint compiler/`. Record failures;
      do not proceed to Phase B until this is green. (No build has been run
      on this diff yet — `blood` is at `~/.blood/blood`.)

### Phase B — Tests (none exist yet for this feature)

- [ ] **B1.** Checker tests in `compiler/check/scalar_tests.blood` (or a new
      `compiler/check/operator_tests.blood`): `impl Add<Point, Point>` for a
      user struct, `Point + Point`, `scalar * Point` (mixed `R`), `Out != Self`
      (e.g. `Duration + Duration -> Timestamp`), `-Point`, `~Flags`, `!Flag`.
- [ ] **B2.** Negative tests: no impl → `InvalidOperator` (with the new fix
      text); builtin `u64 + u64` still native even when an `Add<u64, u64>`
      impl exists for some other type; ambiguous/duplicate impls refused.
- [ ] **B3.** Prelude test: bare `Add` / `Mul` / `Neg` resolve via
      `std_prelude()` (extends `prelude_tests.blood`).
- [ ] **B4.** End-to-end: a small program under `apps/` (or a `blood test`
      fixture) that defines a type, impls `Add`/`Mul`/`Neg`, and prints the
      result — proves codegen, not just checking.
- [ ] **B5.** Run the inner loop: `blood test -k <name> <file_tests.blood>`
      for each touched test file; then full `blood test`.

### Phase C — std surface & docs

- [ ] **C1.** Decide whether std itself needs any `impl`s (e.g. for `str` or
      slices) — currently there are none; document the decision. If yes, add
      them in `std/` with tests.
- [ ] **C2.** Docs: update the `///` comments on the traits (done in part),
      add an entry to `blood map` / user docs if the repo has a language-tour
      page, and keep `diag_fix` text in sync with the final behaviour.
- [ ] **C3.** Check `compiler/own/` (the self-hosted driver) for any
      hard-coded operator handling that must now consult the traits.

### Phase D — Finish gate & commit hygiene

- [ ] **D1.** `blood load --stage-only .` (once), `blood check compiler/own/`,
      `blood lint compiler/own/`.
- [ ] **D2.** `blood-dev ci ratchet-diff --base <merge-base> --ratchet lint
      --scope std --scope compiler --include-advice` and
      `BASE_REF=<merge-base> tools/kaizen-check --strict`.
- [ ] **D3.** Commit in logical slices (std traits → origins → evidence →
      dispatch → prelude → tests), tagging any `pub` break with a column-0
      `Breaking:` line. Do not push until reviewed.

## 4. Out of scope / open questions

- `==` / ordering (`Eq`, `Ord`) are deliberately not part of this change;
  they already have dedicated paths (`eq_call`, `scalar_try_slice_eq`).
- Compound assignment (`+=`, `<<=`, …) — not present in the parser surface
  seen so far; confirm before promising it.
- Whether `impl` of an operator trait may be generic over `R`/`Out` in
  ways `select_impl_depth` already supports — verify with a test in B1.
- Performance: `op_impl_origin` runs on every closed numeric/bitwise/shift
  op; if profiling shows cost, cache by `(origin, lt, rt)`.

## 5. How to verify this plan's claims

```sh
cd /home/aafshar/repos/blood-ops
git status && git diff --stat HEAD          # 6 files, +199/−3
grep -c '(".*", "std' compiler/resolve/names.blood   # 25, not 38
grep -n 'STD_.*_ORIGIN' compiler/ir/sig.blood        # 13 constants
git log --oneline -3
```
