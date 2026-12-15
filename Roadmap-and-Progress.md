# Roadmap & Progress

Target schedule: **~16 weeks** (~40 hrs/week), with public launch at **Week 12**, **v1 at Week 16**, and maintenance handoff at Month 5.

## Milestones & Gates

| Phase / Gate | Scope | Status |
|---|---|---|
| **Gate 1 (Phase 1)** | Public repo, protected `main`, workspace scaffold, governance, ADRs, CI + live GitHub Pages dashboard, 20-pair real-world corpus, 12 hostile XML fixtures, nightly fuzzing | **Done** (PRs #1–#4) |
| **Step 2.1** | Arena node model (`jits-xslt-tree`) | **Done** (PR #6, `4ec1bb7`) |
| **Step 2.2** | Hardened `xml` v1.4.0 parser, DTD metadata, security suite, `parse_xml` fuzz target | **Done** (PR #7, `1bc5c8e`) |
| **Step 2.3** | XPath 1.0 lexer & recursive-descent parser, `parse_xpath` fuzz target | **Done** (PR #8, `9b9edaa`) |
| **Step 2.4** | XPath 1.0 evaluator, 13 axes, predicates, operators, limits | **Done** (PR #9, `f3bfe7f`) |
| **Multi-Doc Prep & Housekeeping** | `DocId`, `NodeRef`, `DocumentStore`, `DocumentPool`, `ADR-0006`, `eval_xpath` fuzz target, CI action bumps | **Done** (PRs #10–#16, `0e9e360`) |
| **Step 2.5** | All 27 XPath 1.0 core functions, `CoreFunctions` default resolver, `charge_text` limits, 21 integration test suites | **Done** (PR #17, `bec95d7`) |
| **Step 2.6 (Gate 2)** | `jits-xslt-conformance` crate, 437-case W3C XPath 1.0 suite (**100% passing**, 90% per-section CI gate), `diff_xpath_libxml2.py` (988/988 corpus match, 10 spec-cited `libxml2` divergences / 22 cases, 0 unexplained), live XPath 1.0 dashboard section, Gate 2 docs sign-off | **Done** (PR #18 `e52e6f0`, PR #19 `7cb005b`, PR #20 `230bd1d`) |
| **Step 3.1** | Compiled XSLT 1.0 IR (`ADR-0007`), AVT scanner (`avt.rs`), RFC 3986 URI resolver (`uri.rs`), bottom-up pattern matcher (`pattern.rs`), stylesheet compiler with §2.5 forwards-compatible mode (`compile.rs`), 20/20 real-world corpus stylesheets compiling | **Done** (PR #22, PR #23 `e2a430b`) |
| **Step 3.2 (Runtime & Extension Shell)** | `ADR-0008` runtime design (`OutputProfile`, `ResultBuilder`, `RuntimeValue` RTF isolation), template dispatch & core instructions (`eval.rs`), bounded XML/HTML/Text serializers (`serialize.rs`), plus Chrome/Edge MV3 toggle extension shell (`extensions/chromium/`) | **Done** (PRs #24–#33) |
| **Step 3.3 (Sorting, Keys, Numbering & Live WASM Extension)** | `ADR-0009` (`xsl:sort`, `xsl:key` + `key()`, `xsl:number`, `xsl:decimal-format` + `format-number()`, `xsl:strip-space`, `xsl:attribute-set`), canonical `libxslt` differential harness (**95.0% / 19 of 20**), and live `jits-xslt-wasm` integration into `extensions/chromium/` (verified end-to-end in Microsoft Edge) | **Done** (PRs #34–#40: `779a071`, `f5bd655`) |
| **Step 3.4 (Gate 3)** | `ADR-0010` (`document()` with `OnceCell` `TransformDocuments` + BOM stripping, `generate-id()`, `unparsed-entity-uri()`, `xsl:namespace-alias`, `TransformOptions` params, HTML §16.2 `<meta>`, `US-ASCII`/`ISO-8859-1`), `transform_xslt` fuzz target (1.35M+ crash-free runs), `xsltproc`-style CLI flags, and **82.92% (1,680 / 2,026)** W3C XSLT 1.0 conformance | **Done** (PR #41 `b0ddd71`, PR #42 `b8e87c6`, PR #43 `759cbb8`) |
| **Post-Phase 3 Wedge & Harness** | `jits-xslt scan` static XML/XSLT security CLI + SARIF GitHub Action (PR #44), README/Wiki sync (PR #45), tightened W3C conformance (**83.22%**) & `libxslt` parity (**100.0% / 20 of 20**) (PR #46) | **Done** (PRs #44–#46, `beef7eb`) |
| **Phase 4 (Gate 4)** | `packages/jits-xslt-polyfill/` npm `XSLTProcessor` polyfill & async preloader (PR #47), MV3 store packager (`230.0 KiB` ZIP) + `scripts/benchmark.py` (**2.2× faster than `xsltproc`**) (PR #48), `wasm-release` + `wasm-opt -Oz` (**222.5 KiB gzip-9** WASM) + live GitHub Pages playground (PRs #49–#50) | **Done** (PRs #47–#50, `94f86ab`) |
| **Phase 5 (v1)** | Push W3C XSLT 1.0 conformance toward 90%–95%+, PyO3 Python bindings (`crates/jits-xslt-py`), `libxslt`-subset C API (`crates/jits-xslt-c`), OSS-Fuzz, `v1.0.0` | **Next** |

## Practical Ecosystem & Sustainability Sequence

The core engine (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) remains **100% open source (`MIT OR Apache-2.0`)** and human-authored (preserving NLnet / NGI Zero eligibility). Ecosystem and commercial offerings layer cleanly around the finished core:

1. **Now → Week 12 (Polyfill, Store Launch & Benchmarks)**: Complete Phase 4 (`jits-xslt-wasm` npm `XSLTProcessor` polyfill with async preloader, Chrome Web Store & Edge Add-ons launch of the toggle extension for legacy XML portals and managed enterprise fleets), continuous fuzzing proof, benchmarks vs. `libxslt` / `libxslt`-WASM, and the NLnet / NGI Zero grant track.
2. **Self-Hosted DevOps Wedge (`jits-xslt scan`)**: Ship the free `jits-xslt scan` CLI and GitHub Action (SARIF 2.1.0 output for GitHub Code Scanning, PR #44) flagging XXE, entity bombs, external XSLT fetches, `disable-output-escaping` XSS, legacy script/file-write extensions, and strict XML parser errors inside users' own CI/VPCs (no cloud XML upload required).
3. **Week 12+ (Launch, Consulting & Self-Hosted Compliance)**: Pair v1 launch, live conformance dashboard, fuzzing results, and benchmarks with **Legacy XSLT Security Audit & `libxslt` Migration** services via [JustIn Time Software Solutions](https://justintimesoftware.solutions), adding paid self-hosted compliance/audit reports (SOC 2 / ISO 27001 / PCI-DSS evidence) and SLA support as enterprise demand validates them.

## Definition of Done (v1)

- ≥ 95% applicable XSLT 1.0 + XPath 1.0 conformance tests passing.
- Zero `unsafe` blocks in core crates + continuous fuzzing.
- Competitive or faster execution speed and smaller compressed WASM bundle than Google's `libxslt`-WASM polyfill.
- Differential parity with `libxslt` across the 20-pair real-world corpus.
