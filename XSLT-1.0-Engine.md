# XSLT 1.0 Engine (`jits-xslt-core`)

`jits-xslt-core` implements a pure-Rust, `#![forbid(unsafe_code)]` **XSLT 1.0** compiler, evaluator, and serializer built on top of `jits-xslt-tree` and `jits-xslt-xpath`. As of `7f61a73` (PR #72), live W3C XSLT 1.0 conformance stands at **95.49%** (**1,777 / 1,861** applicable tests passing; **96.05%** excluding 11 intentional security-policy DTD/XXE refusals) with **100.0%** (`20 / 20`) canonical `libxslt` differential parity.

## Architecture & Implementation Stages

1. **Step 3.1 — Compiled IR & Pattern Matcher ([ADR-0007](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0007-xslt-compiled-ir-and-patterns.md))**: Stylesheet compiler (`compile.rs`), `xsl:include` / `xsl:import` precedence, AVT scanner (`avt.rs`), RFC 3986 URI resolver (`uri.rs`), bottom-up pattern matcher (`pattern.rs`), and §2.5 forwards-compatible processing.
2. **Step 3.2 — Runtime, Result Tree & Serializers ([ADR-0008](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0008-xslt-runtime-result-tree-and-dispatch.md))**: `OutputProfile` merging, `ResultBuilder` (`result.rs`) with isolated Result Tree Fragments (RTFs), template dispatch, and bounded XML/HTML/Text serializers (`serialize.rs`).
3. **Step 3.3 — Sorting, Keys, Numbering & Formatting ([ADR-0009](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0009-step-3-3-sorting-keys-numbering-formatting-whitespace-and-attribute-sets.md))**: `xsl:sort`, `xsl:key` + `key()`, `xsl:number`, `xsl:decimal-format` + `format-number()`, `xsl:strip-space` / `xsl:preserve-space`, and `xsl:attribute-set`.
4. **Step 3.4 — Multi-Document, Output Encodings & CLI ([ADR-0010](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0010-step-3-4-document-functions-namespace-alias-html-meta-cli-and-gate-3.md))**: `document()` with per-transform `OnceCell` `TransformDocuments` caching (`documents.rs`), `generate-id()`, `unparsed-entity-uri()`, `xsl:namespace-alias`, `TransformOptions` API, HTML §16.2 `<meta>`, `US-ASCII` / `ISO-8859-1` encodings, and `xsltproc`-style CLI flags.
5. **Step 2B & Step 2C — Phase 5 Conformance Push ([ADR-0011](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0011-step-2b-namespace-fixup-and-key-conformance.md), [ADR-0012](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0012-step-2c-conformance-to-95-percent.md))**: Namespace fixup & `xsl:element`/`xsl:attribute` QName handling, key/number/import precedence refinements, `xsl:fallback` & `extension-element-prefixes`, `TransformOptions::message_handler` + CLI `stderr`, §11.4 global variable/param root-node & empty-scope evaluation, §7.1.4 `xsl:attribute-set` scope isolation, empty-instruction validation, §7.4 `xsl:comment` hyphen recovery, and §7.1.1 literal result element namespace copying.

## Phase 5 W3C XSLT 1.0 Conformance (`7f61a73`)

Measured live on the [conformance dashboard](https://justinwold88.github.io/JITS-XSLT-Solution/) (Phase 5 exit gate: **≥ 95.0%** — **Passed**):

| Suite Section | Passed | Applicable | Pass Rate | Failed |
|---|---:|---:|---:|---:|
| `expr` | 430 | 434 | **99.1%** | 4 |
| `type` | 351 | 357 | **98.3%** | 6 |
| `attr` | 170 | 173 | **98.3%** | 3 |
| `decl` | 143 | 150 | **95.3%** | 7 |
| `fn` | 367 | 386 | **95.1%** | 19 |
| `insn` | 245 | 264 | **92.8%** | 19 |
| `misc` | 71 | 97 | **73.2%** | 26 |
| **Total** | **1,777** | **1,861** | **95.49%** | **84** |

*(12,740 non-XSLT-1.0 / streaming / XSLT 2.0+ tests are skipped as not applicable. 11 of the 84 remaining failures are intentional security-policy DTD/XXE refusals under ADR-0002 / ADR-0004; excluding those gives **96.05%** / `1,777 / 1,850`.)*

## `libxslt` Differential Parity & Benchmarks

- **Differential Parity**: **20 / 20 (`100.0%`)** canonical parity against `xsltproc` across the real-world corpus (`3` exact, `17` canonical).
- **Execution Speed**: **2.2× faster than `xsltproc`** (`28.56 ms` vs. `62.93 ms` total median across 20 corpus pairs via `scripts/benchmark.py`).
- **WASM Bundle Size**: **514.1 KiB raw / 222.5 KiB gzip-9** under `[profile.wasm-release]` + `wasm-opt -Oz --strip-debug`.
