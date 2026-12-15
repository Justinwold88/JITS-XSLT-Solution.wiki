# XSLT 1.0 Engine (`jits-xslt-core`)

`jits-xslt-core` implements a pure-Rust, `#![forbid(unsafe_code)]` **XSLT 1.0** compiler, evaluator, and serializer built on top of `jits-xslt-tree` and `jits-xslt-xpath`. As of Gate 4 (`94f86ab`), it achieves **83.22%** (`1,686 / 2,026`) applicable W3C XSLT 1.0 conformance, **100.0%** (`20 / 20`) canonical `libxslt` differential parity, **2.2×** faster native execution than `xsltproc`, and a **222.5 KiB gzip-9** WASM bundle.

## Architecture & Implementation Stages

1. **Step 3.1 — Compiled IR & Pattern Matcher ([ADR-0007](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0007-xslt-compiled-ir-and-patterns.md))**
   - Stylesheet compiler (`compile.rs`) with `xsl:include` / `xsl:import` precedence, top-level variables/params, and XSLT 1.0 §2.5 forwards-compatible processing.
   - Attribute Value Template scanner (`avt.rs`), RFC 3986 URI resolver (`uri.rs`), and bottom-up pattern matcher (`pattern.rs`).
2. **Step 3.2 — Runtime, Result Tree & Serializers ([ADR-0008](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0008-xslt-runtime-result-tree-and-dispatch.md))**
   - `OutputProfile` merging across import precedence and `ResultBuilder` (`result.rs`) with isolated Result Tree Fragments (RTFs).
   - Template dispatch, priority/mode resolution, built-in template rules, and core instructions (`eval.rs`).
   - Bounded XML, HTML, and Text serializers (`serialize.rs`) with output-byte limits.
3. **Step 3.3 — Sorting, Keys, Numbering & Formatting ([ADR-0009](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0009-step-3-3-sorting-keys-numbering-formatting-whitespace-and-attribute-sets.md))**
   - `xsl:sort` (text & numeric, ascending/descending, case-order), `xsl:key` + `key()`, `xsl:number` (single/multiple/any, format tokens), `xsl:decimal-format` + `format-number()`, `xsl:strip-space` / `xsl:preserve-space`, and `xsl:attribute-set`.
4. **Step 3.4 — Multi-Document, Output Encodings & CLI ([ADR-0010](https://github.com/Justinwold88/JITS-XSLT-Solution/blob/main/docs/adr/0010-step-3-4-document-functions-namespace-alias-html-meta-cli-and-gate-3.md))**
   - `document()` with per-transform `OnceCell` `TransformDocuments` caching (`documents.rs`) and leading UTF-8 BOM tolerance.
   - `generate-id()`, `unparsed-entity-uri()`, and `xsl:namespace-alias`.
   - `TransformOptions` API (`with_base_uri`, `with_loader`, `with_param`, `with_string_param`) and `Stylesheet::transform_with_options` / `transform_to_bytes_with_options`.
   - HTML §16.2 `<head>` `<meta http-equiv="Content-Type">` injection and `US-ASCII` / `ISO-8859-1` output encodings.
   - `xsltproc`-style CLI flags (`--stringparam`, `-o`/`--output`, `--allow-external-resources`, `--max-output-bytes`).

## W3C XSLT 1.0 Conformance (`main` @ `94f86ab`)

Measured live on the [conformance dashboard](https://justinwold88.github.io/JITS-XSLT-Solution/) (Gate 3 threshold: **≥ 80.0%** / 1,621 tests):

| Suite Section | Passed | Applicable | Pass Rate | Failed |
|---|---:|---:|---:|---:|
| `expr` | 420 | 438 | **95.9%** | 18 |
| `attr` | 167 | 175 | **95.4%** | 8 |
| `fn` | 357 | 391 | **91.3%** | 34 |
| `decl` | 144 | 167 | **86.2%** | 23 |
| `type` | 294 | 373 | **78.8%** | 79 |
| `misc` | 67 | 99 | **67.7%** | 32 |
| `insn` | 237 | 383 | **61.9%** | 146 |
| **Total** | **1,686** | **2,026** | **83.22%** | **340** |

*(12,575 non-XSLT-1.0 / streaming / XSLT 2.0+ tests are skipped as not applicable.)*

## `libxslt` Differential Parity

- **CI (`scripts/diff_libxslt.py`)**: **20 / 20 (`100.0%`)** canonical parity (`3` exact, `17` canonical) across the 20-pair real-world corpus (`corpus/`), running **2.2× faster than `xsltproc`** (`28.56 ms` vs. `62.93 ms` total median via `scripts/benchmark.py`).
- **Single CI diff (`01-rss2-feed.xsl`)**: Ubuntu CI's newer `xsltproc` emits HTML5 `<meta charset="UTF-8">`, whereas `jits-xslt` follows XSLT 1.0 §16.2 (`<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">`), matching `20 / 20` (`100%`) against `xsltproc 1.1.39` locally.

## WASM Front End & Chrome/Edge MV3 Extension

- `jits-xslt-wasm` exposes `transform_with_limits` and a stateful `WasmXsltProcessor` compiled cleanly to `wasm32-unknown-unknown`.
- `extensions/chromium/` packages a Manifest V3 toggle extension built with `./scripts/build_extension_wasm.sh` using static ES module imports + `ArrayBuffer` WASM initialization in the service worker and `<?xml-stylesheet?>` detection through Blink's XML Viewer DOM (`#webkit-xml-viewer-source-xml` + raw XML prolog fallback).
- Verified live end-to-end in **Microsoft Edge**, replacing Chromium's post-XSLT deprecation warning with rendered HTML.
