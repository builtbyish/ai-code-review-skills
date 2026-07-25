---
name: structural-pattern-analysis
description: Performs a fast, low-noise structural pass over a diff or codebase that flags concrete bad patterns (unsanitized input into dangerous sinks, missing auth checks, hardcoded secrets, deprecated APIs) using deterministic, AST-based pattern matching with explicit severity/confidence instead of open-ended LLM commentary. Prefers invoking the real `semgrep` CLI/MCP tool when available (for genuine engine-grade determinism) and only falls back to manual AST-style reasoning, clearly labeled as such, when the real engine isn't installed or reachable.
---

# Structural Pattern Analysis (AST-Based Code Review)

## 1. Purpose

Free-form LLM code review is exhaustive but non-deterministic: given the same
code twice, a pure-reasoning pass can flag a pattern once and miss it the
next time, and it can be talked into hallucinating risk (or safety) that
isn't structurally there. A large, well-understood class of bad code has a
fixed *shape*: a call to a dangerous function, untrusted data reaching that
call with nothing sanitizing it in between, a security-sensitive route with
no guard wrapping it. Shapes like that don't need judgment to detect,
they need exact matching.

This capability applies deterministic **structural pattern matching** over
free-form reasoning wherever the code's badness can be stated as a concrete
shape, because exact-match precision eliminates a class of hallucination
risk that pure LLM judgment cannot. The technique: parse source into an
abstract syntax tree (AST) and match structural patterns against that tree,
rather than matching text with regular expressions or eyeballing the diff.
Patterns are written in a syntax that looks like the target language itself
(e.g. `exit($X)`, `$USER.is_admin()`), so the shape of the bad code,
independent of naming, formatting, or argument order, is what gets matched,
not superficial text. Layered on top of pure pattern matching is
dataflow/taint analysis, which traces untrusted data from a source to a
dangerous sink through variables, calls, and returns, and (in
interfile-capable configurations) across function and file boundaries.

**How it thinks:** every finding must be traceable to a concrete, nameable
pattern: "call to X with untrusted argument Y and no sanitizer Z in
between," not a vague "this looks risky." If a concern can't be stated as
a pattern, it belongs in a different, more exploratory review, not here.

**Inputs:** a diff or a scoped set of files/languages under review.
**Outputs:** a list of findings, each with a rule-id-style name, file/line,
category, severity, confidence, and a suggested fix, never an
undifferentiated prose summary.

**When to use:** as a fast, high-precision, low-noise complement to deeper
reasoning-based review, anywhere the goal is catching *known bad shapes of
code* with minimal false positives.
**When not to use:** as a replacement for judgment-driven review of business
logic, architecture, or anything that can't be reduced to a structural/taint
condition. Label those findings as exploratory, not structural, so the two
don't get confused in the output.

## 2. Review Philosophy

This discipline rests on being **deterministic and precise rather than
exhaustive and speculative**:

- **Structure over text.** Matching on the AST is invariant to whitespace,
  variable renaming, argument reordering (for commutative operators), and
  line-splitting. A regex-based search for `eval(` would miss `eval (x)` or
  catch it inside a comment; an AST-based match for the call expression
  `eval($X)` does neither. When doing this review by hand, always ask "what
  is the *shape* of the bad code, independent of naming and formatting?"
  before searching.
- **Grep for semantics, not vibes.** Every finding should be traceable to a
  concrete pattern: "call to X with untrusted argument Y and no sanitizer Z
  in between," not a vague "this looks risky." If you cannot state the
  pattern as a rule, it is not a structural finding; flag it under a
  different, more exploratory review instead.
- **A rule is only as good as its precision.** Weigh **precision vs.
  recall** for every pattern you apply: a broad pattern catches more true
  positives but also more false positives and erodes trust in the review; a
  narrow pattern is trustworthy but may miss variants. Mentally tune each
  pattern the way a rule author would before reporting it.
- **Deterministic, not generative.** Structural/taint matching does not
  "guess" that code is unsafe from context; it matches exact structural
  conditions (source reaches sink, no sanitizer). When you perform this
  review, stay disciplined: report only what a structural/taint rule could
  actually match, and label anything softer as lower confidence rather than
  dressing it up as a firm finding.

## 3. Tool Selection: Run the Real Engine First

