# Architecture & Crates

JITS-XSLT-Solution is organized as a 6-crate Cargo workspace (Rust Edition 2021, MSRV 1.80 for core crates), a Chrome/Edge Manifest V3 extension (`extensions/chromium/`), and a standalone `fuzz/` crate.

## Workspace Layout

| Crate / Component | Role | `unsafe` Policy | Status |
|---|---|---|---|
| `crates/jits-xslt-tree` | Arena XML/XPath data model, hardened `xml` v1.4.0 parser, internal DTD metadata, multi-document `DocumentStore` | `#![forbid(unsafe_code)]` | **Complete** (Steps 2.1, 2.2, PR #15) |
| `crates/jits-xslt-xpath` | XPath 1.0 lexer, recursive-descent parser, 13-axis evaluator, 27 core functions, execution & text limits | `#![forbid(unsafe_code)]` | **Gate 2 Complete — 100% on 437-case suite** (PRs #8, #9, #15, #17–#19) |
| `crates/jits-xslt-conformance` | Internal (`publish = false`) XPath 1.0 conformance runner & `--queries` differential driver | `#![forbid(unsafe_code)]` | **Complete** (PRs #18, #19) |
| `crates/jits-xslt-core` | XSLT 1.0 compiler, pattern matcher, runtime, sorting, keys, numbering, `document()`, XML/HTML/Text serializers | `#![forbid(unsafe_code)]` | **Gate 3 Complete — 83.22% W3C XSLT 1.0, 100% `libxslt` parity** (PRs #22–#46) |
| `crates/jits-xslt-cli` | `xsltproc`-style CLI (`jits-xslt`) + `jits-xslt scan` static XML/XSLT security scanner (SARIF 2.1.0) | `#![forbid(unsafe_code)]` | **Complete** (PRs #43, #44) |
| `crates/jits-xslt-wasm` | Browser WASM engine (`WasmXsltProcessor`, `MapResourceLoader`) via `wasm-bindgen` + `[profile.wasm-release]` | Checked on `wasm32-unknown-unknown` in CI | **Gate 4 Complete — 222.5 KiB gzip-9** (PRs #39, #47, #49, #50) |
| `packages/jits-xslt-polyfill/` | Drop-in browser `XSLTProcessor` npm polyfill + recursive async preloader + `.d.ts` | Pure JS/TS + `jits-xslt-wasm` | **Gate 4 Complete** (PR #47) |
| `extensions/chromium/` | Chrome / Microsoft Edge MV3 toggle extension with async preloader & store packager (`230.0 KiB` ZIP) | Pure JS + `jits-xslt-wasm` | **Gate 4 Complete** (PRs #26, #39, #40, #48) |
| `dashboard/playground.html` | Live client-side WASM XSLT 1.0 playground deployed to GitHub Pages | Pure HTML/JS + `jits-xslt-wasm` | **Live** (PRs #49, #50) |
| `fuzz/` | `cargo-fuzz` / libFuzzer targets (`parse_xml`, `parse_xpath`, `eval_xpath`, `transform_xslt`) | Standalone fuzz crate | **Active in nightly CI** (0 crashes across 1M+ runs each) |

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
- Introduced in PR #15 and documented in [ADR-0006](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0006-multi-document-node-ref.md), now powering XSLT `document()` via per-transform `OnceCell` caching (`TransformDocuments` in `jits-xslt-core/src/documents.rs`).
- Every node reference in XPath is a `NodeRef { doc: DocId, node: NodeId }` (8 bytes).
- `DocumentStore` abstracts lookup across multiple parsed documents (`Document` implements `DocumentStore` for single-document use; `DocumentPool` / `TransformDocuments` hold multi-document sets).
- Node-sets are strictly sorted and deduplicated in deterministic `(DocId, NodeId)` order.

## Architecture Decision Records (ADRs)

Full ADRs live in [`docs/adr/`](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/README.md):

- **[ADR-0001](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0001-arena-xml-tree.md)** — Arena-Allocated XML Tree with Integer Node IDs
- **[ADR-0002](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0002-xml-parser-trait-and-dtd.md)** — Swappable Rust XML Parser Trait & Internal DTD Strategy
- **[ADR-0003](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0003-string-interning.md)** — String Interning for Element, Attribute, and Namespace Names
- **[ADR-0004](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0004-libxslt-error-parity-and-security.md)** — `libxslt` Error-Recovery Parity & Secure-by-Default Execution
- **[ADR-0005](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0005-sync-core-resource-loader.md)** — Synchronous Core `ResourceLoader` Trait vs. Async Browser Fetch
- **[ADR-0006](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0006-multi-document-node-ref.md)** — Multi-Document Node References (`NodeRef`) and `DocumentStore`
- **[ADR-0007](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0007-xslt-compiled-ir-and-patterns.md)** — Compiled XSLT 1.0 Stylesheet IR and Bottom-Up Pattern Matching
- **[ADR-0008](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0008-xslt-runtime-result-tree-and-dispatch.md)** — XSLT 1.0 Runtime Execution, Result Tree Construction, and Serialization
- **[ADR-0009](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0009-step-3-3-sorting-keys-numbering-formatting-whitespace-and-attribute-sets.md)** — Step 3.3: Sorting, Keys, Numbering, Decimal Formatting, Source Whitespace, and Attribute Sets
- **[ADR-0010](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0010-step-3-4-document-functions-namespace-alias-html-meta-cli-and-gate-3.md)** — Step 3.4: `document()`, `generate-id()`, `unparsed-entity-uri()`, `xsl:namespace-alias`, HTML §16.2 `<meta>`, CLI/Fuzz Polish, and Gate 3
