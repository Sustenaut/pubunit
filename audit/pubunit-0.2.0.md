---
package: pubunit
version: 0.2.0
standard: 45390b67d5e4cbf27491f4de7ea4a2ca013482e4ebc474978fd5a1d49c65e163
blocking: 0
date: 2026-12-10
auditor: pubrules audit prepare (pubrules 0.54.1), judged rules reviewed by Claude Code following rust-crate-quality
commit: 4373359b3a149a55e86eb39af7a008aec55f5591
last-release: v0.1.0
---

# Quality audit: pubunit 0.2.0

Audited against the Rust crate standard named above, at `4373359`. 0.2.0 is
the version for the unreleased rows: one `changed` (`QuantityKind` has an
optional `label`, so a struct literal of it needs the new field), two `added`
(`Definitions::qudt` and `Definitions::qudt_source`, QUDT 3.5.2's 869
quantity kinds; `Definitions::extend`), and `internal` and `security` rows
(serde_json 1.0.157 for RUSTSEC-2026-0649, -0650 and -0659). pubunit is a
library with a command, so section 9 does not apply.

What changed since `v0.1.0`, in `src/`: `defs.rs` gains the QUDT set, its
source and `extend`; `main.rs` gains `--qudt` and `pubunit qudt`; `lib.rs`
documents them. The rest is the nightly's pubrules moves, the generated
QUDT table and its generator, and lockfiles. The docs were fixed for this
report in `4373359`: a heading that the section-order check read as
Versioning was renamed, SECURITY.md names OSV-Scanner, and four sentences
joined by semicolons were split.

The machine's rules are decided below. The 18 that need judgement were read
against the source at that commit. 17 are under "Sections met", each with
what was checked, and section 3.3 falls short, without blocking a release.

## Blocks a release

None.

## Falls short of the standard

1. **The oracle is not a dev-dependency and shares pubunit's source table**
   (section 3.3; `tests/oracle.rs`, `Cargo.toml`). The rule asks for an oracle
   that is a dev-dependency only. `tests/oracle.rs` compares every atom, every
   prefixed atom and compound expressions with ucum-units' factors, but
   ucum-units is a regular dependency, as pubunit is built on it, and both read
   UCUM's essence table, as the crate docs' related-crates section says. So the
   oracle checks grammar and arithmetic against a second implementation, not
   the values. The values are checked by the 31 NIST SP 811 cases in
   `testdata/conversions.json`, the 16 SI Brochure cases in
   `testdata/si-derived.json` and UCUM's conformance cases
   (`tests/features/conformance.feature`). No independent crate implements
   UCUM exactly. To meet the rule as written: add octofhir-ucum 0.6.1, run by
   hand on 2026-10-12, as a dev-dependency oracle compared within tolerance,
   as the ucum-units comparison is, at the cost of its dependency tree under
   cargo vet. Does not block a release.

## Worth considering

None.

## Sections met

- **§1.1 one sentence:** "Exact, kind-aware checking and conversion of UCUM
  units, with base dimensions and quantity kinds declared as data", then a
  runnable example that declares a kind, converts exactly within it and
  shows a refused kind.
- **§1.2 Overview:** a table of every main item, each linked, and four
  invariants (no floating point, kinds declared, nothing ucum-units refuses
  is accepted, bounded inputs), each with the constant or item that keeps it.
- **§1.3 map:** the list after the Overview links every later section of the
  page: definitions format, QUDT kinds, examples, limits, why, related
  crates, features, minimum Rust version and versioning, and points to the
  longer documents in `_documentation`.
- **§1.4 Examples:** four `# Example:` blocks: a currency, a unit defined by
  another, what is refused (an undeclared annotation, a kind mismatch, a
  special unit inside a product) and the parse tree with dimension algebra.
  Failures are shown, not only the happy path.
- **§1.5 Why this crate?:** three concrete reasons, each with an example:
  exact factors (1 `[ft_i]` is 1/3 `[yd_i]` exactly), declared base
  dimensions (CO2e is not basil), and quantity kinds (energy and torque).
- **§1.6 Related crates:** each claim names how it was checked. ucum-units
  0.1.0 is a dependency, read in full for its audit and run as the oracle
  (`tests/oracle.rs`). octofhir-ucum 0.6.1 was run on 2026-10-12, with the
  outputs quoted. uom 0.38.0 is said to be checked from its documentation
  only, which the page states.
- **§2.3 `# Errors`:** every public function returning `Result` has one
  (`parse`, `Registry::with_definitions`, `validate`, `reduce`,
  `reduce_term`, `convert`, `check_kind`, `convert_within`,
  `Definitions::qudt`, `qudt_source`, `from_json`), naming each `Error`
  variant and when it happens. `Rational`'s `FromStr` says what it refuses.
  `qudt` and `qudt_source` say they fail only on a malformed embedded file.
