# Structural Pattern Analysis: Methodology Reference

Supporting depth for `../SKILL.md`. This file documents AST-based structural
pattern matching and taint-analysis concepts, using the real, independently-
existing `semgrep` engine's rule syntax as the concrete reference: it is
the actual tool this skill integrates with directly (§3 of the main skill),
so its documented syntax and behavior are the ground truth for both
interpreting real output and reasoning by hand when that tool isn't
available.

Per `../SKILL.md` §3, Claude should run the actual `semgrep` CLI/MCP tool
directly when it is available and use that output as the primary source of
truth. This reference file's pattern/taint/severity syntax is the reasoning
model for the fallback path (manual, by-hand structural review used only
when the real engine cannot be invoked: not installed, no shell/MCP access,
disallowed in the environment), and as background for interpreting real
output (e.g. understanding what `mode: taint` or `pattern-sinks` in a rule
actually means when triaging a real finding).

## 1. How the engine works

Source is parsed into a Concrete Syntax Tree via tree-sitter, then
translated into an internal Abstract Syntax Tree (AST). Rule patterns,
written in syntax resembling the target language, are matched structurally
against that AST rather than against raw text, which is what lets a pattern
match regardless of whitespace, line breaks, or (for commutative operators)
argument order. This is the core "structural" idea underlying the whole
technique.

On top of pure structural matching, the engine supports:
- **Dataflow / taint analysis** (`mode: taint`): tracks untrusted data from
  a source to a sink through a function body.
