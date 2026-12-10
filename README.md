# tabnas-render

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/render-npm.svg)](https://www.npmjs.com/package/@tabnas/render)
[![CI](https://github.com/tabnas/render/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/render/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/render-go.svg)](https://pkg.go.dev/github.com/tabnas/render/go)
[![crates.io](https://tabnas.github.io/status/badges/render-crate.svg)](https://crates.io/crates/tabnas-render)
[![tabnas standard](https://tabnas.github.io/status/badges/render-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

Renderers for the event and table protocols of alchemy's shared types
([`tabnas_alchemy::shared`](https://github.com/tabnas/alchemy), the protocols
[tabnas-transduce](https://github.com/tabnas/transduce) produces): streamed
tables become CSV, streamed events become JSON,
incrementally and under backpressure. A renderer decides how a semantic
protocol becomes text and never interprets the source; that separation is
the point.

```text
TableRows/1 ──▶ CsvRenderer ──▶ text     JsonEvents/1 ──▶ JsonRenderer ──▶ text
TableRows/1 ──▶ RecordsToJson ──▶ JsonEvents/1
```

- **Always-quoted CSV** (the standard profile): every field quoted, `"`
  doubled, CRLF line endings, exact number lexemes, explicit null and
  missing policies. Other delimiters, LF and minimal quoting are an
  explicitly selected dialect.
- **Compact JSON** with RFC 8259 escaping and lexemes kept; fixed-indent
  pretty printing as a separate profile.
- **Validated as it goes**: one schema, rows of the schema's width, one
  end, one root value; protocol errors carry the stable codes every stage
  shares, and say whether output had already been written.
- **Bounded output**: fragments are coalesced to a byte budget (32 KiB by
  default) before they reach the writer, `max_output_bytes` fails before
  the fragment that would exceed it, and `output_bytes` is counted into
  the shared metrics.
- **Whole records on failure**: the renderers mark where each record
  ends (a CSV row, a value inside a JSON document's root), and the writer
  holds a record until its end, so a run that fails part way leaves whole
  records behind and none half written.

Rust only for now. The language that composes transducers and renderers
is [tabnas-alchemy](https://github.com/tabnas/alchemy); the `dmog`
command ([tabnas/dmog](https://github.com/tabnas/dmog)) exposes both from
the command line.

## Use

A table arrives as `TableRows/1` events and leaves as CSV bytes; this
example (a doctest, so it is kept true) renders two rows to a `Vec<u8>`
through the coalescing writer:

```rust
use tabnas_render::{CsvOptions, CsvRenderer, WriteOut};
use tabnas_alchemy::shared::{Cell, PublicColumn, TableEvent, TableSink};

let columns = [PublicColumn::new("name"), PublicColumn::new("balance")];
let mut csv = CsvRenderer::new(WriteOut::new(Vec::new()), CsvOptions::default())?;
csv.table_event(TableEvent::Schema(&columns))?;
csv.table_event(TableEvent::Row(&[
    Cell::String("Ada, \"the\" first".into()),
    Cell::Number { value: 50.25, lexeme: Some("50.250".into()) },
]))?;
csv.table_event(TableEvent::Row(&[Cell::Null, Cell::Bool(false)]))?;
csv.table_event(TableEvent::End)?;   // flushes the writer

let bytes = csv.into_inner().into_inner();   // hands the Vec back; never flushes
assert_eq!(
    String::from_utf8(bytes).unwrap(),
    "\"name\",\"balance\"\r\n\"Ada, \"\"the\"\" first\",\"50.250\"\r\n\"\",\"false\"\r\n"
);
# Ok::<(), tabnas_alchemy::shared::Fail>(())
```

`JsonRenderer` is a `tabnas_alchemy::shared::Sink` and takes `JsonEvents/1`
the same way; `RecordsToJson` sits between a table and a `Sink` to write the
table as an array of objects. `renderers()` offers all of them to alchemy's
runtime as its `Renderers`.

## Layout

| Path | What it is |
|---|---|
| [`rs/`](rs/) | the `tabnas-render` crate (library `tabnas_render`) |
| [`test/spec/`](test/spec/) | the shared fixtures every runtime runs; [`DIVERGENCE.md`](DIVERGENCE.md) records where a runtime differs |
| [`docs/reference.md`](docs/reference.md) | the options, the contracts, the codes raised and the decisions taken; the design lives in transduce's `docs/architecture.md`, section 3 |
| [`ci/rust/run.sh`](ci/rust/run.sh) | the gate CI runs |

## Build and test

The Rust crate takes alchemy's shared types, transduce, the engine and
the grammars from crates.io, at the versions `rs/Cargo.lock` records, so
no checkout beside this one is needed. A sibling linked for local work is
never committed.

```bash
make build
make test
make bench     # criterion; prints a line per group
```

Contributors and agents: read [`AGENTS.md`](AGENTS.md).

## License

MIT. Copyright (c) Richard Rodger.
