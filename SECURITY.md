# Security

## Reporting a vulnerability

Report it privately through GitHub:
**[report a vulnerability](https://github.com/Sustenaut/pubunit/security/advisories/new)**
(the repository's Security tab, "Report a vulnerability"). Please don't open
a public issue for it.

Say which version is affected, the expression or definitions that trigger
it, and what an attacker could do. You'll get a reply in the advisory.

## Supported versions

Releases are cut only from `main`, with pubrel. A fix is released as the
next version of pubunit. Earlier versions get no separate fixes.

## What pubunit protects against

pubunit reads unit expressions and definitions that come from publets,
which anyone can write. Reading any text must give a result or an error:
never a panic, a hang, or an allocation out of proportion to the input.

- An expression is at most 1024 bytes (`MAX_LEN`), 32 levels of
  parentheses deep (`MAX_DEPTH`), with exponents within ±64
  (`MAX_EXPONENT`). A dimension's exponents on UCUM's base units stay within
  ±127, as in ucum-units.
- A decimal's exponent is within ±1000 (`MAX_DECIMAL_EXPONENT`), so `1e999999`
  cannot ask for a huge number, and a reduced factor's numerator and
  denominator stay within 8192 bits (`MAX_FACTOR_BITS`), so exact arithmetic
  stays fast. The command rounds to at most 1000 places.
- Every result is computed exactly, with rationals, so it cannot depend on
  floating-point rounding. No floating-point type appears in `src/`.
- Declarations cannot redefine a UCUM atom or one another, and units are
  defined only in terms of those declared before them, so there are no
  cycles.

## What is checked in pubunit itself

**On every pull request, in the merge queue, on every push to `main` and
every night, CI runs:**

- `cargo fmt --check`;
- `cargo clippy` with the `all` and `pedantic` groups, `unwrap_used`,
  `expect_used`, `panic`, `indexing_slicing` and the float lints, and
  warnings as errors;
- a guard that no `f32` or `f64` appears in `src/`;
- a check that `src/ucum_table.generated.rs` matches the essence file of the pinned
  ucum-units;
- `cargo doc`, with warnings as errors, and `cargo publish --dry-run`;
- the unit tests, doctests, property tests, test vectors from NIST SP 811
  and the SI Brochure, and the oracle test against ucum-units, on Linux,
  macOS and Windows;
- a guard that every public function has an example and every `// covers:`
  comment names a real item, with `TESTING.md` generated from them;
- the Gherkin suite, which runs the built binary, with UCUM's own functional
  tests;
- `cargo deny check`: fails on any crate in the dependency tree with a
  RustSec advisory (vulnerable, unmaintained, unsound, or yanked), on a
  licence outside the permissive list, and on any source but crates.io
  (`deny.toml`);
- OSV-Scanner on every committed lockfile (`Cargo.lock`, `fuzz/Cargo.lock`
  and the test suite's `requirements.lock`): fails on a crate or package
  with a known vulnerability in the OSV database, which gathers RustSec,
  GitHub's advisories and others;
- `cargo vet`: every dependency is covered by an audit imported from
  Mozilla, Google, the Bytecode Alliance, Zcash, ISRG or Embark Studios, by
  a publisher those organisations trust, or by an exemption that records
  the evidence that does exist (`supply-chain/`);
- on a pull request, `pubrel check`, with cargo-semver-checks against the
  last release.

**In the merge queue, on every push to `main` and every night, CI also
runs:**

- the tests on a 32-bit (i686) and a big-endian (s390x) target, under
  emulation;
- a build on the minimum Rust version;
- fuzzing of the parser, reduction and conversion, the number reader, and
  the definitions reader (`fuzz/`), after replaying every input that once found a bug
  (`fuzz/regressions/`).

These three don't run on a pull request before it enters the merge queue.
A push to `main` skips a check that already passed on the same files.

**In the package:** [`SUPPLY-CHAIN.md`](SUPPLY-CHAIN.md) lists every crate
pubunit builds, for any target, whether it runs code at build time, and how
it is vouched for. It is generated, and CI fails if it is stale.

**ucum-units** is pinned to exactly 0.1.0, its only release. No imported
audit covers it, so this project audited it for `safe-to-deploy`
(`supply-chain/audits.toml`): all of its source and build script were read.
It forbids `unsafe`, touches no file, network or process at run time, and
bounds its parser's depth and steps. The review was done by an AI assistant
for the maintainer, and the audit says so. A new version is adopted only by
changing the pin, which needs a new audit, and `make ucum-table-check` then
shows any change to UCUM's table.

**In every release:** `pubrel prepare` runs `cargo deny`, `cargo vet`, the
supply-chain report's check and the UCUM table's check before cutting a
release, and records them as a signed `security` claim in pubunit's package
publet.

**Fuzzing found** three bugs before pubunit was published, all in printing
a parsed expression back as text. `1+3+3` and `1-+3` read as symbols ending
in a digit or a sign, which printed as other expressions. Such symbols are
now refused, as no UCUM atom has one. A reciprocal lost its parentheses:
`(/s).m` printed as `/s.m`, which means 1/(s.m). Each has a regression test.
Timing reduction found a fourth: `[pi]64` written 120 times, under 1 KB,
grew factors to half a million digits and ran for minutes. Factors are now
bounded, with a regression test that it is refused in under two seconds.

**In the code:** `unsafe` is forbidden (`unsafe_code = "forbid"` in
`Cargo.toml`). Release builds keep integer overflow checks
(`overflow-checks = true`).
