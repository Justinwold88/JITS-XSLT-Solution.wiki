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
| **Step 3.1** | Compiled XSLT 1.0 IR (`ADR-0007`), AVT scanner (`avt.rs`), RFC 3986 URI resolver (`uri.rs`), bottom-up pattern matcher (`pattern.rs`), stylesheet compiler with §2.5 forwards-compatible mode (`compile.rs`), 20/20 real-world corpus stylesheets compiling | **Done** (PR #23 `e2a430b`, PR #22) |
| **Step 3.2 Prep & Extension Shell** | Refined `ADR-0008` runtime design (`OutputProfile`, `ResultBuilder`, `RuntimeValue` RTF isolation) + 16-test Step 3.2 TDD acceptance matrix (`runtime_step3_2.rs`), plus side-by-side Chrome/Edge MV3 toggle extension shell (`extensions/chromium/`) | **Done** (PR #24 `158586c`, PR #25 `54fad92`, PR #26) |
| **Step 3.2 (Runtime)** | Human-authored `jits-xslt-core` runtime: `OutputProfile` merging, `transform_to_bytes`, `ResultBuilder` (`result.rs`), template dispatch & core instructions (`eval.rs`), bounded XML/HTML/Text serializers (`serialize.rs`) turning all 16 acceptance tests green | **In Progress** |
| **Step 3.3** | `xsl:sort`, `xsl:key` + `key()`, `xsl:number`, `xsl:decimal-format` + `format-number()`, whitespace stripping, `xsl:attribute-set`; side-by-side: wire `jits-xslt-wasm` into `extensions/chromium/` | Next |
| **Step 3.4 (Gate 3)** | `document()`, `generate-id()`, `unparsed-entity-uri()`, OASIS/W3C XSLT 1.0 suite (≥ 80% gate), `libxslt` differential parity, `jits-xslt-cli`, `transform` fuzz target; side-by-side: `<?xml-stylesheet?>` interception in extension | Planned |
| **Post-Phase 3 Wedge** | Free `jits-xslt scan` static security CLI + GitHub Action (SARIF output) built directly on the Step 3.1 compiled IR | Planned |
| **Phase 4 (Gate 4)** | Production drop-in WASM `XSLTProcessor` polyfill (`jits-xslt-wasm`), Chrome Web Store & Edge Add-ons launch of the toggle extension (enterprise-deployable via `ExtensionInstallForcelist`), size/speed benchmarks vs. `libxslt`-WASM, Week 12 public launch | Planned |
| **Phase 5 (v1)** | PyO3 Python bindings, `libxslt`-subset C API, ≥ 95% applicable conformance, Week 16 v1 release | Planned |

## Practical Ecosystem & Sustainability Sequence

The core engine (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) remains **100% open source (`MIT OR Apache-2.0`)** and human-authored (preserving NLnet / NGI Zero eligibility). Ecosystem and commercial offerings layer cleanly around the finished core:

1. **Now → Week 12 (Finish the Core, Polyfill & Browser Toggle Extension)**: Complete Phase 3 (XSLT 1.0 Core), Phase 4 (`jits-xslt-wasm` polyfill + Chrome/Edge on/off toggle extension for legacy XML portals and managed enterprise fleets), continuous fuzzing proof, benchmarks, and the NLnet / NGI Zero grant track.
2. **Post-Phase 3 (Self-Hosted DevOps Wedge)**: Ship a free `jits-xslt scan` CLI and GitHub Action (SARIF output for GitHub Code Scanning) powered by Step 3.1's compiled IR—flagging `document()`, external `xsl:include`/`import`, extension functions, and XPath/recursion complexity inside users' own CI/VPCs (no cloud XML upload required).
3. **Week 12+ (Launch, Consulting & Self-Hosted Compliance)**: Pair v1 launch, live conformance dashboard, fuzzing results, and benchmarks with **Legacy XSLT Security Audit & `libxslt` Migration** services via [JustIn Time Software Solutions](https://justintimesoftware.solutions), adding paid self-hosted compliance/audit reports (SOC 2 / ISO 27001 / PCI-DSS evidence) and SLA support as enterprise demand validates them.

## Definition of Done (v1)

- ≥ 95% applicable XSLT 1.0 + XPath 1.0 conformance tests passing.
- Zero `unsafe` blocks in core crates + continuous fuzzing.
- Competitive or faster execution speed and smaller compressed WASM bundle than Google's `libxslt`-WASM polyfill.
- Differential parity with `libxslt` across the 20-pair real-world corpus.