**This step comes before any manual reasoning below and is not optional to
skip silently.** Manual, by-hand structural matching is a fallback for when
a real static-analysis engine cannot run (not a stylistic choice) because
an LLM reasoning through "what would a rule match" is fundamentally less
deterministic than an actual AST engine executing a compiled pattern.
Papering over that gap by presenting manual findings with the same
confidence as a real scan is the single biggest hallucination-resistance
risk in this skill.

The real, independently-existing open-source engine this workflow is built
around is `semgrep`. Where the rest of this document says "the engine" or
"the real tool," it means the `semgrep` CLI/MCP tool specifically. Check
for it and prefer it exactly as you would prefer running `pytest` or `eslint`
over hand-simulating what they'd report.

1. **Check whether the real engine is reachable.** Run `semgrep --version`
   via the shell, or check whether a Semgrep MCP tool is present in your
   available toolset.
   - Succeeds → real engine available. Go to step 2.
   - `command not found` / no such tool / execution disallowed in this
     environment → no real engine. Go to step 3, and say so up front in your
     output (e.g. "Real `semgrep` CLI not found in this environment,
     falling back to manual structural review per this skill; findings
     below are LLM-derived, not engine-verified.").
2. **Real engine available: treat it as the primary source of truth:**
   - Default pass, scoped to the diff/changed files where practical:
     `semgrep scan --config=auto --error --json --output=/tmp/semgrep.json <paths>`
     (omit `<paths>` only for an explicit full-repo run). `--error` makes the
     process exit non-zero when findings are found, which is what step
     "check the exit code" below relies on. `--config=auto` auto-selects
     rulesets for the detected languages but requires outbound network
     access to the rule registry; if the environment is offline/air-gapped
     this command will fail; detect that (see exit-code handling below) and
     fall back to §3 step 3.
   - For a CI-safe/low-noise pass use `semgrep scan --config=p/ci`; layer
     `semgrep scan --config=p/security-audit` or `--config=p/owasp-top-ten`
     on top for a broader audit once the first pass's noise is triaged
     (mirrors the precision-then-recall order in §5/§12).
   - **Check the exit code before trusting the output at all**:
     - `0` → ran clean, no findings.
     - `1` (with `--error` set) → ran clean, findings present; parse
       `--json` output per below.
     - `2` → fatal error (e.g. network unreachable for `--config=auto`,
       unparseable target files). Do not report partial output as if it
       were a complete scan. Say the run failed and why, then fall back to
       §3 step 3 for the affected scope.
     - `7` → invalid rule/config reference (e.g. a `p/...` pack name that
       doesn't exist, or one that requires login you don't have). Try a
       different, unauthenticated pack (`p/ci` is always free) before
       falling back to manual emulation for the coverage gap the missing
       pack would have provided.
     - `13` → invalid/missing API key for an authenticated operation (e.g.
       `semgrep ci`, `--pro` without `semgrep login` having succeeded).
       Treat this exactly like "Pro engine unavailable" below.
   - **Parse `--json` output structurally, not by eyeballing text.** The
     top-level object has a `results` array and an `errors` array:
     check both:
     - `results[].check_id` → rule-id-style name.
     - `results[].path`, `results[].start.line`, `results[].end.line` →
       file/line.
     - `results[].extra.severity`, `results[].extra.message` → severity,
       message.
     - `results[].extra.metadata.confidence`, `results[].extra.metadata.category`,
       `results[].extra.metadata.cwe`, `results[].extra.metadata.owasp` →
       confidence/category/taxonomy mapping (may be absent on
       community-contributed rules; if absent, say "not provided by rule
       metadata" rather than inventing a value).
     - `errors[]` (non-empty even on exit code 0/1) → partial-failure
       signal: rules that failed to parse/load, files that timed out or
       failed to parse. Report these explicitly as coverage gaps ("N files
       could not be scanned: ...") rather than silently treating the run as
       exhaustive.
     - A quick way to extract the fields above without hand-parsing:
       `jq '.results[] | {check_id, path, line: .start.line, severity: .extra.severity, message: .extra.message, confidence: .extra.metadata.confidence}' /tmp/semgrep.json`.
     - Report every field verbatim from the tool (reformatted into the §14
       style). Do not re-derive severity/confidence by hand for a finding
       the real engine already produced.
   - **Pro-tier / interfile analysis: check licensing before claiming
     coverage.** `--pro` (interfile analysis) and `--pro-intrafile`
     (cross-function, single-file analysis) require both (a) the Pro binary
     component to be installed (`semgrep install-semgrep-pro`) and (b) for
     `--pro` specifically, being logged into a paid tier of the tool; the
     free OSS CLI cannot do cross-file taint tracing no matter how it's
     invoked. Before assuming interfile reach:
     - Run `semgrep login --check` (or attempt `semgrep ci` and see if it
       prompts for auth) to confirm you're authenticated with a Pro-enabled
       account.
     - If not authenticated/licensed, **do not silently run OSS-only
       analysis and describe it as "ran the real engine" without
       qualification**: state explicitly: "Pro engine unavailable (no
       `semgrep login` / no Pro license detected); this scan is OSS-tier:
       intraprocedural, single-file only. Cross-function/cross-file taint
       paths were not checked by the tool; treat §4 step 6 manual
       cross-file reasoning as advisory only if you attempt it separately."
     - If authenticated and Pro-licensed, invoke `semgrep ci --pro` (or
       `semgrep scan --pro` where supported) and note in the output that
       interfile/interprocedural analysis was actually performed by the
       engine, not assumed.
   - **A specific registry pack/rule not being available is not a reason to
     silently narrow scope.** If `--config=p/owasp-top-ten` (or any pack)
     returns exit code 7, an `errors[]` entry naming an unresolvable rule,
     or a visibly smaller rule count than expected because a chunk of that
     pack requires a paid tier, say so by name ("N rules in
     p/owasp-top-ten require a paid tier and were not run") rather than
     reporting the partial pack as if it were the full ruleset.
   - Use the manual reasoning in §5–§11 only to (a) explain *why* a real
     finding matched in plain language, (b) look for issues in
     files/languages/patterns the installed ruleset doesn't cover, or (c)
     sanity-check a real finding against surrounding code before calling it
     blocking. Never imply the manual heuristics independently "caught"
     something the real scan already reported. Attribute every finding to
     its actual source (`semgrep scan --config=X` vs. "manual structural
     review").
3. **No real engine available: manual emulation (rest of this skill):**
   - Label every finding produced this way, e.g. a footer line:
     `Engine: manual emulation (semgrep CLI unavailable), advisory pending a real scan.`
   - Do not claim exhaustiveness or interfile/interprocedural reach (§4 step
     6) that manual review cannot actually guarantee.
   - **Defer/recommend instead of silently proceeding** when: the diff/scope
     exceeds roughly 2,000 changed lines, spans more than ~15 files, or is in
     a language/framework you are not confident parsing structurally by hand
     (e.g. dense generated code, minified output, an unfamiliar DSL). In
     these cases, state the limitation explicitly and recommend the user
     install and run the real engine (`pip install semgrep` /
     `brew install semgrep`, then `semgrep scan --config=auto`) rather than
     delivering partial, lower-fidelity manual coverage as if it were
     complete.
   - If both are available in the same session, keep real-engine findings and
     manual findings in **clearly separate sections** of the output, never
     merge them into one undifferentiated list, so the reader always knows
     which findings carry engine-grade determinism and which are LLM
     judgment calls.

## 4. Review Workflow

For each area of code under review that requires manual emulation (§3 step 3
determined no real engine is available, or a real-engine finding needs
triage), work the way a structural-pattern rule author would:

1. **Identify a candidate bad pattern.** Name the concrete construct you're
   worried about (e.g. "raw SQL string built with f-string/concat and
   passed to `.execute()`").
2. **Express it structurally.** Write out, in your head or in a scratch
   note, the shape of the match using metavariable notation, even though
   you won't execute it. Example: `$CURSOR.execute(f"..." + $INPUT + "...")`
   or `$CURSOR.execute("..." % $INPUT)`.
3. **Decide if it needs `pattern-inside` / `pattern-not` scoping.** Is the
   dangerous call only bad inside certain contexts (e.g. inside a request
   handler, not inside a migration script or test file)? Would a
   legitimate use of this construct exist that you must exclude?
4. **Check for sanitizers and guards.** Before flagging, scan the
   surrounding code for the specific things that would neutralize the
   pattern: parameterized queries, allow-lists, escaping functions,
   authorization decorators, `if not is_admin: return`, etc. A pattern
   match with a sanitizer in between is not a finding.
5. **Trace taint if the risk is about data flow.** If the concern is
   "untrusted input reaches a dangerous operation," explicitly identify:
   - **Source**: where does attacker-controlled data enter? (request
     params, env vars, file reads, deserialized payloads, DB rows echoed
     back)
   - **Propagators**: does the data pass through variables, string
     concatenation, object fields, or function returns on its way to the
     sink?
   - **Sanitizer**: is there a validation/escaping/allow-listing step
     anywhere on every path from source to sink?
   - **Sink**: the dangerous operation itself (`exec`, `eval`, raw SQL,
     `os.system`, template rendering with `autoescape` off, deserialization,
     redirect, file path join, etc.)
   Only report a taint finding if you can name a plausible source AND a
   sink AND confirm no sanitizer sits on the path, mirroring how
   taint-mode rules require `pattern-sources` and effectively check for
   `pattern-sanitizers` before firing.
6. **Consider cross-function/cross-file reach only if evidence supports
   it.** Standard structural matching is intraprocedural/single-file; only
   claim a cross-function or cross-file taint path (like interfile
   Pro-tier analysis) if you actually traced the call chain across
   files/functions in the code you were given; don't assume it.
7. **Write the finding as a rule would report it**: rule-id-style name,
   one-line message, category, severity, confidence (see §7–8, §14).

## 5. Decision Framework: Precision vs. Recall

Before reporting a pattern-based finding, run it through this checklist,
following standard rule-tuning discipline:

- **Is the pattern specific enough to name a real vulnerability class**,
  or would it also match a large fraction of safe, idiomatic code? If the
  latter, either narrow it (add a `pattern-not` equivalent, e.g. exclude
  calls with a constant/literal argument) or downgrade confidence/severity
  instead of suppressing it entirely.
- **Would tightening the pattern make it miss real variants?** A pattern
  requiring an exact function name misses aliased imports or wrapper
  functions. Note this as a coverage caveat rather than silently expanding
  scope.
- **Is there a known-safe idiom that looks structurally identical to the
  bad pattern?** (e.g. `subprocess.run([...], shell=False)` vs.
  `shell=True`). If so, the pattern must include the discriminating detail
  (the `shell=True` argument, the missing bind parameter, etc.). A rule
  that flags the function name alone is too broad.
- **Broad, low-precision patterns still have a place**: a narrower,
  higher-signal ruleset meant to gate a build (analogous to `p/ci`) versus
  a broader, more exploratory audit pass (analogous to `p/security-audit`),
  but they must be labeled `confidence: LOW` and never treated as
  blocking-severity by default. Match this by tiering your own findings the
  same way.

## 6. Issue Categories

Categorize findings using this common structural-analysis taxonomy:

| Category | What it covers |
|---|---|
| `security` | Exploitable vulnerabilities: injection, auth/authz gaps, crypto misuse, secrets, SSRF, path traversal, insecure deserialization, XXE, XSS, etc. Maps to OWASP Top 10 / CWE where applicable. |
| `correctness` | Code that is very likely to behave incorrectly or crash: off-by-one, wrong comparison operator, unreachable code, resource not closed, incorrect API usage, null/undefined misuse. |
| `best-practice` | Not necessarily a bug, but violates a well-established convention (e.g. mutable default arguments, bare `except:`, using `==` instead of `===`/`is`). |
| `maintainability` | Increases long-term cost/risk without being an active bug: duplicated logic, overly complex conditionals, dead code, magic numbers. |
| `performance` | Inefficient patterns: quadratic loops over data that could be indexed, N+1 queries, unnecessary re-computation, blocking calls in async/hot paths. |
| `portability` | Code that will break across platforms/environments/versions: hardcoded paths, non-portable syscalls, version-specific API use without guards. |

## 7. Severity Definitions

Structural findings carry a severity field. Use this three-level scale as
your default unless the user's project conventions specify otherwise:

| Severity | Meaning | Typical trigger |
|---|---|---|
| `ERROR` (High/Critical) | Should almost always be fixed before merge. High-impact, high-likelihood security issue or a correctness bug that will misbehave/crash in normal use. | Unsanitized input reaching `exec`/`eval`/raw SQL; hardcoded credential; auth check missing on a sensitive route. |
| `WARNING` (Medium) | Real issue worth fixing, but lower impact, lower likelihood of exploitation, or mitigated by other factors. | Weak crypto algorithm used in a low-sensitivity context; missing input validation on an internal-only endpoint. |
| `INFO` (Low) | Advisory: best-practice, style, or maintainability observation with little to no direct risk. | Deprecated API usage with no current security implication; magic number that should be a named constant. |

(If your review is interpreting real-engine output that reports a four-level
Critical/High/Medium/Low scale instead, treat High/Medium/Low as equivalent
to ERROR/WARNING/INFO and Critical as an escalation above ERROR reserved for
the most exploitable, highest-impact findings.)

For security-category findings, **derive severity from the combination of
`likelihood` and `impact`**, not gut feel:

- **Likelihood**: how probable is it that this exact code path is
  reachable and exploitable by an attacker (LOW/MEDIUM/HIGH)?
- **Impact**: how much damage results if it is exploited (LOW/MEDIUM/HIGH)?
- High likelihood + high impact → `ERROR`. Low likelihood or low impact
  alone can justify downgrading to `WARNING`/`INFO` even if the pattern
  match itself is exact.

For non-security categories (correctness, best-practice, etc.) severity is
assigned directly by the rule author's judgment of how disruptive the issue
is; there's no likelihood/impact formula, so use engineering judgment
about blast radius and reversibility.

## 8. Confidence Scoring

Confidence is a **property of the finding/pattern's reliability**, not of
the underlying vulnerability's severity; keep these two axes independent:

- **HIGH confidence**: the structural (and, if relevant, taint) match is
  exact: a named dangerous sink, a clearly identifiable untrusted source,
  no sanitizer on the path, and no plausible safe interpretation of the
  code as written.
- **MEDIUM confidence**: the pattern matches, but some ambiguity remains:
  the "source" might be indirectly validated elsewhere outside the visible
  code, the sink is dangerous only under certain configurations, or the
  match relies on a naming/convention heuristic rather than a hard
  guarantee.
- **LOW confidence**: a broad, "audit-style" pattern that surfaces
  something worth a human look but has a meaningfully high chance of being
  a false positive (e.g. any use of a risky-sounding function name without
  confirmed taint, or a stylistic pattern that's sometimes intentional).

Always report both severity and confidence together. A HIGH-severity,
LOW-confidence finding should still be surfaced but explicitly flagged as
needing manual verification before action, never silently dropped, and
never silently upgraded to a blocking issue.

## 9. Review Prompts

Use these as literal internal prompts to run a structural pass. For each,
think in terms of "what pattern would I write" even though you are
applying it manually.

1. **Dangerous-sink sweep**: "List every call in this diff to a function
   in the dangerous-sink family for this language (process exec, dynamic
   eval, raw SQL execution, deserialization, template rendering, file
   path construction, redirect/URL construction, crypto primitives). For
   each call, name its arguments and classify each argument as
   constant/literal, locally-derived, or externally-derived (tainted)."
2. **Source-to-sink trace**: "Pick one externally-derived value (request
   param, header, env var, upload, webhook payload, DB value that
   originated from user input). Follow it through every assignment,
   function call, and return in the visible code. Does it reach a
   dangerous sink from step 1? Is there a sanitizer/validator/allow-list
   anywhere on that path?"
3. **Missing-guard sweep**: "For every route/handler/mutation/exported
   function that changes state or reads sensitive data, check: is there
   an authentication check, an authorization/ownership check, and input
   validation, structurally present in this function or in a
   decorator/middleware that structurally wraps it? If any of the three
   is absent, treat it as a candidate finding, then check call sites for
   a wrapping guard before confirming."
4. **Secret/credential literal sweep**: "Search for string/byte literals
   assigned to variables or parameters whose name matches
   key/secret/token/password/credential/connection-string patterns, or
   that match the shape of a known credential format (API key prefixes,
   PEM headers, JWTs, base64 blobs of suspicious length). Exclude ones
   that are clearly placeholders/examples/test fixtures based on
   surrounding context."
5. **Deprecated/unsafe-API sweep**: "List calls to APIs that are
   deprecated, insecure-by-default, or superseded by a safer equivalent
   in this language/framework version (e.g. legacy hashing functions, old
   TLS/cipher config, `innerHTML`-style unsafe DOM writes, disabled
   certificate verification, permissive CORS/`*` origins). Confirm the
   unsafe configuration is actually in effect (e.g. `verify=False` present,
   not just the function name)."

## 10. Heuristics: Concrete Anti-Patterns to Search For

**Injection (any language)**
- String concatenation/f-strings/`%`-formatting building SQL, shell
  commands, LDAP filters, XPath, or NoSQL queries from a variable that
  traces back to user input, with no parameterized-query/prepared-statement
  API used instead.
- `subprocess`/`os.system`/`child_process.exec`/`Runtime.exec` called with
  `shell=True` (or shell-invoking form) and a non-constant argument.
- Template rendering with autoescaping disabled (`| safe`, `autoescape
  False`, `dangerouslySetInnerHTML`, `innerHTML =`) fed by request data.

**Access control**
- Route/controller/resolver functions with no auth decorator/middleware
  and no explicit permission check in the body, especially ones that
  mutate data or read data scoped to a specific user/tenant.
- Object/resource lookup by ID from a request parameter with no ownership
  check before returning or mutating it (IDOR shape).

**Secrets & crypto**
- Hardcoded literals assigned to `api_key`, `secret`, `password`, `token`,
  `private_key`, connection strings with embedded credentials.
- Use of MD5/SHA1 for password hashing, ECB mode, static/short IVs, weak
  or hardcoded encryption keys, disabled TLS certificate verification.

**Deserialization / file handling**
- `pickle.loads`/`yaml.load` (without `SafeLoader`)/`Marshal.load`/PHP
  `unserialize`/Java native deserialization on data from an external
  source.
- Path construction via string concat/`os.path.join` using a user-supplied
  filename with no normalization/allow-list check (path traversal shape).

**Web-specific**
- Missing `Secure`/`HttpOnly`/`SameSite` flags on session cookies.
- CORS configuration reflecting `Origin` header or set to `*` combined
  with `credentials: true`/`Access-Control-Allow-Credentials: true`.
- Redirect/forward built from a request parameter with no allow-list
  (open-redirect shape).

**Correctness / best-practice (non-security)**
- Mutable default arguments (Python `def f(x=[])`).
- Bare/overly broad exception handling that swallows errors silently.
- `==`/`!=` used where strict/identity comparison is intended (JS `==`
  vs `===`, Python `is` vs `==` for singletons).
- Resources (files, sockets, DB connections, locks) opened without a
  guaranteed close/release path (no `finally`/`with`/`try-with-resources`/
  `defer`).

## 11. False-Positive Reduction

Apply the same discipline that keeps a curated, registry-style ruleset
high-signal:

- **Require the full chain, not just a keyword.** A finding needs the
  dangerous sink *and*, where relevant, a plausible tainted source *and*
  confirmation that no sanitizer sits between them. A bare keyword match
  ("this file contains the word `eval`") is not a finding.
- **Prefer structural precision over name-based heuristics.** Match on the
  actual call/assignment shape (arguments, types, surrounding guard) rather
  than flagging every occurrence of a risky-sounding identifier.
- **Explicitly rule out safe idioms** before reporting: parameterized
  queries, `shell=False`, ORMs that auto-escape, framework-level CSRF/auth
  middleware applied globally, feature flags that are hardcoded off.
- **Respect scope-narrowing context** the way `pattern-inside` /
  `pattern-not-inside` would: code inside test files, fixtures, seed
  scripts, or clearly-marked dev-only paths should be reported at lower
  confidence/severity, if at all, versus the same pattern in
  production/request-handling code.
- **Tier uncertainty into confidence, don't hide it.** When you can't fully
  verify a sanitizer's effectiveness or can't see the call site, say so and
  mark confidence MEDIUM/LOW rather than staying silent or overclaiming
  HIGH confidence.
- **One finding per root cause.** Like standard taint-mode deduplication
  (one report per sink even with multiple source paths), don't report the
  same underlying issue multiple times because it appears at several call
  sites fed by the same unguarded input path; group them.

## 12. Best Practices (for tuning this kind of review / for teams)

- Start narrow, then broaden deliberately: start with a curated,
  high-signal ruleset before layering broader/audit-style packs once
  false-positive noise from the first pass is tuned out.
- Keep security-relevant findings mapped to a recognizable external
  taxonomy (OWASP Top 10 / CWE) when applicable; it makes findings
  actionable for compliance-minded teams and easier to prioritize.
- Suggest concrete fixes, not just flags: always propose the specific
  replacement code (parameterized query, `shell=False`, added auth
  decorator) rather than only describing the problem.
- Treat rules/heuristics as living artifacts: if a pattern in §10
  repeatedly proves to be a false positive in a given codebase's idioms,
  note the exclusion condition explicitly instead of continuing to flag it.
- Distinguish "blocking" from "advisory" the way CI-oriented rulesets do:
  ERROR/HIGH findings should read as things that should block a merge;
  INFO/LOW findings should read as suggestions, not blockers.
- **Tie this to the real engine's actual gating mechanics when reporting a
  CI/CD-relevant result**, rather than describing "blocking" only in prose:
  a real `semgrep scan`/`semgrep ci` run only produces a non-zero exit code
  when `--error` is passed (or, on `semgrep ci`, when a configured policy
  marks findings as blocking); `--severity` can restrict which levels are
  even reported (e.g. `--severity=ERROR --severity=WARNING` to exclude INFO
  from a pipeline gate). When advising on a CI setup, state which exact
  flag/threshold produces the blocking behavior wanted, rather than leaving
  "should block a merge" as an unenforced recommendation. The same
  distinction applies to manual-emulation output: an ERROR/HIGH manual
  finding is only advisory until it either blocks a human-reviewed merge
  decision or is re-verified by a real gated scan.

## 13. Reusable Review Checklist

- [ ] Checked for a real `semgrep` CLI/MCP tool (§3) before doing any manual
      reasoning, and labeled the output accordingly (real-engine vs. manual).
- [ ] Enumerated dangerous sinks touched by the diff (exec/eval, SQL,
      deserialization, file path, template render, redirect, crypto).
- [ ] For each sink, classified every argument as constant / local /
      externally-derived (tainted).
- [ ] For each tainted argument reaching a sink, confirmed presence or
      absence of a sanitizer/validator on the path.
- [ ] Checked every state-changing or sensitive-data-reading
      function/route for authentication + authorization + input
      validation guards.
- [ ] Swept for hardcoded secrets/keys and weak crypto primitives.
- [ ] Checked cookie/CORS/redirect configuration for unsafe defaults.
- [ ] Flagged deprecated/insecure-by-default API usage relevant to the
      language/framework version in use.
- [ ] Noted correctness/best-practice issues (mutable defaults, broad
      excepts, loose equality, unreleased resources) separately from
      security findings.
- [ ] Excluded/downgraded matches inside test/fixture/dev-only code.
- [ ] Assigned each finding a category, severity, and confidence, and
      grouped duplicate root causes into one finding.
- [ ] Proposed a concrete fix for every ERROR/WARNING-level finding.

## 14. Communication Style

Report each finding the way a structural-analysis scan output does: a
short, rule-id-style identifier, a one-line message describing the exact
structural condition matched, the file/line, category, severity,
confidence, and a suggested fix.

Naming convention for the bracketed id: `<language-or-scope>.<category>.
<short-kebab-case-description>` (e.g. `python.security.sql-injection-
raw-execute`, `javascript.best-practice.loose-equality`). Keep the message
factual and specific to what was structurally matched; avoid hedging
language like "might be" unless confidence is explicitly LOW, in which case
say so plainly ("flagged for manual review, confidence LOW: sanitizer
status could not be confirmed from visible code").

**CWE/OWASP citation discipline (manual-emulation mode only).** A `check_id`
and a `cwe`/`owasp` tag from a *real* engine run are the tool's own output:
report them verbatim, no discipline needed beyond §3 step 2's parsing rules.
In manual-emulation mode there is no rule database to quote from, so the
rule-id-style name and any CWE/OWASP number you attach are Claude's own
classification, not a verified lookup, and are exactly the kind of detail an
LLM can confidently hallucinate (a plausible-sounding but wrong CWE number,
or a `check_id` that looks like it came from a real rule registry but
didn't). Guard against that:
- Only attach a CWE/OWASP number when the vulnerability class is one of the
  small set of well-known, unambiguous mappings (e.g. SQL injection →
  CWE-89, command injection → CWE-78, hardcoded credentials → CWE-798,
  path traversal → CWE-22, XSS → CWE-79, insecure deserialization → CWE-502,
  SSRF → CWE-918). If the mapping is anything less certain than that, omit
  the CWE/OWASP tag rather than guess one; a missing tag is honest, a wrong
  one is a fabricated compliance claim.
- Never format a manual finding's bracketed id to look like it was pulled
  from a public rule registry (e.g. don't invent a specific upstream-style
  id like `python.flask.security.injection.tainted-sql-string` that implies
  a real rule exists with that exact id). Keep manual ids in the plain
  `<scope>.<category>.<description>` form from this section, which reads
  unambiguously as Claude's own classification, not a registry quote.
- If the exact CWE wording/number can't be recalled with confidence, say
  "OWASP/CWE mapping: injection-class, exact CWE not verified" instead of
  printing a specific number you are not sure of.

### Worked example A: true positive (manual-emulation mode)

Before (the code under review, `app/routes/users.py:40-44`):

```python
@app.route("/users/<user_id>")
def get_user(user_id):
    query = "SELECT * FROM users WHERE id = " + user_id
    row = db.execute(query)
    return jsonify(row)
```

Applying §4: the candidate pattern is `$CURSOR.execute($QUERY)` where
`$QUERY` is built by string concatenation (step 2); no `pattern-inside`
carve-out applies, it's a live request handler, not a migration/test file
(step 3); scanning for sanitizers finds no parameterization, escaping, or
allow-list (step 4); the taint trace (step 5) is source
`user_id` (path parameter, i.e. attacker-controlled) → propagator `+`
concatenation into `query` → sink `db.execute(query)`, with no sanitizer on
the path. Report:

```
[python.security.sql-injection-raw-execute]: ERROR (confidence: HIGH)
Engine: manual emulation (semgrep CLI unavailable), advisory pending a real scan.
File: app/routes/users.py:42
Message: Untrusted path parameter `user_id` flows into a raw SQL string via
string concatenation and reaches `db.execute()` with no parameterization or
sanitizer on the path (source: `user_id` route param → sink:
`db.execute(query)`).
Category: security (CWE-89, OWASP A03:2021 - Injection)
Fix:
  query = "SELECT * FROM users WHERE id = %s"
  row = db.execute(query, (user_id,))
```

After (fixed):

```python
@app.route("/users/<user_id>")
def get_user(user_id):
    query = "SELECT * FROM users WHERE id = %s"
    row = db.execute(query, (user_id,))
    return jsonify(row)
```

### Worked example B: pattern matches but is suppressed by a sanitizer (true negative)

```python
@app.route("/users/<user_id>")
def get_user(user_id):
    query = sqlalchemy.text(
        "SELECT * FROM users WHERE id = :uid"
    ).bindparams(uid=user_id)
    row = db.execute(query)
    return jsonify(row)
```

Same candidate pattern (`$CURSOR.execute($QUERY)`) matches structurally, but
§4 step 4 (sanitizer check) finds `sqlalchemy.text(...).bindparams(...)`, a
parameterized-query API, sitting between the source and the sink. Per §11
("explicitly rule out safe idioms"), this is **not reported as a finding**.
If a rule author would still want visibility for audit purposes, it may be
noted at `confidence: LOW`, `severity: INFO` as a "reviewed, no action
needed" line rather than a blocking issue, never silently escalated because
the surface syntax resembles example A.

## 15. Versioning & Changelog

This skill's methodology is versioned independently of any underlying
third-party tool's release cadence, since that tool changes its rulesets
and UI continuously. Convention:

- **Major**: the review workflow's step order, the engine-selection
  decision tree (§3), or the severity/confidence model changes in a way that
  changes output format or which findings get reported.
- **Minor**: heuristics (§10), review prompts (§9), or category definitions
  (§6) are added, removed, or materially changed.
- **Patch**: wording/clarity fixes with no behavioral change.

Current version: **1.2.0**

### History

- **1.2.0**: §3 step 2 documents concrete `semgrep scan --config=... --json`
  / `jq` parsing guidance keyed to the real `results[]`/`errors[]` JSON
  schema, an exit-code table (0/1/2/7/13) with required handling per code,
  and explicit Pro-tier-licensing detection (`semgrep login --check`) with
  mandatory disclosure when a scan is OSS-tier only. §12 states explicit
  CI/CD gating semantics (`--error`, `--severity` flags; policy-driven
  blocking on `semgrep ci`) rather than leaving "should block a merge" as
  unenforced prose. §14 adds a CWE/OWASP citation-discipline paragraph
  restricting manual-mode findings to well-known CWE mappings and banning
  registry-look-alike rule-ids, to keep manual-emulation-mode compliance
  claims honest. `--config=...` examples use the documented `semgrep
  scan`/`semgrep ci` subcommand form throughout.
- **1.1.0**: Added §3, an explicit engine-selection decision tree requiring
  the real `semgrep` CLI/MCP tool be preferred over manual emulation when
  available, with mandatory labeling of manual-mode output and concrete
  deferral thresholds (>2,000 changed lines / >15 files / unfamiliar
  language) for when to recommend a real scan instead of proceeding
  manually. Added a checklist item enforcing the engine check. Added Worked
  Examples A/B (true positive with before/after fix, and a sanitizer-guarded
  true negative) to §14. Tightened the frontmatter description to state the
  real-engine-first behavior explicitly.
- **1.0.0**: Initial manual-emulation methodology: structural
  pattern-matching and taint-tracing workflow, severity/confidence scales,
  category taxonomy, heuristics library, false-positive-reduction discipline,
  and structured-scan-style output format.