- **§2.4 `# Panics`:** nothing in the library panics. No `unwrap`, `expect`,
  `panic!` or indexing outside tests, and clippy denies them, as SECURITY.md
  says. `Dimension::to_ucum` repeats a brace base by its exponent and says
  so: kinds are held within ±127, a `Dimension` built in code is not.
- **§2.5 domain sections:** none needed. No traversal or proof, and with no
  floating point the results do not differ by platform, which the 32-bit and
  big-endian CI runs check.
- **§2.7 word size:** values read from outside are text. Lengths are bounded
  by `MAX_LEN` (bytes of this machine's string), exponents are `i32`, and
  factors are checked against `u64` and `MAX_FACTOR_BITS`. `Error::Syntax`'s
  `position` indexes the input string in memory, which is `usize`'s use.
- **§3.1 test vectors:** `testdata/conversions.json` cites NIST SP 811 (2008)
  Appendix B and the temperature scales' definitions; `si-derived.json`
  cites the SI Brochure, 9th edition, Table 4. Neither comes from UCUM's
  essence file, which the atom table is built from, so they check its
  values independently.
- **§3.2 property tests:** `tests/properties.rs` covers division undoing
  multiplication, decimals reading back, rounding within half a place,
  dimension algebra as a group, `to_ucum` reducing to itself, conversion
  round trips and composition, reduction as a homomorphism, and parse
  reading back its own output.
- **§3.4 covers:** spot-checked the comments in `src/dimension.rs`,
  `tests/registry.rs` and `tests/properties.rs`. Each test exercises what it
  names: `overflow_is_refused_not_wrapped`
  calls `checked_pow` and `checked_mul`, the registry tests call the
  registry methods they list, the vector tests call `convert` and `reduce`.
- **§4.1 fuzz targets:** text from outside enters through `parse`
  (target `parse`), `Rational`'s `FromStr` (`rational`),
  `Definitions::from_json` with `Registry::with_definitions` and
  `check_kind` (`definitions`), and `Registry::reduce` and `convert`
  (`reduce`). No entry point is without a target.
- **§5.5 README:** short and different from the crate docs: a Documentation
  link saying what the docs cover, Usage (now `0.2`), one example, the
  command, Minimum Rust version, and Security pointing to SECURITY.md.
- **§7.1 SECURITY.md:** private reporting, what is checked on each pull
  request, push and release, now including OSV-Scanner, and what fuzzing
  found (three printing bugs and one slow reduction, each with a regression
  test). The jobs it names run from `ci.yml` on the events the machine lists.
- **§10.1 writing:** the four sentences that joined two ideas with a
  semicolon were split or rejoined in `4373359`. The crate docs, README and
  SECURITY.md say what things do, name types and sources exactly, and mark
  the one planned item (checking a method's kinds) as planned.
- **§1, features:** the Crate features section names every feature Cargo.toml declares.
- **§1, MSRV:** the section states 1.89 and the policy.
- **§1, versioning:** Cargo's convention, and the API checked by cargo-semver-checks, as release.json sets.
- **§2, examples:** every example uses `?`, with the error plumbing hidden.
- **§2, error types:** every public error enum is `#[non_exhaustive]` or says why not.
- **§2, hidden setup:** no example hides a setup line.
- **§5, metadata:** description, licence, repository, documentation, keywords, categories, `include` and `rust-version` are set, with docs.rs metadata.
- **§5, include:** every pattern is anchored with `/`.
- **§5, publish-check:** pubrules.mk's `publish-check` builds in `target/publish-check`.
- **§5, docs.rs:** the packaged crate's docs build on nightly with docs.rs's flags, with no warnings.
- **Not applicable to a library:** §9.1, §9.2, §9.3, §9.4, §9.5, §9.6, §9.7, §9.8.

## Checks run

| Check | Result |
|---|---|
| public items read (pubrules) | 63 items, 50 functions, 0 hidden setup line(s) |
| `cargo doc -p pubunit --no-deps` | pass |
| `cargo clippy -p pubunit --all-targets` | pass |
| `cargo test --doc -p pubunit` | pass (63 doctests) |
| docs.rs build: packaged crate, `cargo +nightly doc --no-deps --all-features` with `--cfg docsrs -Z unstable-options --generate-link-to-definition -D warnings` | pass, no warnings |
| `cargo publish --dry-run --locked -p pubunit` | pass |
| `cargo +1.89 check --locked -p pubunit` (MSRV) | pass |
| `make doc-coverage-check` (whole repository) | pass |
| `make vectors-check` (whole repository) | pass |
| `make supply-chain-check` (whole repository) | pass |
| `make deny` (whole repository) | pass |
| `make vet` (whole repository) | pass |

## Checks not run

- **`make fuzz-smoke` and `make functional`:** CI runs them on the release pull request.
