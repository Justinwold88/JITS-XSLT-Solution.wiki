# Engineering Standards & Workflow

## 10 Mandatory Repository Standards

1. **Clear README**: What, why, install, usage, demos, tech stack, and contributing.
2. **Automated Code Quality**: Rust (`rustfmt`, `clippy -D warnings`, `#![forbid(unsafe_code)]`), JS/TS (`ESLint` + `Prettier`), Python (`Ruff`).
3. **Protected `main` Branch**: Pull requests required, all CI checks passing, no direct pushes.
4. **Conventional Commits**: Small, meaningful commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`), enforced in CI on PR titles.
5. **PR Discipline**: Clear summary, linked issues, verification output/benchmarks, reviewed before squash merge.
6. **Automated CI/CD**: Workspace tests, formatting, linting, `wasm32` build verification, `cargo-deny`, `cargo-audit`, Socket Security, XPath 1.0 & W3C XSLT 1.0 conformance gates, `libxml2` / `libxslt` differential checks, and harness smoke checks.
7. **Secrets Hygiene**: No secrets in Git; Secret Scanning and Push Protection enabled.
8. **Governance Files**: `README.md`, `LICENSE-MIT`, `LICENSE-APACHE`, `CONTRIBUTING.md`, `.github/CODEOWNERS`, `SECURITY.md`, `.gitignore`.
9. **Regression Test Rule**: Every `fix:` PR must include a failing-before / passing-after regression test.
10. **Architecture Docs & ADRs**: `docs/ARCHITECTURE.md` and `docs/adr/` kept current with design decisions.

## Authorship & Grant Eligibility Policy (NLnet / NGI Zero)

- **Core engine crates** (`jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`) are **human-authored** to maintain eligibility for NLnet / NGI Zero funding (target deadline: March 3, 2027).
- AI assistance is scoped to ideas, architecture reviews, test suites, conformance/differential harnesses, CLI/WASM/extension/scanner tooling, CI workflows, documentation, and wiki/devlog drafts.

## Common Local Verification Commands

```bash
# Format & lint
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# Run all workspace tests & doctests
cargo test --workspace --all-targets
cargo test --workspace --doc

# Run the XPath 1.0 conformance suite (90% per-section gate)
cargo run -p jits-xslt-conformance

# Run differential comparison against xsltproc (20-pair real-world corpus)
python3 scripts/diff_libxslt.py

# Verify WASM target build & rebuild Chrome/Edge MV3 extension bundle
cargo check --target wasm32-unknown-unknown -p jits-xslt-wasm
./scripts/build_extension_wasm.sh

# Verify #![forbid(unsafe_code)] in core crates
python3 scripts/check_safety.py

# Check fuzz crate
cargo check --manifest-path fuzz/Cargo.toml
```
