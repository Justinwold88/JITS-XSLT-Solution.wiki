# JITS-XSLT-Solution

**JITS-XSLT-Solution** (*Justin Time Software XSLT Solution*) is a memory-safe, zero-C **XSLT 1.0 + XPath 1.0** engine written in pure Rust.

- **Repository:** [Justinwold88/JITS-XSLT-Solution](https://github.com/Justinwold88/JITS-XSLT-Solution)
- **Live Conformance Dashboard:** [justinwold88.github.io/JITS-XSLT-Solution](https://justinwold88.github.io/JITS-XSLT-Solution/)
- **License:** Dual-licensed `MIT OR Apache-2.0`
- **Core Safety Guarantee:** `#![forbid(unsafe_code)]` across all core crates, CLI, and conformance harness

## Why This Project Exists

Legacy XSLT 1.0 deployments rely heavily on `libxslt` and `libxml2` (C libraries with decades of memory-safety CVEs, XXE/entity-expansion footguns, and heavy C-to-WASM compilation overhead). JITS-XSLT-Solution replaces that stack with:

1. **Pure-Rust core crates** (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) with zero `unsafe` blocks and bounded resource limits by default.
2. **Drop-in WASM `XSLTProcessor` polyfill** (`jits-xslt-wasm`) targeting smaller compressed size and competitive speed versus C-compiled-to-WASM polyfills.
3. **`xsltproc`-style CLI** (`jits-xslt-cli` / binary `jits-xslt`) for native workflows and differential testing.
4. **Future language bindings** (Phase 5): PyO3 Python package and a `libxslt`-subset C API.

## Current Snapshot (Gate 2 Complete — `main` @ `7cb005b`)

| Metric | Current State |
|---|---|
| Active Milestone | **Gate 1 & Gate 2 Complete** (PRs #1–#19 merged, PR #20 docs sign-off) — entering **Phase 3 (XSLT 1.0 Core)** |
| XPath 1.0 Conformance Suite | **437 / 437 passing (100.0%)** across all 5 W3C XPath 1.0 sections (90% per-section CI gate enforced) |
| `libxml2` Differential Parity | **988 / 988 corpus evaluations match**; 10 spec-cited `libxml2` divergences (22 suite cases), **0 unexplained, 0 stale** |
| Core `unsafe` Blocks | **0** (verified in CI by `scripts/check_safety.py`) |
| External Workspace Crates | **2** (`xml` v1.4.0 for XML parsing; `wasm-bindgen` v0.2 for WASM only) |
| Fuzz Targets | `parse_xml`, `parse_xpath`, `eval_xpath` (0 crashes across 1M+ runs each) |
| CI Pipeline | **11 / 11 checks green** (fmt, clippy, tests, wasm32, security, conformance gate, `libxml2` diff, smoke, conventional PR) |

## Wiki Directory

- **[[Architecture & Crates|Architecture-and-Crates]]** — Workspace layout, arena DOM, multi-document `NodeRef`/`DocumentStore`, conformance runner crate, and ADR index.
- **[[XPath 1.0 Engine|XPath-1.0-Engine]]** — Lexer, parser, 13-axis evaluator, all 27 core functions, Gate 2 conformance results, and `libxml2` differential verification.
- **[[Security & Fuzzing|Security-and-Fuzzing]]** — Adversarial XML suite, resource budgets, `#![forbid(unsafe_code)]`, hash-pinned CI tooling, and nightly fuzzing.
- **[[Roadmap & Progress|Roadmap-and-Progress]]** — 16-week schedule, Gate 1–4 criteria, and merged PR history through Gate 2.
- **[[Engineering Standards & Workflow|Engineering-Standards-and-Workflow]]** — 10 mandatory repo standards, NLnet / NGI Zero authorship rules, and local dev commands.
