# JITS-XSLT-Solution

**JITS-XSLT-Solution** (*Justin Time Software XSLT Solution*) is a memory-safe, zero-C **XSLT 1.0 + XPath 1.0** engine written in pure Rust.

- **Repository:** [Justinwold88/JITS-XSLT-Solution](https://github.com/Justinwold88/JITS-XSLT-Solution)
- **Live Conformance Dashboard:** [justinwold88.github.io/JITS-XSLT-Solution](https://justinwold88.github.io/JITS-XSLT-Solution/)
- **License:** Dual-licensed `MIT OR Apache-2.0`
- **Core Safety Guarantee:** `#![forbid(unsafe_code)]` across all core crates, CLI, and conformance harness

## Why This Project Exists

Legacy XSLT 1.0 deployments rely heavily on `libxslt` and `libxml2` (C libraries with decades of memory-safety CVEs, XXE/entity-expansion footguns, and heavy C-to-WASM compilation overhead). JITS-XSLT-Solution replaces that stack with:

1. **Pure-Rust core crates** (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) with zero `unsafe` blocks and bounded resource limits by default.
2. **WASM browser engine & Chrome/Edge MV3 toggle extension** (`jits-xslt-wasm`, `extensions/chromium/`) replacing browser XSLT without C code.
3. **`xsltproc`-style CLI** (`jits-xslt-cli` / binary `jits-xslt`) for native workflows, differential testing, and static XML/XSLT security scanning.
4. **Future language bindings** (Phase 5): PyO3 Python package and a `libxslt`-subset C API.

## Current Snapshot (Gate 3 Complete — `main` @ `759cbb8`)

| Metric | Current State |
|---|---|
| Active Milestone | **Gates 1, 2 & 3 Complete** (PRs #1–#43 merged) — entering **Phase 4 (WASM Polyfill & Public Launch)** |
| W3C XSLT 1.0 Conformance | **1,680 / 2,026 passing (82.92%)** across applicable tests (≥ 80% Gate 3 threshold passed by +59 tests) |
| `libxslt` Differential Parity | **19 / 20 (95.0%)** canonical parity in CI (`3` exact, `16` canonical; `20 / 20` exit 0) |
| XPath 1.0 Conformance Suite | **437 / 437 passing (100.0%)** across all 5 W3C XPath 1.0 sections; **988 / 988** `libxml2` corpus parity |
| Workspace Tests | **351 tests + 7 doctests** passing, 0 Clippy warnings |
| Browser Extension | **Chrome / Microsoft Edge MV3 toggle extension** (`extensions/chromium/`) wired to `jits-xslt-wasm`, verified live end-to-end in Microsoft Edge |
| Core `unsafe` Blocks | **0** (verified in CI by `scripts/check_safety.py`) |
| External Workspace Crates | **2** (`xml` v1.4.0 for XML parsing; `wasm-bindgen` v0.2 for WASM only) |
| Fuzz Targets | `parse_xml`, `parse_xpath`, `eval_xpath`, `transform_xslt` (0 crashes across 1M+ runs each) |
| CI Pipeline | All required checks green (fmt, clippy, tests, doctests, wasm32, security, conformance gates, `libxml2`/`libxslt` diff, dashboard deploy) |

## Wiki Directory

- **[[Architecture & Crates|Architecture-and-Crates]]** — Workspace layout, arena DOM, multi-document `NodeRef`/`DocumentStore`, browser extension, and ADR index (ADR-0001–ADR-0010).
- **[[XSLT 1.0 Engine|XSLT-1.0-Engine]]** — Compiled IR, runtime, serializers, sorting/keys/numbering, `document()`, Gate 3 conformance breakdown, `libxslt` parity, and MV3 WASM extension.
- **[[XPath 1.0 Engine|XPath-1.0-Engine]]** — Lexer, parser, 13-axis evaluator, all 27 core functions, Gate 2 conformance results, and `libxml2` differential verification.
- **[[Security & Fuzzing|Security-and-Fuzzing]]** — Adversarial XML suite, resource budgets, `#![forbid(unsafe_code)]`, hash-pinned CI tooling, nightly fuzzing, and static scanning.
- **[[Roadmap & Progress|Roadmap-and-Progress]]** — 16-week schedule, Gate 1–5 criteria, and merged PR history through Gate 3.
- **[[Engineering Standards & Workflow|Engineering-Standards-and-Workflow]]** — 10 mandatory repo standards, NLnet / NGI Zero authorship rules, and local dev commands.
