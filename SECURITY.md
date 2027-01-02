# Security

## Reporting a vulnerability

<!-- pubrules:begin report -->

Report it privately through GitHub: [report a vulnerability](https://github.com/Sustenaut/pubunit/security/advisories/new) (the repository's Security tab, "Report a vulnerability"). Please don't open a public issue for it.

Say which version is affected, how to reproduce it, and what an attacker could do.

<!-- pubrules:end report -->

Say which expression or definitions trigger it too.

## Supported versions

<!-- pubrules:begin versions -->

Releases are cut only from `main`, with pubrel. A fix is released as the next version of `pubunit`. Earlier versions get no separate fixes.

<!-- pubrules:end versions -->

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

It doesn't protect against a definition that is wrong: a declared unit's factor,
or a kind's dimension, is taken as it is written. Nor does it bound a tree that a
program builds itself and gives to `Registry::reduce_term`. The limits on length
and depth hold for text, and ucum-units doesn't read such a tree. One nested
deeply enough overflows the stack, which ends the whole program rather than giving
an error.

## What is checked in pubunit itself

<!-- pubrules:begin checks -->

| CI checks | Pull request | Merge queue | Push to `main` | Nightly |
|---|---|---|---|---|
| Formatting | yes | yes | yes | yes |
| Clippy's lints | yes | yes | yes | yes |
| The documentation builds without a warning | yes | yes | yes | yes |
| Every public function has an example, and every `covers:` comment names a real item | yes | yes | yes | yes |
| Each crate builds as it would be published | yes | yes | yes | yes |
| `make guard-floats`: No f32 or f64 anywhere in src/ | yes | yes | yes | yes |
| `make ucum-table-check`: Fail if src/ucum_table.generated.rs differs from the pinned ucum-units' essence file | yes | yes | yes | yes |
| The Rust tests, on Linux, macOS and Windows | yes | yes | yes | yes |
| The Gherkin suite, against the built programs | yes | yes | yes | yes |
| The test vectors are what their sources give | yes | yes | yes | yes |
| Each crate's SUPPLY-CHAIN.md is current | yes | yes | yes | yes |
| `make script-tests`: Test the maintainer scripts; Cobertura XML in coverage/scripts.xml | yes | yes | yes | yes |
| A build on the oldest Rust version the crates support | no | yes | yes | yes |
| Fuzzing, after a replay of every input that once found a bug | no | yes | yes | yes |
| The Rust tests, emulated, on `i686-unknown-linux-gnu` and `s390x-unknown-linux-gnu` | no | yes | yes | yes |
| `cargo deny`: the advisories, licences and sources of the dependencies | yes | yes | yes | yes |
| `cargo vet`: every dependency has an audit or a recorded exemption | yes | yes | yes | yes |
| OSV-Scanner: known vulnerabilities in the locked dependencies | yes | yes | yes | yes |
| GitHub's review of the dependencies a change adds | yes | no | no | no |
| The Rust tests on the latest stable and beta Rust | no | no | no | yes |
| SonarQube Cloud's scan, which on `main` only reports | yes | no | yes | yes |

CI may skip a check that already passed on the same files, except in the nightly run. The merge queue always runs the checks that a pull request doesn't. CI may also skip checks for a change to only `audit/`, `docs/`, the changelog, change notes and a release's records and version lines, where no code names what changed. A person can also start the nightly run by hand.

`ci.yml` has these jobs too:

- `release`, on a pull request, runs `pubrel check`, which holds that a change to the code records what it changes, that a release is signed and has the version its changes require and that a library's public API is compared with its last release. On a push to `main` it tags the version that was released, which it has the right to do.

The other workflows:

- `integrations.yml` runs on a pull request, in the merge queue and on a push to `main`.

<!-- pubrules:end checks -->

**Lints:** clippy's `all` and `pedantic` groups, `unwrap_used`, `expect_used`,
`panic`, `indexing_slicing` and the float lints, with warnings as errors.

**What the tests compare with:** test vectors from NIST SP 811 and the SI
Brochure, UCUM's own functional tests, and ucum-units, which must accept or
refuse the same atoms and give the same dimension and factor.

**What is fuzzed:** the parser, reduction and conversion, the number reader, and
the definitions reader. Inputs that once found a bug are kept in
`fuzz/regressions/`.

**Fuzzing found** three bugs before pubunit was published, all in printing
a parsed expression back as text. `1+3+3` and `1-+3` read as symbols ending
in a digit or a sign, which printed as other expressions. Such symbols are
now refused, as no UCUM atom has one. A reciprocal lost its parentheses:
`(/s).m` printed as `/s.m`, which means 1/(s.m). Each has a regression test.
Timing reduction found a fourth: `[pi]64` written 120 times, under 1 KB,
grew factors to half a million digits and ran for minutes. Factors are now
bounded, with a regression test that it is refused in under two seconds.

**Who vouches for a dependency:** an audit imported from Mozilla, Google, the
Bytecode Alliance, Zcash, ISRG or Embark Studios, a publisher those organisations
trust, or an exemption that records the evidence that does exist
(`supply-chain/`). [`SUPPLY-CHAIN.md`](SUPPLY-CHAIN.md) lists every crate
pubunit builds, for any target, whether it runs code at build time, and how it is
vouched for.

**ucum-units** is pinned to exactly 0.1.0, its only release. No imported
audit covers it, so this project audited it for `safe-to-deploy`
(`supply-chain/audits.toml`): all of its source and build script were read.
It forbids `unsafe`, touches no file, network or process at run time, and
bounds its parser's depth and steps. The review was done by an AI assistant
for the maintainer, and the audit says so. A new version is adopted only by
changing the pin, which needs a new audit, and `make ucum-table-check` then
shows any change to UCUM's table.

## How a release is made

<!-- pubrules:begin releases -->

`pubrel prepare` makes a release's signed record and a pull request that carries it. The release is tagged once that is merged into `main`.

The release's record is signed with a key release.json lists for `schryer`.
Before the release is cut, these checks must pass, and the signed record holds their results:

- advisories, licences, bans and sources
- supply-chain audits
- supply-chain report current
- UCUM table matches the pinned ucum-units
- QUDT kinds match the pinned QUDT release
- quality audit current

The record also states: RustSec advisory database revision, audits imported from.

What each release's record holds is in [CHANGELOG.md](https://github.com/Sustenaut/pubunit/blob/main/CHANGELOG.md).

<!-- pubrules:end releases -->

**In the record:** each check's command, its tool and version, and its summary, in
a signed `security` claim in pubunit's package publet.

## In the code

<!-- pubrules:begin code -->

`unsafe` code is forbidden in the crate's own code (`unsafe_code = "forbid"`). Its dependencies may have some. Programs built in this repository keep integer overflow checks in a release build. A program that uses a crate from here as a library sets that itself. The fuzz targets are `definitions`, `parse`, `rational` and `reduce`.

<!-- pubrules:end code -->
