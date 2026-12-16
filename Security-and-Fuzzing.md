# Security, Limits & Fuzzing

Security is a first-class design requirement of JITS-XSLT-Solution, targeting drop-in safety against untrusted XML and stylesheets.

## Memory Safety & Supply-Chain Hygiene

- **`#![forbid(unsafe_code)]`**: Enforced in `jits-xslt-tree`, `jits-xslt-xpath`, `jits-xslt-core`, `jits-xslt-cli`, and `jits-xslt-conformance`, and verified on every PR by `scripts/check_safety.py`.
- **Minimal dependencies**: Only `xml` v1.4.0 (pure Rust, MIT) in core crates and `wasm-bindgen` v0.2 in `jits-xslt-wasm`.
- **Hash-pinned Python CI tooling**: Differential testing installs `lxml==6.1.3` from `scripts/requirements-xpath-diff.txt` pinned with 175 SHA-256 wheel hashes.
- **CI security checks**: `cargo-deny` (licenses, advisories, bans), `cargo-audit`, and Socket Security run on every pull request.

## Built-In Resource Limits

### XML Parser (`ParserLimits`)
- Strict XML 1.0 well-formedness via `xml` v1.4.0.
- External entities (XXE `SYSTEM` and `PUBLIC`) rejected by default.
- Bounded internal DTD entity expansion (`max_entity_expansion_depth = 10`, clamped at 254, plus 5× / 1 MiB text amplification budget).
- Bounded element nesting depth.

### XPath Parser (`XPathLimits::secure_defaults()`)
- `max_input_bytes`: **64 KiB** (checked before scanning).
- `max_depth`: **128** nesting levels.

### XPath Evaluator (`EvalLimits::secure_defaults()`)
- `max_steps`: **100,000,000** steps per evaluation.
- `max_node_set_size`: **10,000,000** nodes per node-set (matching `libxml2`'s `XPATH_MAX_NODESET_LENGTH`), enforced on both axis traversal and function-returned node-sets.
- `max_depth`: **1,000** evaluation nesting levels (verified against 1 MiB stack probes).
- **Text step accounting (`Context::charge_text`)**: Charges 1 step per 8 bytes of text copied or created (`string_value`, string literals, variable strings, `concat()`, and core string functions), capping total text allocation per evaluation at ~800 MB.

### XSLT Engine (`EngineConfig::secure_defaults()`)
- `allow_external_resources`: **`false` by default** — blocks `xsl:include`, `xsl:import`, and `document()` external fetches unless explicitly opted in (`--allow-external-resources` in CLI or a custom `ResourceLoader`).
- Bounded template recursion depth, output byte budget (`--max-output-bytes`), and per-transform `OnceCell` document caching (`TransformDocuments`).

## Adversarial XML Security Suite (`tests/security/xml/`)

12 hostile XML fixtures tested automatically in `security_suite.rs`:

1. `01-xxe-system.xml` — External entity via `SYSTEM`
2. `02-xxe-public.xml` — External entity via `PUBLIC`
3. `03-billion-laughs.xml` — Exponential entity expansion bomb
4. `04-quadratic-blowup.xml` — Quadratic entity expansion bomb
5. `05-deep-nesting.xml` — Deep element nesting DoS
6. `06-duplicate-attr.xml` — Duplicate attributes on an element
7. `07-duplicate-ns-attr.xml` — Duplicate namespace-resolved attributes
8. `08-illegal-comment-dash.xml` — Illegal `--` inside XML comment
9. `09-illegal-null-char-ref.xml` — Illegal `&#0;` null character reference
10. `10-unbound-prefix.xml` — Unbound namespace prefix
11. `11-multi-root.xml` — Multiple root elements
12. `12-invalid-xml-ns-rebind.xml` — Invalid rebinding of reserved `xml:` namespace

## Static XML/XSLT Security Scanner (`jits-xslt scan`, PR #44)

A self-hosted `jits-xslt scan` CLI subcommand and composite GitHub Action (`.github/actions/jits-xslt-scan/action.yml`) emitting human-readable text or **SARIF 2.1.0** for GitHub Code Scanning, covering 6 CWE-mapped rules (`JITS-SEC-001` through `JITS-SEC-006`: XXE, entity expansion bombs, external XSLT fetches, `disable-output-escaping` XSS, legacy script/file-write extensions, and strict `XmlRsParser` structure errors) with `--fail-on` severity gating.

## Continuous Fuzzing (`fuzz/` & `.github/workflows/fuzz-nightly.yml`)

| Fuzz Target | What It Tests | Status |
|---|---|---|
| `parse_xml` | Arbitrary byte streams into `XmlRsParser::with_secure_defaults()` | Active nightly, 0 crashes |
| `parse_xpath` | Arbitrary UTF-8 strings into `jits_xslt_xpath::parse()` | Active nightly, 0 crashes |
| `eval_xpath` | Arbitrary XML + XPath pairs under bounded `EvalLimits`; asserts strictly sorted, deduplicated node-set invariants | Active nightly, 0 crashes (1,002,012+ inputs verified) |
| `transform_xslt` | Arbitrary XSLT + XML pairs through `Stylesheet::compile` and `transform_to_bytes_with_options` under bounded `EngineConfig` | Active nightly, 0 crashes (1,350,000+ inputs verified) |


## OSS-Fuzz Onboarding (`fuzz/oss-fuzz/`)

Google OSS-Fuzz integration files (`project.yaml`, `Dockerfile`, `build.sh`) live in `fuzz/oss-fuzz/`, building all 5 libFuzzer targets (`parse_xml`, `parse_xpath`, `eval_xpath`, `compile_xslt`, `transform_xslt`) with AddressSanitizer and zipped seed corpora from `corpus/` and `tests/security/xml/`.