- **A paid, higher tier**: adds interprocedural analysis (dataflow across
  function calls within a file, `--pro-intrafile`) and interfile analysis
  (dataflow across files, `--pro`), plus constant propagation and typed
  metavariables, for a range of common languages (Go, Java, JavaScript/
  TypeScript, Kotlin, Python, C, C++, C#). Free-tier structural/taint
  matching is intraprocedural and single-file; cross-function/cross-file
  taint tracing genuinely requires this paid tier; that's a licensing fact
  worth disclosing plainly when reporting scan coverage (see main skill §3),
  not a reason to avoid mentioning it.

## 2. Core pattern syntax

```yaml
rules:
  - id: python.security.dangerous-eval
    languages: [python]
    message: >-
      Detected use of eval(). eval() can execute arbitrary code and is
      dangerous if the argument is not fully controlled by the developer.
    severity: ERROR
    metadata:
      category: security
      confidence: HIGH
      likelihood: MEDIUM
      impact: HIGH
      cwe: "CWE-95: Improper Neutralization of Directives in Dynamically
            Evaluated Code"
      owasp: "A03:2021 - Injection"
    pattern: eval(...)
```

Key operators:

| Operator | Purpose | Example |
|---|---|---|
| `pattern` | Single structural match | `pattern: eval(...)` |
| `pattern-either` | OR across multiple patterns | matches any of a list of sub-patterns |
| `pattern-not` | Excludes matches from `pattern`/`patterns` | exclude a known-safe call shape |
| `pattern-inside` | Restrict matches to inside a surrounding construct | only match calls inside a `try` block, a specific function, a class |
| `pattern-not-inside` | Exclude matches inside a surrounding construct | exclude matches inside test files' function bodies |
| `patterns` | AND: combine multiple pattern clauses | combine a `pattern` with a `pattern-not` |
| `metavariable-pattern` | Constrain what a captured metavariable can itself match | require `$X` to itself match a sub-pattern |
| `metavariable-regex` | Constrain a metavariable's captured text via regex | require `$KEY` to look like `.*_SECRET.*` |
| `metavariable-comparison` | Numeric/comparison constraint on a metavariable | require `$TIMEOUT` `> 0` |
| `focus-metavariable` | Narrow the reported match span to just one metavariable | highlight only `$USER` inside a larger match |
| `...` (ellipsis) | Zero-or-more wildcard for args/statements/params/fields | `subprocess.run(..., shell=True)` |
| `$...ARGS` | Ellipsis metavariable: captures the wildcarded sequence | reuse the captured argument list in a `fix` |
| `<... X ...>` | Deep expression operator: match `X` anywhere in a nested expression | `if <... $USER.is_admin() ...>:` |
| `$X` | Expression metavariable (uppercase/underscore/digits only) | binds any single expression |
| `$_` | Anonymous metavariable | match presence without needing to reference it later |
| Typed metavariable, e.g. `(Logger $LOGGER)` | Constrain a metavariable to a type (select languages) | `(Logger $LOGGER).log(...)` |

Example combining several operators:

```yaml
rules:
  - id: js.security.admin-check-bypass
    languages: [javascript, typescript]
    severity: ERROR
    metadata:
      category: security
      confidence: MEDIUM
    patterns:
      - pattern-inside: |
          function $HANDLER(...) { ... }
      - pattern: $REQ.body.$FIELD
      - pattern-not-inside: |
          if (<... $USER.isAdmin ...>) { ... }
    message: Request body field used without a preceding admin-check guard.
```

## 3. Taint mode syntax

```yaml
rules:
  - id: python.security.sqli-taint
    languages: [python]
    severity: ERROR
    mode: taint
    metadata:
      category: security
      confidence: HIGH
      likelihood: HIGH
      impact: HIGH
      cwe: "CWE-89: SQL Injection"
    pattern-sources:
      - pattern: request.args.get(...)
      - pattern: request.form.get(...)
      - pattern: request.json.get(...)
    pattern-sanitizers:
      - pattern: sqlalchemy.text($QUERY, ...)
      - pattern: bleach.clean(...)
    pattern-sinks:
      - pattern: $CURSOR.execute(...)
    message: >-
      Data from a request reaches a raw SQL execute() call with no
      sanitizer on the path. Use parameterized queries instead.
```

Taint mode fields:

- `pattern-sources` (required): entry points for untrusted data. Supports
  `exact` (default `false`): whether sub-expressions of a source match also
  count as tainted.
- `pattern-sanitizers` (optional): patterns that, if a tainted value passes
  through them, remove the taint for the rest of the path.
- `pattern-sinks` (optional): dangerous operations to check for tainted
  arguments. Defaults `exact: true`; the match doesn't recurse into
  sub-expressions of the sink call the way sources do.
- `pattern-propagators` (paid tier): custom rules for how taint moves
  through code via `from`/`to` metavariables, useful for e.g. taint
  propagating through a custom wrapper/serialization function.
- Analysis is intraprocedural by default; interprocedural needs
  `--pro-intrafile`; interfile needs `--pro` plus `interfile: true` in rule
  options. Only one taint trace is reported per sink even with multiple taint
  paths (deduplication).

## 4. Autofix syntax

```yaml
rules:
  - id: js.best-practice.loose-equality
    languages: [javascript, typescript]
    severity: WARNING
    metadata:
      category: best-practice
      confidence: HIGH
    pattern: $A == $B
    fix: $A === $B
    message: Use strict equality (===) instead of loose equality (==).
```

`fix` performs metavariable-aware search-and-replace; an empty string
(`fix: ""`) deletes the matched code. `fix-regex` is a regex-based
alternative with `regex` and `replacement` fields for cases a structural fix
can't express.

## 5. Category → pattern-shape reference table

| Category | Example rule intent | Typical structural shape | Typical taint shape |
|---|---|---|---|
| security: injection | SQL/command/template injection | `$CURSOR.execute($QUERY)` where `$QUERY` built by concat/format | source: request/user input → sink: `execute`/`system`/render-unescaped, no sanitizer |
| security: access control | Missing authz on sensitive route | `pattern-inside` handler function, `pattern-not-inside` an auth-check wrapper/decorator | n/a (structural + control-flow presence check) |
| security: secrets | Hardcoded credential | `$KEY = "..."` where `$KEY` matches `metavariable-regex` for secret-like names, value is a string literal of plausible length/entropy | n/a |
| security: crypto | Weak hash/cipher | `hashlib.md5(...)`, `DES.new(..., DES.MODE_ECB)`, `ssl._create_unverified_context()` | n/a |
| security: deserialization | Unsafe deserialization of external data | `pickle.loads($X)`, `yaml.load($X)` without `Loader=yaml.SafeLoader` | source: network/file input → sink: unsafe deserializer |
| security: SSRF/open redirect | Unvalidated URL used for outbound request/redirect | `requests.get($URL)`, `redirect($URL)` | source: request param → sink: outbound call/redirect, no allow-list sanitizer |
| correctness | Resource not released | `$F = open(...)` not inside `with`/no matching `$F.close()` on all paths | n/a |
| correctness | Wrong comparator | `$X is $LITERAL` (Python identity vs equality) | n/a |
| best-practice | Mutable default arg | `def $F(..., $PARAM=[], ...):` | n/a |
| best-practice | Bare except | `except: ...` / `except Exception: pass` | n/a |
| performance | N+1 query in loop | `for $X in $LIST: ... $MODEL.objects.get(...)` | n/a |
| maintainability | Duplicated conditional branches | `pattern-either` across near-identical branch bodies (manual judgment call, harder to express structurally) | n/a |
| portability | Hardcoded OS path | string literal matching `C:\\...` or `/Users/...`/`/home/...` assigned to a path variable | n/a |

## 6. Shared rule registries and OWASP/CWE mapping

- A shared, publicly browsable registry of community- and vendor-authored
  rulesets exists for the real engine (accessible via `p/...` config
  names passed to `semgrep scan --config=`), which is the general concept
  worth knowing: structural rules can be packaged, versioned, and shared
  the same way lint configs are.
- `p/ci`: a curated, higher-signal starting point meant to be safe to run
  as a blocking CI gate with low noise.
- `p/security-audit`: broader, moderate-confidence rules; surfaces more
  true positives but needs more triage bandwidth; recommended as a
  follow-on once `p/ci` noise is tuned out.
- `p/owasp-top-ten`: rules mapped directly to OWASP Top 10 categories
  (injection, broken access control, cryptographic failures, etc.); useful
  for compliance/audit reporting. A large share of its rules require the
  paid tier.
- Rule metadata commonly includes `cwe` and `owasp` fields so findings map
  directly onto those external taxonomies.

## 7. Licensing note (context, not part of the manual-review method)

The free/open-source CLI covers single-file structural and taint matching.
Cross-file (interfile) and cross-function-within-a-file (interprocedural)
dataflow tracing, constant propagation, and typed metavariables require a
paid tier of the tool, gated behind installing an additional binary
component and authenticating. This is the one licensing fact that matters
for this skill's purposes (see main skill §3): when reporting scan coverage,
say plainly whether interfile/interprocedural reach was actually available,
rather than letting a reader assume a free-tier scan checked cross-file
paths it structurally cannot check.

## 8. Severity and confidence: verified detail

- Legacy/common three-level severity: `ERROR`, `WARNING`, `INFO`.
- A newer four-level severity scale (Critical, High, Medium, Low) is also in
  use in some current tooling/platforms built on the same engine; ERROR/
  WARNING/INFO correspond to High/Medium/Low respectively (note: this
  leaves Critical without a direct legacy equivalent; treat Critical as an
  escalation above ERROR reserved for the most exploitable, highest-impact
  findings).
- For rule authors, the assigned severity is generally authoritative for a
  given rule; there's no automatic override.
- For rules in the security category, best practice is to derive severity
  from the combination of `likelihood` × `impact`.
- **Confidence is explicitly a property of the rule/pattern's precision**
  ("how confident the rule writer is that the rule patterns capture the
  vulnerability without generating too many false positive findings"), kept
  distinct from severity (a property of the vulnerability itself).

## 9. Explicit uncertainty notes

- Exact current default rulesets bundled with `p/ci` vs `p/security-audit`
  change over time on the shared registry; this document reflects their
  documented *purpose/positioning* (narrow-and-CI-safe vs.
  broad-and-audit-oriented) as of research time, not a frozen rule list.
  Verify current contents against the tool's own registry before relying on
  specific rule counts.
- The four-level (Critical/High/Medium/Low) vs three-level (ERROR/WARNING/
  INFO) severity scales both appear in current documentation for tooling
  built on this engine; which one a given project/output uses may depend on
  which product surface produced it, and could not be fully disambiguated
  from documentation alone; this skill defaults to the three-level scale
  as it remains the one used in rule YAML (`severity:` field values) across
  the public registry.
- AI-layered triage/autofix-suggestion features are evolving rapidly across
  tools in this space; treat any specific vendor-reported metrics about them
  (e.g. claimed false-positive-reduction percentages) as marketing claims,
  not independently verified figures, and do not repeat them as fact in a
  review.
