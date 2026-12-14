# XPath 1.0 Engine (`jits-xslt-xpath`)

`jits-xslt-xpath` implements the full W3C XPath 1.0 specification (lexer, parser, evaluator, all 13 axes, and all 27 core functions) with strict resource accounting.

## Pipeline

1. **Lexer (`lexer.rs`)**: Applies XPath 1.0 §3.7 disambiguation rules to distinguish operators (`*`, `and`, `or`, `div`, `mod`) from names, and axis specifiers, node-type tests, function names, and name tests.
2. **Parser (`parser.rs`, `ast.rs`)**: Recursive-descent parser (one function per precedence level) that expands all §2.5 abbreviations (`@x` → `attribute::x`, `//` → `/descendant-or-self::node()/`, `.` → `self::node()`, `..` → `parent::node()`). Bounded by `XPathLimits` (64 KiB input, 128 nesting depth).
3. **Evaluator (`eval.rs`, `axes.rs`, `value.rs`, `context.rs`)**:
   - All **13 XPath 1.0 axes** (forward and reverse, with reverse-axis proximity positions for predicates via `Axis::is_reverse`).
   - All **4 value types**: `Value::NodeSet(Vec<NodeRef>)`, `Value::Boolean(bool)`, `Value::Number(f64)`, `Value::String(String)`.
   - All operators: union (`|`), boolean `or`/`and` with short-circuiting, all 4×4 equality/relational combinations (including existential node-set comparisons), and IEEE-754 arithmetic (`+`, `-`, `*`, `div`, `mod`, unary `-`).
   - Plug-in resolvers on `Context`: `NamespaceResolver`, `VariableResolver`, and `FunctionResolver`.

## Core 27 Functions (`functions/`)

Every `Context::new` and `Context::with_documents` starts with stateless `CoreFunctions` (`&CORE_FUNCTIONS`) as its default `FunctionResolver`. Future XSLT function resolvers can handle XSLT-specific functions (`key()`, `current()`, `document()`, `format-number()`, etc.) and delegate unknown names to `CoreFunctions::find`.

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

## Verification & Differential Notes vs. `libxml2`

- **Workspace tests (`main` @ `bec95d7`)**: 204 passing tests + 6 doctests (including 21 integration test groups in `tests/functions.rs` and corpus evaluation in `tests/eval.rs`).
- **Real-world corpus (`tests/eval.rs`)**: 20 stylesheets, 78 expressions, 641 evaluations, 153 nodes selected, 53 non-node-set results (24 strings, 25 numbers, 4 booleans), with only 10 expressions deferred to XSLT (`format-number()`, 2× `key()`, and 7 variables in `15-recursive-string-replace`).
- **Differential testing against `libxml2` 2.14.6 (`lxml` 6.1.3)**:
  - 68 pure-XPath corpus expressions (526 evaluations): **100% match**.
  - 23,000 randomized expressions × 16 context nodes (368,000 evaluations): all 27 differences traced to **2 confirmed `libxml2` spec bugs**:
    1. `id()` drops the first ID token when the argument has leading whitespace.
    2. `lang()` returns `false` on namespace nodes instead of checking the parent element's `ancestor-or-self::*`.
  - Additional known `libxml2` divergences tracked for Gate 2: `number('1e2')` (XPath 1.0 forbids scientific notation → `NaN`), edge-case float-to-string formatting, and implementation-defined namespace-axis ordering.
