# Roadmap & Progress

Target schedule: **~16 weeks** (~40 hrs/week), with public launch at **Week 12**, **v1 at Week 16**, and maintenance handoff at Month 5.

## Milestones & Gates

| Phase / Gate | Scope | Status |
|---|---|---|
| **Gate 1 (Phase 1)** | Public repo, protected `main`, 5-crate workspace, governance, ADRs, CI + live GitHub Pages dashboard, 20-pair real-world corpus, 12 hostile XML fixtures, nightly fuzzing | **Done** (PRs #1–#4) |
| **Step 2.1** | Arena node model (`jits-xslt-tree`) | **Done** (PR #6, `4ec1bb7`) |
| **Step 2.2** | Hardened `xml` v1.4.0 parser, DTD metadata, security suite, `parse_xml` fuzz target | **Done** (PR #7, `1bc5c8e`) |
| **Step 2.3** | XPath 1.0 lexer & recursive-descent parser, `parse_xpath` fuzz target | **Done** (PR #8, `9b9edaa`) |
| **Step 2.4** | XPath 1.0 evaluator, 13 axes, predicates, operators, limits | **Done** (PR #9, `f3bfe7f`) |
| **Multi-Doc Prep & Housekeeping** | `DocId`, `NodeRef`, `DocumentStore`, `DocumentPool`, ADR-0006, `eval_xpath` fuzz target, CI action bumps | **Done** (PRs #10–#16, `0e9e360`) |
| **Step 2.5** | All 27 XPath 1.0 core functions, `CoreFunctions` default resolver, `charge_text` limits, 21 integration test suites | **Done** (PR #17, `bec95d7`) |
| **Step 2.6 (Gate 2)** | XPath 1.0 conformance suite (≥ 90% pass target), `libxml2` differential check with documented bug allowlist, live dashboard integration | **Next** |
| **Phase 3 (Gate 3)** | XSLT 1.0 core engine (`jits-xslt-core`): stylesheet compilation, pattern matching, template dispatch, `document()`, variables/params, keys, sorting, serialization | Planned |
| **Phase 4 (Gate 4)** | Drop-in WASM `XSLTProcessor` polyfill (`jits-xslt-wasm`), size/speed benchmarks vs. libxslt-WASM, Week 12 public launch | Planned |
| **Phase 5 (v1)** | PyO3 Python bindings, `libxslt`-subset C API, ≥ 95% applicable conformance, Week 16 v1 release | Planned |

## Definition of Done (v1)

- ≥ 95% applicable XSLT 1.0 + XPath 1.0 conformance tests passing.
- Zero `unsafe` blocks in core crates + continuous fuzzing.
- Competitive or faster execution speed and smaller compressed WASM bundle than Google's `libxslt`-WASM polyfill.
- Differential parity with `libxslt` across the 20-pair real-world corpus.
