# JITS-XSLT-Solution

**JITS-XSLT-Solution** (*Justin Time Software XSLT Solution*) is a memory-safe, zero-C **XSLT 1.0 + XPath 1.0** engine written in pure Rust.

- **Repository:** [Justinwold88/JITS-XSLT-Solution](https://github.com/Justinwold88/JITS-XSLT-Solution)
- **Live Conformance Dashboard:** [justinwold88.github.io/JITS-XSLT-Solution](https://justinwold88.github.io/JITS-XSLT-Solution/)
- **Live WASM Playground:** [justinwold88.github.io/JITS-XSLT-Solution/playground.html](https://justinwold88.github.io/JITS-XSLT-Solution/playground.html)
- **License:** Dual-licensed `MIT OR Apache-2.0`
- **Core Safety Guarantee:** `#![forbid(unsafe_code)]` across all 4 core crates (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`, `jits-xslt-cli`)

## Why This Project Exists

Legacy XSLT 1.0 deployments rely heavily on `libxslt` and `libxml2` (C libraries with decades of memory-safety CVEs, XXE/entity-expansion footguns, and heavy C-to-WASM compilation overhead). JITS-XSLT-Solution replaces that stack with:

1. **Pure-Rust core crates** (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) with zero `unsafe` blocks and bounded resource limits by default.
2. **WASM browser engine, npm `XSLTProcessor` polyfill, MV3 extension & live playground** (`jits-xslt-wasm`, `packages/jits-xslt-polyfill/`, `extensions/chromium/`) — **222.5 KiB gzip-9**.
3. **`xsltproc`-style CLI & static security scanner** (`jits-xslt-cli` / binary `jits-xslt`, `jits-xslt scan` SARIF 2.1.0 + GitHub Action).
4. **Native language bindings**: PyO3 `0.30` Python package (`crates/jits-xslt-py`) and C11 FFI wrapper (`crates/jits-xslt-c`, `include/jits_xslt.h`).

## Current Snapshot (Phase 5 — `95.49%` Conformance, `main` @ `7f61a73`)

| Metric | Current State |
|---|---|
| Active Milestone | **Gates 1–4 + Phase 5 Bindings & 95%+ Conformance Complete** (PRs #1–#72 merged) — **OSS-Fuzz & v1.0.0 release packaging** |
| W3C XSLT 1.0 Conformance | **1,777 / 1,861 passing (`95.49%`)** across applicable tests (**`96.05%`** excluding 11 intentional security-policy DTD/XXE refusals) |
| `libxslt` Differential Parity | **20 / 20 (`100.0%`)** canonical parity (`3` exact, `17` canonical) |
| Native Speed vs. `xsltproc` | **2.2× faster** (`28.56 ms` vs. `62.93 ms` total median across 20 corpus pairs) |
| WASM Footprint | **514.1 KiB raw / 222.5 KiB gzip-9** (`[profile.wasm-release]` + `wasm-opt -Oz`) |
| XPath 1.0 Conformance Suite | **437 / 437 passing (`100.0%`)** across all 5 W3C XPath 1.0 sections; **988 / 988** `libxml2` corpus parity |
| Language Bindings | **Python (`jits-xslt-py`, PyO3 0.30)** & **C11 FFI (`jits-xslt-c`, `include/jits_xslt.h`)** verified in CI |
| Core `unsafe` Blocks | **0** (verified in CI by `scripts/check_safety.py`) |
| Fuzz Targets | **5** nightly `cargo-fuzz` targets (`parse_xml`, `parse_xpath`, `eval_xpath`, `compile_xslt`, `transform_xslt`) + OSS-Fuzz kit (`fuzz/oss-fuzz/`) |
| CI Pipeline | All 13 required checks green (fmt, clippy, tests, doctests, wasm32, Python, C API, security, conformance gates, `libxml2`/`libxslt` diff, dashboard deploy) |

## Wiki Directory

- **[[Architecture & Crates|Architecture-and-Crates]]** — Workspace layout, arena DOM, multi-document `NodeRef`/`DocumentStore`, Python & C bindings, browser extension, and ADR index (ADR-0001–ADR-0012).
- **[[XSLT 1.0 Engine|XSLT-1.0-Engine]]** — Compiled IR, runtime, serializers, sorting/keys/numbering, `document()`, Phase 5 `95.49%` conformance breakdown, `libxslt` parity, and MV3 WASM extension.
- **[[XPath 1.0 Engine|XPath-1.0-Engine]]** — Lexer, parser, 13-axis evaluator, all 27 core functions, Gate 2 conformance results, and `libxml2` differential verification.
- **[[Security & Fuzzing|Security-and-Fuzzing]]** — Adversarial XML suite, resource budgets, `#![forbid(unsafe_code)]`, 5 nightly fuzz targets, OSS-Fuzz onboarding, and static scanning.
- **[[Roadmap & Progress|Roadmap-and-Progress]]** — 16-week schedule, Gate 1–5 criteria, and merged PR history through PR #72.
