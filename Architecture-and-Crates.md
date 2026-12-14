# Architecture & Crates

JITS-XSLT-Solution is organized as a 6-crate Cargo workspace (Rust Edition 2021, MSRV 1.80 for core crates) plus a standalone `fuzz/` crate.

## Workspace Layout

| Crate | Role | `unsafe` Policy | Status |
|---|---|---|---|
| `crates/jits-xslt-tree` | Arena XML/XPath data model, hardened `xml` v1.4.0 parser, internal DTD metadata, multi-document `DocumentStore` | `#![forbid(unsafe_code)]` | Complete (Steps 2.1, 2.2, PR #15) |
| `crates/jits-xslt-xpath` | XPath 1.0 lexer, recursive-descent parser, 13-axis evaluator, 27 core functions, execution & text limits | `#![forbid(unsafe_code)]` | **Gate 2 Complete — 100% on 437-case suite** (PRs #8, #9, #15, #17–#19) |
| `crates/jits-xslt-conformance` | Internal (`publish = false`) XPath 1.0 conformance runner & `--queries` differential driver | `#![forbid(unsafe_code)]` | Complete (PRs #18, #19) |
| `crates/jits-xslt-core` | XSLT 1.0 stylesheet compiler, pattern matcher, template dispatch, keys, sorting, serialization | `#![forbid(unsafe_code)]` | Scaffolded — **starts in Phase 3** |
| `crates/jits-xslt-cli` | `xsltproc`-style CLI binary (`jits-xslt`) | `#![forbid(unsafe_code)]` | Scaffolded + smoke-tested in CI |
| `crates/jits-xslt-wasm` | Browser `XSLTProcessor` polyfill via `wasm-bindgen` | Checked on `wasm32-unknown-unknown` in CI | Scaffolded — builds in Phase 4 |
| `fuzz/` | `cargo-fuzz` / libFuzzer targets (`parse_xml`, `parse_xpath`, `eval_xpath`) | Standalone fuzz crate | Active in nightly CI |

## Data Model (`jits-xslt-tree`)

### Arena Allocation & Uniform `NodeId`s
- All nodes in a document—`Root`, `Element`, `Attribute`, `Namespace`, `Text`, `Comment`, and `ProcessingInstruction`—live in a contiguous arena indexed by compact `NodeId`s (`interner.rs`, `node.rs`, `document.rs`, `builder.rs`).
- Strings and QNames are interned via `Interner` (`Symbol`).
- Each node records `subtree_end`, allowing `Document::string_value()` to run in linear time over the arena slice without recursive tree traversal.
- Because XPath 1.0 and XSLT 1.0 operate over immutable source trees, the arena model avoids live-iterator/ref-counting overhead and maps cleanly to WASM linear memory.

### Hardened XML Parsing (`XmlRsParser`)
- Built behind the `XmlParser` trait using `xml` v1.4.0 (`kornelski/xml-rs`, MIT, MSRV 1.73), swappable to `quick-xml` later if benchmarks show parsing is a bottleneck.
- Enforces strict XML 1.0 well-formedness and bounded internal DTD entity expansion via `ParserLimits`.
- Extracts internal DTD metadata (`dtd.rs`) to support `Document::element_by_id()` (for XPath `id()`) and `Document::unparsed_entity_uri()` (for XSLT `unparsed-entity-uri()`).

### Multi-Document Support (`DocId`, `NodeRef`, `DocumentStore`)
- Introduced in PR #15 and documented in [ADR-0006](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0006-multi-document-node-ref.md) ahead of XSLT `document()`.
- Every node reference in XPath is a `NodeRef { doc: DocId, node: NodeId }` (8 bytes).
- `DocumentStore` abstracts lookup across multiple parsed documents (`Document` implements `DocumentStore` for single-document use; `DocumentPool` holds multi-document sets).
- Node-sets are strictly sorted and deduplicated in deterministic `(DocId, NodeId)` order.

## Architecture Decision Records (ADRs)

Full ADRs live in [`docs/adr/`](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/README.md):

- **ADR-0001** — Workspace structure & crate boundaries
- **ADR-0002** — XML parser selection (`xml` v1.4.0 behind `XmlParser` trait, updated in PR #7)
- **ADR-0003** — Arena DOM & node model
- **ADR-0004** — Security defaults & resource limits
- **ADR-0005** — Conformance & differential testing strategy
- **ADR-0006** — Multi-document `NodeRef`, `DocId`, `DocumentStore`, and deterministic `(DocId, NodeId)` ordering (PR #16)
