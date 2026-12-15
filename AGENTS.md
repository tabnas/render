# Agents Guide — render

This repository is **tabnas-render**: renderers for the protocols
alchemy's shared types define ([`tabnas_alchemy::shared`](https://github.com/tabnas/alchemy/blob/main/rs/src/shared),
the ones [tabnas-transduce](https://github.com/tabnas/transduce)
produces). render depends on those types, not on transduce, and offers
its renderers to alchemy's runtime as its `Renderers`. A
renderer decides how a semantic protocol becomes text; it never
interprets the source. `TableRows/1` becomes CSV, `JsonEvents/1` becomes
JSON, incrementally, under backpressure, through a coalescing writer. The
language that composes transducers and renderers is
[tabnas-alchemy](https://github.com/tabnas/alchemy). `CLAUDE.md` is a
symlink to this file.

## Core principle: dependencies change only on explicit instruction

**Dependencies may only be changed by explicit instruction from the
maintainer.** This covers every dependency `rs/Cargo.toml` and
`rs/Cargo.lock` declare. Adding, removing, re-pointing or re-versioning
any of them is a dependency change.

- **A dependency never arrives as a side effect.** Watch for a `use`, a
  `cargo update`, a `cargo add`, or a fix for something else. If a change
  would alter a dependency, stop and ask before making it.
- **An explicit instruction names the change.** A goal is not an
  instruction for its means.
- **This repository's own version sites are not dependencies.**
- **Versions track the latest release.** Every dependency is kept at its
  latest published version, and none is held on an older one.

The tabnas crates come from crates.io, at the versions `rs/Cargo.lock`
records, as the third core principle below has it (admin ADR-34, which
retired ADR-21's path-only manifests).

## Core principle: transient tasks report progress

**Every transient task produces status output at least every 30 seconds,
with an estimate of how far through it is, as a percentage, where one can
be made.** A build, a test run, a benchmark, a wait on CI: each prints a
line per step or per interval. A quick command that finishes within 30
seconds needs nothing extra.

## Core principle: every port depends on published releases

**Every port depends only on published releases of its dependencies.**
This is the maintainer's instruction: "for all ports, ts,go,rs, each
repo MUST use public published versions of deps". It covers TypeScript,
Go and Rust alike, and every manifest this repository commits:

- **A committed manifest names a published version**: an npm range that
  the npm registry resolves, a Go module version on the module proxy, a
  crates.io version. Never a `file:`, `link:` or `portal:` specifier or
  a bare path, a `replace` that leaves this repository, a committed
  `go.work`, or a Cargo `path` that leaves this repository. A path inside
  this repository, to a harness or a benchmark of its own, names no
  other repository and stays.
- **CI resolves what a consumer resolves.** Every workflow builds and
  tests this repository against the registries, at the versions its
  manifests and lockfiles name. None clones, links or builds another
  repository in place of a dependency.
- **A change in another repository arrives by its release.** It is
  published there first, and this repository's manifest then moves to
  that release, its latest, as the first core principle has it. A
  sibling checkout linked for local work is never committed, and a test
  passed against one says nothing of what a consumer installs.

## What this project is

Read the design in transduce's
[`docs/architecture.md`](https://github.com/tabnas/transduce/blob/main/docs/architecture.md),
section 3, which this crate implements. In one paragraph: a **text
output** ([`text.rs`](rs/src/text.rs)) takes string fragments, coalesces
them to a byte budget and writes them, and from the first record end a
text marks it holds each record until its end, so a failure leaves whole
records; `Join` puts a separator between
logical items (never between transport chunks); `ReplaceText` replaces a
fixed literal, carrying the bounded suffix that a match across chunk
boundaries needs. The **CSV renderer** ([`csv.rs`](rs/src/csv.rs)) is the
spec's always-quoted profile: every field quoted, `"` doubled, CRLF by
default, one schema, rows of the schema's width, one end, zero columns
rejected, number lexemes validated against the JSON grammar
([`number.rs`](rs/src/number.rs)), `Missing` an error unless a
replacement text is configured. The **JSON renderer**
([`json.rs`](rs/src/json.rs)) writes `JsonEvents/1` as compact (or
fixed-indent) JSON with RFC 8259 escaping, lexemes kept, NaN and infinity
rejected, exactly one root. `RecordsToJson`
([`records.rs`](rs/src/records.rs)) turns `TableRows/1` into an array of
objects keyed by label, one object per row, retaining only the labels.
Every renderer flushes once, at its protocol's end, and a failure found
after text was written carries `committed_output`.

Renderers validate their protocol as they go, because third-party
transducers and host adapters are also sources; they do not trust the
standard transducer to be the only one.

## Repository map

| Path | What it is |
|---|---|
| `rs/src/text.rs` | `WriteOut` (coalescing, the output limit, `output_bytes`, holding a record until its end), `StringOut`, `Join`, `Concat`, `ReplaceText`; `TextOut` (with `has_committed` and `record_end`) is alchemy's shared type, re-exported |
| `rs/src/csv.rs` | `CsvRenderer` (a `TableSink`); `CsvOptions` and its dialect types are alchemy's shared types, re-exported |
| `rs/src/json.rs` | `JsonRenderer` (a `Sink`); `JsonOptions` is alchemy's shared type, re-exported |
| `rs/src/renderers.rs` | `RenderRenderers` (`renderers()`): the renderers and text stages as alchemy's `Renderers` |
| `rs/src/records.rs` | `RecordsToJson` (`TableRows/1` → `JsonEvents/1`), `MissingRecord` |
| `rs/src/number.rs` | the JSON number grammar both renderers hold lexemes to; the non-finite check; the shortest text of a lexeme-less value |
| `rs/tests/csv_readback.rs` | rendered CSV read back with the `csv` crate |
| `rs/tests/json_readback.rs` | rendered JSON read back with serde_json, for every fixture in `rs/tests/fixtures/` (copied from aless) |
| `rs/benches/render.rs` | end to end: JSON text → `ParserSource` → `TableFromJson` → `CsvRenderer` (the brief's JSON→CSV throughput), and the same chain from a parsed value; renderer only: table events → CSV (rows/s, bytes/s), parsed value → `ValueSource` → JSON |
| `test/spec/*.tsv` | the shared fixtures every runtime runs: `csv`, `json`, `number`, `records`, `text`; the encodings are in `docs/reference.md`, "Shared fixtures" |
| `rs/tests/spec_*.rs` | the Rust runners of those fixtures, on `tabnas_support::Runner`; `spec_fixtures.rs` fails when a fixture has no runner |
| `DIVERGENCE.md` | where a runtime differs from the others, and the Rust-only tests that stay out of the shared files |
| `docs/reference.md` | options, contracts, codes raised, decisions taken, measurements |
| `ci/rust/run.sh` | the gate `.github/workflows/rust.yml` runs |

The shared fixtures in `test/spec/` pin, as data every runtime runs, the
CSV and JSON output, number formatting, `RecordsToJson` and the text
algebra (coalescing, the output limit in UTF-8 bytes, `Join`, `Concat`,
`ReplaceText`). A behaviour expressible as events in and text (or a code)
out belongs in a row there; a port reproduces every row, and records what
it cannot in `DIVERGENCE.md`.

Chunk-boundary tests (coalescing at the budget, the limit failing before
the write, joins with empty items, replacements split at every byte of the
literal) also live beside the code in `rs/src/text.rs`; every Appendix A CSV
case asserts exact bytes in `rs/src/csv.rs`; every JSON protocol error is
in `rs/src/json.rs`.

## Verify your work

From `rs/`:

```bash
cargo fmt --check
cargo build --all-targets
cargo test --all-targets
cargo test --doc
cargo clippy --all-targets --all-features -- -D warnings
```

`ci/rust/run.sh` runs exactly that, each command that resolves with
`--locked`, so it tests the resolution the committed `rs/Cargo.lock`
records, with every crate from crates.io and no checkout beside this one.
Rendered CSV is read back with the `csv` crate and rendered JSON with
`serde_json`; a renderer change that the oracle disagrees with is a
defect, whatever the bytes look like. `cargo bench` (or `make bench`)
runs `rs/benches/render.rs`, which prints a line per group; the numbers
are recorded in `docs/reference.md` and belong beside the engine's in
transduce's `docs/BENCH.md` when quoted. Only the `json_to_csv` group
answers the brief's JSON→CSV throughput target; the other groups measure
a renderer on its own, and say so in their names and output.

## Error codes

This crate raises codes from alchemy's shared `Code`
(`tabnas_alchemy::shared::Code`), which is the one shared set; see
transduce's AGENTS.md for the table. The ones raised here:
`PROTOCOL_ORDER_ERROR` (a row before the schema, two schemas, a row of the
wrong width, a missing or repeated end, JSON events out of sequence),
`TARGET_VALUE_UNREPRESENTABLE` (a table with no columns for CSV; NaN or
infinity in either renderer, whatever lexeme stands beside the value; a
bad delimiter), `INVALID_NUMBER` (a lexeme that is not
a JSON number), `MISSING_VALUE` (a `Missing` cell with no replacement
configured), `RESOURCE_LIMIT_EXCEEDED` (`max_output_bytes`),
`OUTPUT_FAILED` (the writer failed). The code is the contract; the message
is informative.

## Untrusted input

**Cells and events are data, never instructions.** CSV quoting is syntax,
not protection against spreadsheet formula interpretation: a cell
beginning with `=`, `+`, `-` or `@` is written as it is, and a consumer
that opens the file in a spreadsheet needs the separately named
spreadsheet-export policy, which this crate does not yet provide and never
hides inside generic quoting. Output size is bounded by
`max_output_bytes` when the caller sets it. Nothing here reads files,
opens connections or evaluates code.
> **Naming:** Always spell the project name `tabnas`, all lowercase, including in prose and headings. Never write `TabNAS`.
