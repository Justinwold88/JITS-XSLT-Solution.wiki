# XPath 1.0 Engine (`jits-xslt-xpath`)

`jits-xslt-xpath` implements the full W3C XPath 1.0 specification (lexer, parser, evaluator, all 13 axes, and all 27 core functions) with strict resource accounting and **100% conformance** on the 437-case Gate 2 suite.

## Pipeline

1. **Lexer (`lexer.rs`)**: Applies XPath 1.0 §3.7 disambiguation rules to distinguish operators (`*`, `and`, `or`, `div`, `mod`) from names, and axis specifiers, node-type tests, function names, and name tests.
2. **Parser (`parser.rs`, `ast.rs`)**: Recursive-descent parser (one function per precedence level) that expands all §2.5 abbreviations (`@x` → `attribute::x`, `//` → `/descendant-or-self::node()/`, `.` → `self::node()`, `..` → `parent::node()`). Bounded by `XPathLimits` (64 KiB input, 128 nesting depth).
3. **Evaluator (`eval.rs`, `axes.rs`, `value.rs`, `context.rs`)**:
   - All **13 XPath 1.0 axes** (forward and reverse, with reverse-axis proximity positions for predicates via `Axis::is_reverse`).
   - All **4 value types**: `Value::NodeSet(Vec<NodeRef>)`, `Value::Boolean(bool)`, `Value::Number(f64)`, `Value::String(String)`.
   - All **15 operators**: union (`|`), boolean `or`/`and` with short-circuiting, all 4×4 equality/relational combinations (including existential node-set comparisons), and IEEE-754 arithmetic (`+`, `-`, `*`, `div`, `mod`, unary `-`).
   - Plug-in resolvers on `Context`: `NamespaceResolver`, `VariableResolver`, and `FunctionResolver`.

## Core 27 Functions (`functions/`)

Every `Context::new` and `Context::with_documents` starts with stateless `CoreFunctions` (`&CORE_FUNCTIONS`) as its default `FunctionResolver`. Phase 3 XSLT function resolvers handle XSLT-specific functions (`key()`, `current()`, `document()`, `format-number()`, etc.) and delegate unknown names to `CoreFunctions::find`.

| Module | Functions Implemented |
|---|---|
| `node_set.rs` (§4.1) | `last`, `position`, `count`, `id`, `local-name`, `namespace-uri`, `name` |
| `string.rs` (§4.2) | `string`, `concat`, `starts-with`, `contains`, `substring-before`, `substring-after`, `substring`, `string-length`, `normalize-space`, `translate` |
| `boolean.rs` (§4.3) | `boolean`, `not`, `true`, `false`, `lang` |
| `number.rs` (§4.4) | `number`, `sum`, `floor`, `ceiling`, `round` |

### Notable Spec Edge Cases Handled
- **`round(n)`**: Rounds halves toward `+∞` while preserving `-0.0` for `[-0.5, -0.0]` and avoiding `floor(n + 0.5)` IEEE-754 precision bugs at `0.49999999999999994` and `>= 2^52`.
- **`substring()` & `string-length()`**: 1-based Unicode scalar (`char`) positions using the spec's IEEE-754 interval `p >= round(start)` and `p < round(start) + round(len)`.
- **`translate()`**: Uses `HashMap<char, Option<char>>` for linear-time mapping (first occurrence wins; extra characters deleted).
- **`normalize-space()` & `id()`**: Matches XML whitespace only (`' '`, `'\t'`, `'\r'`, `'\n'`), preserving U+00A0 NBSP. `id()` deduplicates via `BTreeSet<NodeId>` in the context node's document and enforces `max_node_set_size`.
- **`lang()`**: Walks `ancestor-or-self::*` in `ctx.document()` for `xml:lang`, performing ASCII case-insensitive exact or `'-'` subtag prefix matching.

## Gate 2 Conformance & `libxml2` Differential Verification

### Declarative W3C XPath 1.0 Suite (`tests/conformance/xpath/` & `crates/jits-xslt-conformance`)
- **437 / 437 cases passing (100.0%)** across all **5 W3C XPath 1.0 sections**, exceeding the ≥ 90% per-section Gate 2 requirement (enforced in CI on every PR):
  - **13 / 13 axes**
  - **8 / 8 node tests**
  - **4 / 4 abbreviations**
  - **15 / 15 operators**
  - **27 / 27 core functions**
- Published live on the [GitHub Pages Conformance Dashboard](https://justinwold88.github.io/JITS-XSLT-Solution/) via `.github/workflows/conformance.yml`.

### Differential Harness vs. `libxml2` 2.14.6 (`scripts/diff_xpath_libxml2.py`)
- Runs via `jits-xslt-conformance --queries` against hash-pinned `lxml==6.1.3` / `libxml2 2.14.6` (`scripts/requirements-xpath-diff.txt`, 175 wheel hashes) on every PR in CI.
- **Real-world corpus (20 stylesheets):** **988 / 988 evaluations match** `libxml2`.
- **Conformance suite differential:** **10 spec-cited entries (22 cases)** tracked in `known_libxml2_divergences.json` (including `libxml2`'s `id()` leading-whitespace bug, `lang()` returning `false` on namespace nodes, `number('1e2')` scientific notation acceptance, float-to-string edge cases, and implementation-defined namespace-axis order) — **0 unexplained divergences, 0 stale entries**.
