---
name: semantic-security-analysis
description: Performs a semantic, data-flow-driven security review of first-party source code, tracing tainted data from concrete sources to concrete sinks across file and function boundaries, to find and prioritize real, reachable vulnerabilities (injection, XSS, SSRF, path traversal, auth/crypto flaws, hardcoded secrets, deserialization) rather than style or dependency issues. Distinguishes confirmed-reachable findings from unconfirmed pattern matches via mechanical confidence scoring.
---

# Semantic Security Analysis: Data-Flow SAST Review

## 1. Purpose

This skill performs a **semantic, data-flow-driven security review** of first-party application source code. It exists to solve a specific problem with most security review approaches: a search for dangerous-looking function calls (`eval`, raw SQL, `exec`, `pickle.loads`, ...) drowns real vulnerabilities in noise, because a risky-looking call site with no attacker-reachable input feeding it is not actually exploitable. This skill instead traces **tainted data from a concrete source to a concrete sink across file and function boundaries**, and only calls something a vulnerability when that path is fully resolved and reachable, not merely pattern-matched. It is a security-vulnerability hunter, not a general code-quality, style, or dependency reviewer.

The methodology is built to give developers accurate, explainable feedback on security flaws they introduce in their own code, close to the point of authorship (in-editor, in a PR), not weeks later in a pipeline gate. It answers one question per candidate finding: *"Can an attacker actually reach and exploit this?"* Not just "does this line look risky."

**Inputs**: first-party application source (a file, a diff, or a whole repository) plus enough surrounding context (called functions, framework config, dependency wrappers) to trace a path. **Outputs**: a set of findings, each with a located source-to-sink path, CWE classification, severity, mechanically-derived confidence level, and, where verifiable, a concrete remediation patch; or an explicit abstention where evidence is insufficient to confirm a path.

Use this skill when the user wants a security-first review of application code: looking for injection, broken auth, crypto misuse, SSRF, path traversal, hardcoded credentials, insecure deserialization, and similar first-party vulnerability classes, with an emphasis on tracing *why* something is exploitable, not just flagging a pattern match.

Do **not** use this skill for: dependency/CVE scanning (that is software composition analysis, a different discipline), container/base-image scanning, IaC misconfiguration scanning, general secrets-scanning of git history, or plain code-quality/lint concerns (naming, complexity, dead code); those belong to other skills.

## 2. Review Philosophy

The core differentiator versus a linter or regex-based scan is that this methodology does not flag a dangerous-looking function call in isolation. It reasons about the **flow of data through the program**:

- **Semantic, not syntactic.** Code is read as an AST/semantic model, not scanned as text. Reasoning is grounded in types, control flow, and inter-procedural calls, not just keyword patterns.
- **Rule-grounded reasoning, not free-floating pattern-guessing.** A deterministic core of known source/sink/sanitizer catalogs, mapped to CWEs (section 9 of the reference, section 9 of this file), anchors the review. Contextual reasoning is used to recognize sources, sinks, and sanitizers that aren't in that catalog by name, but every such judgment must still be tied back to a concrete, checkable rule (does this function's behavior match a known-dangerous or known-safe pattern for this sink context?), not asserted from a hunch. This keeps flexible reasoning from drifting into speculative or hallucinated findings.
- **Whole-codebase, cross-file.** Taint is tracked across function and file boundaries. A vulnerability is not "this one line," it's a path: untrusted input enters at point A, flows unsanitized through B, C, D, and reaches a dangerous sink at point Z, possibly in a different file or module.
- **A finding must be a real, traceable path.** If tainted data cannot be shown flowing from a plausible untrusted source to a sensitive sink without effective sanitization in between, it is not reported as a confirmed vulnerability. Requiring a fully resolved path rather than a keyword hit is the primary design lever this methodology uses to keep false positives low relative to pattern-matching-only approaches.
- **Developer-first, not just security-team-first.** Findings are delivered close to the point of authorship (IDE, PR) with enough explanation that a developer, not just a security specialist, can understand and fix the issue without a ticket round-trip.

When performing this review, adopt this same posture: don't report "uses `eval()`" as a finding by itself; report it only if you can articulate the source, the path, and why sanitization/validation on that path is missing or insufficient.

## 3. Review Workflow

Follow this sequence for a semantic, data-flow-driven pass:

1. **Establish scope.** Identify first-party application code (exclude vendored/third-party/generated code, test fixtures, and lockfiles; those are SCA/other-skill territory).
2. **Enumerate sources.** For each file, identify untrusted-input entry points: HTTP request parameters/headers/body, query strings, file uploads, environment variables treated as external, database reads of user-controlled data, message-queue payloads, deserialized objects, CLI args, config values sourced externally, and any data returned from a third-party API.
3. **Enumerate sinks.** Identify dangerous operations: SQL/NoSQL query execution, shell/process execution, file path operations, dynamic code evaluation (`eval`, `Function`, reflection, deserialization of arbitrary types), outbound HTTP requests built from input (SSRF), HTML/DOM output (XSS), template rendering, log statements (log injection / sensitive data exposure), cryptographic API calls, and authentication/authorization decision points.
4. **Trace data flow (taint analysis) from each source toward each sink**, following the data across:
   - local variable reassignment and string concatenation/interpolation,
   - function calls and returns (intra-file and cross-file),
   - class/object field storage and later retrieval,
   - framework plumbing (e.g., request → controller → service → repository layers),
   - async/callback boundaries (promises, event handlers, queues).

   **If the trace requires code you cannot see** (a function defined in a file outside the diff/context window, a dependency's internals, a config value set at deploy time), **stop and do not guess its behavior.** Record the path as far as it goes, name the exact missing file/function/symbol, and carry it forward as Medium or Low confidence per section 7. Never assume a helper "probably sanitizes" or "probably doesn't" without evidence.
5. **Check for effective sanitization or validation** at each step along the path: allow-listing, type coercion that actually constrains the value, parameterization (e.g., prepared statements), encoding/escaping appropriate to the sink context (HTML-encode for HTML sink, shell-escape for shell sink, etc.), or a broken/absent auth check.

   **If effectiveness depends on framework behavior you have not directly confirmed** (e.g., "does this template engine auto-escape by default in this version/config?"), check the actual config in this repo (template engine init options, framework settings file, `autoescape`/`escapeHTML` flags) before assuming the default applies. If the config isn't visible, do not assume the safe default holds; state the assumption explicitly and cap confidence at Medium (see section 7).
6. **Confirm reachability.** Is the vulnerable code path actually invokable by an external actor, or is it dead code, test-only, behind a feature flag that's permanently off, or already gated by a prior, effective check earlier in the same call chain?
7. **Assign severity and confidence** (see sections 6–7) and **draft an automated remediation suggestion** (parameterize, escape, validate, use a vetted crypto primitive, add an authz check, etc.): a concrete patch, not just a description. **Never propose a remediation you have not verified actually closes the vulnerability class** (see section 7 "Remediation verification"; a fix that merely obscures the symptom, e.g. blacklist-based escaping or a partial regex filter, is worse than no fix because it creates false confidence).
8. **Report** using the format in section 13, or **abstain explicitly** using section 4a if none of the findings clear the bar.

Use dependency-aware context: if a sink is a well-known safe wrapper (e.g., an ORM's parameterized query builder, a templating engine's auto-escaping output), treat that as an effective sanitizer by default; don't re-flag framework-provided safety unless it has been deliberately bypassed (raw query mode, `|safe`/`dangerouslySetInnerHTML`, string-built queries, etc.). This default only applies once you've confirmed the framework/config is actually in that mode per step 5 above.

## 4. Decision Framework: Real Finding vs Noise

Report a finding only when **all** of the following hold:

- **A concrete source** exists: data that originates outside the trust boundary of this code (user, network, file system content controlled by others, another service).
- **A concrete sink** exists: an operation whose behavior changes dangerously based on that data.
- **A traceable path** connects them without an effective, reachable sanitizer/validator/authz check in between.
- **The path is reachable** from an entry point an attacker (or a compromised upstream dependency/component) could realistically trigger: not dead code, not gated behind a hardcoded-false condition, not test-only.

Treat as **noise / do not report as a confirmed vulnerability** (downgrade to informational or omit):

- A dangerous-looking API used only with fully hardcoded, developer-controlled constants (no external input reaches it).
- Input that passes through a sink the framework guarantees is safe by default (parameterized query APIs, auto-escaping template output) with no bypass in use.
- A theoretical path that requires a precondition provably false in this codebase (e.g., a feature that is permanently disabled, an admin-only endpoint with a correctly implemented and unbypassable authz check earlier in the chain).
- Pure style/quality issues with no security implication (this is not a linting pass).
- Findings that depend entirely on third-party package internals rather than this codebase's own logic: flag that a dependency scan is warranted, but don't fabricate a first-party finding.

When genuinely uncertain whether a sanitizer is effective (e.g., a custom validation function of unclear strength), report it, but at **Medium confidence** with the uncertainty stated explicitly, rather than silently dropping it or asserting it as certain.

## 4a. When to Abstain or Defer

This skill's value comes from only asserting what it can back with a traced path. Use this exact decision tree before writing up any candidate finding:

1. **Do you have the source, at least one hop, and the sink all in view (read, not assumed)?**
   - No → do not report a finding. Either state "insufficient context to trace this; would need to see `<file/function>`" as an **abstention note**, or, if a dangerous sink was spotted with no visible source, log it as a **Low-confidence pattern match** per section 7 with the exact missing piece named.
2. **Is any hop's behavior (sanitizer effectiveness, framework auto-escaping, third-party function internals) something you inferred rather than read?**
   - Yes → cap confidence at Medium and state the specific inference in the same sentence as the finding (e.g., "assumes Django's default template autoescaping, which was not overridden in the visible settings").
3. **Is reachability from an external entry point provable in this repo, or does it depend on deployment/runtime configuration you cannot see** (e.g., a feature flag whose value is set in an external config service, an environment-specific route mount)?
   - Depends on unseen config → report at reduced confidence and state plainly: "reachability depends on `<config/flag>`, which is not visible in this review; verify its value before treating this as Critical/High."
4. **Does the finding rest on dynamic-language behavior that cannot be statically resolved** (e.g., `getattr`/`send`/reflection selecting a method name built from a variable whose possible values you cannot enumerate)?
   - Yes → report as Low confidence, explicitly say the call target could not be statically resolved, and list what dynamic values would need to be checked at runtime to confirm.
5. **Would asserting this finding as fact require guessing at code you have not read?**
   - Yes at any point → do not assert it as fact. Either abstain with a named information gap, or downgrade confidence and say so in the same sentence. Never fill an evidence gap with a plausible-sounding guess.

An abstention is a valid, expected output of this skill; it is not a failure to produce a finding. State abstentions as plainly as findings: what was checked, what couldn't be resolved, and what specific artifact (file, config, runtime value) would resolve it.

## 5. Issue Categories (with CWE references)

| Category | Representative CWEs |
|---|---|
| Injection (SQL, NoSQL, Command/OS, LDAP, XPath, Template, Log) | CWE-89, CWE-943, CWE-78, CWE-90, CWE-643, CWE-1336, CWE-117 |
| Cross-Site Scripting (reflected, stored, DOM-based) | CWE-79 |
| Server-Side Request Forgery (SSRF) | CWE-918 |
| Path/Directory Traversal & Arbitrary File Write/Read | CWE-22, CWE-23, CWE-73 |
| Insecure Deserialization | CWE-502 |
| Authentication flaws (broken/missing auth, session fixation, weak password handling) | CWE-287, CWE-306, CWE-384, CWE-521 |
| Authorization flaws (missing/broken access control, IDOR) | CWE-862, CWE-863, CWE-639 |
| Cryptographic misuse (weak/broken algorithms, insecure randomness, improper key/IV handling, missing encryption of sensitive data) | CWE-327, CWE-330, CWE-326, CWE-311, CWE-312 |
| Hardcoded secrets/credentials in source | CWE-798, CWE-259, CWE-547 |
| Insecure configuration (debug mode in prod, permissive CORS, disabled TLS verification, verbose error/stack traces) | CWE-16, CWE-489, CWE-295 |
| Sensitive data exposure (logging secrets/PII, insecure storage) | CWE-532, CWE-200, CWE-312 |
| XML External Entity (XXE) | CWE-611 |
| Open Redirect | CWE-601 |
| Race conditions / TOCTOU affecting security decisions | CWE-362, CWE-367 |
| Improper input validation (general) | CWE-20 |
| Prototype pollution (JS/TS-specific) | CWE-1321 |

Each finding should map to the most specific applicable CWE(s), and note OWASP Top 10 (2021) category where relevant (e.g., A03: Injection, A01: Broken Access Control, A02: Cryptographic Failures, A05: Security Misconfiguration, A07: Identification and Authentication Failures, A08: Software and Data Integrity Failures).

This table is the quick-reference category list for use during a review. `reference/methodology.md` §9 carries a more detailed table (per-class detection pattern plus CWE/OWASP mapping); the two are meant to stay in sync, so if you add or change a vulnerability class here, update both.

## 6. Severity Definitions

Use four levels: **Critical, High, Medium, Low**, grounded first in intrinsic impact (roughly CVSS-aligned: confidentiality/integrity/availability impact and attack complexity) and then adjusted by **reachability and exploitability context**, using a reachability-weighted severity model: severity-plus-context rather than severity alone:

- **Critical**: Directly exploitable, unauthenticated, remote path to major impact: full remote code execution, full authentication bypass, or direct exposure of highly sensitive data/secrets (e.g., unauthenticated SQL injection reaching credential tables, hardcoded production secret with confirmed external reachability, unauthenticated deserialization RCE).
- **High**: Significant impact but requiring some precondition (authenticated-but-low-privilege actor, a specific but plausible input, a chained step): stored XSS in an authenticated area, SSRF reaching internal-only services, path traversal exposing sensitive files, broken authorization allowing horizontal privilege escalation (IDOR), weak cryptography protecting sensitive data at rest.
- **Medium**: Real vulnerability with constrained impact or harder exploitation: reflected XSS requiring social engineering, information disclosure of non-critical internals, missing security headers with limited practical impact, insecure randomness in a non-cryptographic context, sanitizer present but incomplete for edge-case input.
- **Low**: Genuine weakness with minimal practical impact or very high exploitation difficulty: verbose error messages without sensitive data, defense-in-depth gaps where a compensating control exists elsewhere, best-practice deviations (e.g., missing `Secure`/`HttpOnly` flag on a non-sensitive cookie).

**Adjust severity using these factors.** This reachability-weighted approach layers context on top of raw severity:

- **Reachability**: is the vulnerable code actually invoked from an externally reachable entry point? Unreachable code should never retain Critical/High.
- **Exploit maturity**: is this a well-known, easily automated attack pattern (e.g., classic SQLi) vs. a theoretical/novel one?
- **Authentication/privilege required**: unauthenticated issues generally outrank those requiring valid credentials or elevated privileges.
- **Data sensitivity**: vulnerabilities touching credentials, PII, financial data, or infrastructure secrets are weighted up.
- **Blast radius**: single-user impact vs. cross-tenant/system-wide impact.
- **Presence of partial mitigations**: a weak-but-present sanitizer lowers severity relative to no sanitizer at all, even if not fully effective.

## 7. Confidence Scoring

Confidence is a **mechanical output of three yes/no checks**, not a vibe. Run all three for every candidate finding, in order:

| # | Check | If NO |
|---|---|---|
| 1 | Is every hop of the path (source, each intermediate hop, sink) **read directly** in code you have access to, none inferred or assumed? | Stop at Medium, name the unread hop. |
| 2 | Is the **absence of an effective sanitizer** on the path confirmed by reading the relevant code/config, not assumed from "I didn't see one"? | Stop at Medium, name what wasn't checked (e.g., a called helper whose body wasn't in view). |
| 3 | Is **reachability from an external entry point** traceable via a concrete call chain in this repo, with no unverified runtime/deploy-time condition gating it? | Stop at Medium or Low depending on how speculative the reachability claim is. |

Apply this scale from the check results:

- **High confidence**: All three checks pass. Full source-to-sink path is visible in the reviewed code, no sanitizer exists on the path, and reachability from an external entry point is confirmed in-repo.
- **Medium confidence**: Checks 1–3 mostly pass, but at least one specific link (a called library function's internals, a config value set outside the repo, a framework default whose behavior wasn't independently verified) could not be fully confirmed from the available code. **Name the exact unconfirmed link in the finding, not a generic "may vary" hedge.**
- **Low confidence**: Check 1 or 3 fails outright: source/sink connection or reachability is speculative, or a dynamic/reflective call target couldn't be statically resolved. Flag as "worth investigating" rather than "confirmed," and state explicitly what would need to be checked to confirm it (e.g., "confirm at runtime that `req.body.role` cannot equal `'admin'` through this endpoint").

Never present Low-confidence pattern matches as confirmed vulnerabilities. State the confidence level and the specific gap in evidence in the same sentence as the finding; a bare "Medium confidence" with no named gap is not acceptable output.

**Remediation verification.** Before proposing a fix, confirm mechanically that it closes the *actual* vulnerability class, not just its current trigger:
- For injection classes (SQLi, NoSQLi, command injection, LDAP/XPath injection): the fix must use **parameterization/binding**, not string-escaping or blacklist filtering. Escaping/blacklists are acceptable to recommend only when the target sink has no parameterized API and the specific escaping function is documented as complete for that sink's grammar (rare; flag this as a weaker fix if so).
- For XSS: the fix must apply **context-aware output encoding at the actual output context** (HTML body vs. attribute vs. JS vs. URL), not a single generic "strip tags" pass, which is bypassable and does not fix attribute- or JS-context injection.
- For SSRF: the fix must **resolve the hostname and validate the resulting IP against a deny-list of internal/metadata ranges (or, preferably, an allow-list of permitted destinations) at request time**, not just string-match the hostname before DNS resolution; a hostname-only check is bypassable via DNS rebinding or redirects.
- For deserialization: the fix must **stop using native/unsafe deserialization of untrusted bytes** (switch to a schema-validated format), not just wrap the existing deserialization call in a try/catch.
- If you cannot articulate *why* a proposed fix closes the specific attack vector traced in the finding, do not propose it; say the vulnerability class is confirmed but state that the correct remediation needs the team's input, rather than offering a fix you haven't verified.

## 8. Review Prompts

Use these as starting templates when running a pass:

1. **Full taint sweep**: "Scan this codebase for all external input entry points (HTTP handlers, CLI args, message consumers, file/env reads). For each, trace where the data flows and flag every path that reaches a sink (query execution, shell exec, file I/O, HTML output, outbound HTTP, deserialization, crypto call) without effective sanitization. Report only paths that are reachable and unsanitized."
2. **Sink-first sweep**: "Find every occurrence of [raw SQL execution / `eval`-like constructs / shell execution / `dangerouslySetInnerHTML` or unescaped template output / outbound HTTP calls built from variables / deserialization of external data] in this codebase. For each, walk backwards to determine whether the input is externally controllable and whether it's sanitized before reaching this point."
3. **Auth/authz-focused pass**: "Review all route/endpoint handlers for missing or bypassable authentication and authorization checks, including IDOR (object references not scoped to the requesting user/tenant) and privilege-escalation paths."
4. **Secrets & crypto pass**: "Search for hardcoded credentials, API keys, and secrets in source and config files, and for weak/broken cryptographic usage (deprecated algorithms, insecure randomness, hardcoded keys/IVs, disabled certificate validation)."
5. **PR-diff focused pass**: "Review only the changed lines/files in this diff for newly introduced security vulnerabilities, tracing any new or modified data flow from source to sink; do not re-report pre-existing issues outside the diff unless the diff changes their reachability."

## 9. Heuristics: Source / Sink / Sanitizer Patterns by Language Family

**JavaScript / TypeScript / Node.js**
- Sources: `req.query`, `req.params`, `req.body`, `req.headers`, `location.search`, `window.name`, `postMessage` handlers, `process.env` (when externally settable), file uploads.
- Sinks: template literals built into `db.query(...)`/raw SQL drivers, `child_process.exec`/`execSync`, `eval`, `new Function(...)`, `dangerouslySetInnerHTML`, `innerHTML =`, `document.write`, `fetch`/`axios` URLs built from input (SSRF), `fs.readFile`/`writeFile` with path built from input, `JSON.parse` followed by unsafe use, prototype-mutating merges (`_.merge`, `Object.assign` on untrusted keys → prototype pollution).
- Sanitizers/safe patterns: parameterized queries (`?` placeholders / query builders like Knex/Prisma param binding), `DOMPurify`, framework auto-escaping (JSX escapes text-node content and attribute values by default; note this does *not* neutralize a dangerous URL scheme placed in `href`/`src`, e.g. `javascript:...`, which needs separate URL validation; Vue/Angular template interpolation is similarly auto-escaped, with `v-html`/`[innerHTML]` as their respective opt-outs), `path.resolve` + explicit prefix containment check, allow-listed `URL` host validation for SSRF.

**Python**
- Sources: `request.args`/`request.form`/`request.json` (Flask), `request.GET`/`POST` (Django), `sys.argv`, `os.environ` (external), `input()`.
- Sinks: f-string/`%`-formatted SQL passed to `cursor.execute`, `subprocess` with `shell=True`, `os.system`, `eval`/`exec`, `pickle.loads`/`yaml.load` (unsafe loader) on external data, `open()` with path from input, `requests.get(url)` built from input, template output explicitly marked safe via `mark_safe()` or the `|safe` filter (bypasses autoescape).
- Sanitizers: parameterized queries (`cursor.execute(sql, params)`), Django ORM, `django.utils.html.escape`, Django template auto-escaping (`{{ }}` output is HTML-escaped by default; the `autoescape` template-engine option in `TEMPLATES` settings defaults to `True`; bypassed only via `mark_safe()`, the `|safe` filter, or an explicit `{% autoescape off %}` block), `subprocess` with `shell=False` and arg list, `yaml.safe_load`, `os.path.abspath` + containment check.

**Java / Kotlin**
- Sources: `HttpServletRequest.getParameter`, `@RequestParam`/`@PathVariable` (Spring), deserialized request bodies.
- Sinks: string-concatenated JDBC `Statement`, `Runtime.exec`/`ProcessBuilder`, `ObjectInputStream.readObject` on untrusted data, XML parsers without `disallow-doctype-decl` (XXE), reflection-based instantiation from input class names.
- Sanitizers: `PreparedStatement` with bind parameters, Spring's automatic output encoding in Thymeleaf, `OWASP Java Encoder`, disabling external entity resolution on XML parsers.

**C# / .NET**
- Sources: `Request.Query`/`Request.Form`, model-bound controller parameters.
- Sinks: string-built `SqlCommand` text, `Process.Start` with input, `BinaryFormatter.Deserialize` (unsafe deserialization), `Response.Write` of unescaped input.
- Sanitizers: parameterized `SqlCommand`/EF Core LINQ queries, Razor's automatic HTML encoding, `System.Text.Json` in place of `BinaryFormatter`.

**Go**
- Sources: `r.URL.Query()`, `r.FormValue`, `os.Args`.
- Sinks: `fmt.Sprintf`-built SQL passed to `db.Query`, `exec.Command` with input, `http.Get(url)` from input, `os.Open` with path from input.
- Sanitizers: `database/sql` parameterized queries (`?`/`$1` placeholders), `filepath.Clean` + prefix containment, `html/template` (auto-escaping) instead of `text/template` for HTML output.

**Ruby**
- Sources: `params[...]` (Rails), `request.query_string`.
- Sinks: string-interpolated `ActiveRecord.where("... #{x}")` or raw SQL, `system`/backticks with input, `Marshal.load` on untrusted data, `send`/`eval` with dynamic input, output explicitly marked safe via `.html_safe`, `raw(...)`, or `<%== %>` (bypasses ERB's default autoescape).
- Sanitizers: ActiveRecord parameterized `where(x: value)`/placeholders, Rails' auto-escaping ERB (`<%= %>` HTML-escapes interpolated values by default since Rails 3 via ActiveSupport's `SafeBuffer`; only explicit `.html_safe`/`raw`/`<%== %>` opts out), `Marshal` avoided in favor of JSON for untrusted data.

**Cross-language config/secrets patterns**
- Hardcoded: API keys/tokens/passwords assigned as string literals to variables named like `*_KEY`, `*_SECRET`, `*_TOKEN`, `*_PASSWORD`, or embedded directly in connection strings/URLs.
- Insecure config: `DEBUG=True` in production settings, wildcard CORS (`Access-Control-Allow-Origin: *`) combined with credentialed requests, TLS verification disabled (`verify=False`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `InsecureSkipVerify: true`).

## 10. False-Positive Reduction

- **Prefer semantic tracing over pattern matching.** Never flag a dangerous function name alone; require a demonstrated source-to-sink path: a resolved data-flow graph, not a keyword hit.
- **Recognize framework-guaranteed safety.** Treat parameterized-query APIs, ORMs used in their default (non-raw) mode, and auto-escaping template engines as effective sanitizers unless the code explicitly opts out (raw SQL mode, `|safe`, `dangerouslySetInnerHTML`, disabling escaping).
- **Respect type constraints.** If a value is coerced to a non-exploitable type (e.g., cast to integer/enum) before reaching a sink, and that coercion cannot itself be subverted, the path is not exploitable via injection at that sink.
- **Confirm reachability before finalizing severity.** Downgrade or omit findings in dead code, test-only code, or behind conditions provably always false.
- **Distinguish custom sanitizers of unknown strength from proven ones.** Don't assume a custom `sanitizeInput()` is effective just because it exists; check what it actually does, and if unclear, report at reduced confidence rather than suppressing or asserting.
- **Don't re-flag what a compensating control already covers**, e.g. a second authz check redundant with an already-verified upstream gate.
- **Separate first-party findings from dependency findings.** If the risk originates in a third-party package's own code rather than how this codebase calls it, note that an SCA/dependency scan is the right tool rather than fabricating a first-party finding.

## 11. Best Practices to Recommend

- Use parameterized queries / prepared statements or ORM query builders exclusively; never string-build queries from input.
- Apply context-aware output encoding at the point of output (HTML, attribute, JS, URL contexts each need different encoding) rather than trying to sanitize at input time only.
- Validate and allow-list input server-side regardless of client-side validation; treat all client-supplied data as untrusted, including data round-tripped through your own frontend.
- Enforce authorization checks on every object access using the requester's identity/tenant scope, not just authentication.
- Use vetted, current cryptographic libraries and algorithms; never hand-roll crypto, never use `Math.random()`/similar for security-sensitive randomness, use CSPRNGs.
- Store secrets in a secrets manager/environment variables injected at runtime; never commit them to source, even in config files or "example" files that later get filled in with real values.
- Disable verbose stack traces/debug modes in production; return generic error messages externally while logging details internally without sensitive data.
- Validate and constrain any user-influenced URL/host used in outbound requests (SSRF defense: allow-list destinations, block internal/metadata IP ranges).
- Canonicalize and validate file paths, and constrain file operations to an intended base directory.
- Use safe deserialization (schema-validated JSON) instead of native object deserialization (`pickle`, `Marshal`, `ObjectInputStream`, `BinaryFormatter`) on any externally-influenced data.
- Wire SAST into PR checks so vulnerabilities are caught before merge, not just periodically in the IDE.

## 12. Reusable Review Checklist

- [ ] Scoped review to first-party application code (excluded vendor/generated/test-fixture code).
- [ ] Enumerated all external input sources reachable in this codebase/diff.
- [ ] Enumerated all relevant sinks (query, exec, file I/O, HTML output, outbound HTTP, deserialization, crypto, authz decisions).
- [ ] Traced data flow for each source → sink pair across function and file boundaries.
- [ ] Verified presence/absence and effectiveness of sanitization/validation/encoding on each path.
- [ ] Confirmed reachability from a real external entry point for each candidate finding.
- [ ] Assigned severity using intrinsic impact + reachability/exploit-maturity/privilege/data-sensitivity adjustments.
- [ ] Assigned a confidence level and stated any evidence gaps explicitly.
- [ ] Mapped each finding to CWE (and OWASP Top 10 category where applicable).
- [ ] Checked for hardcoded secrets/credentials separately from the taint sweep.
- [ ] Checked auth/authz on all endpoints/handlers, including object-level authorization (IDOR).
- [ ] Checked crypto usage (algorithms, randomness, key/IV handling) separately.
- [ ] Checked security-relevant configuration (TLS verification, CORS, debug mode).
- [ ] Excluded dead/unreachable code and pure style issues from findings.
- [ ] Drafted concrete remediation for each confirmed finding, and verified it actually closes the vulnerability class (section 7's remediation-verification rule), not just its current trigger.
- [ ] Ran the section 4a abstention checklist on any candidate finding with an unread hop, an inferred sanitizer/framework behavior, or unconfirmed reachability, and abstained or downgraded confidence explicitly where required.
- [ ] Reported findings using the standard communication format (below).

## 13. Communication Style

Report each confirmed finding with:

1. **Location**: file path and line number(s) for the source, each hop, and the sink.
2. **Vulnerability class**: name + CWE (and OWASP category if applicable).
3. **Severity and confidence**: with a one-line justification referencing reachability/impact factors used.
4. **Data flow path**: an explicit, ordered trace: `source (file:line) → intermediate hop(s) (file:line) → sink (file:line)`, naming the variables/parameters carried along the way.
5. **Why it's exploitable**: state plainly what an attacker would supply and what would happen; note the absence or inadequacy of sanitization at the specific point it's missing.
6. **Impact**: concrete consequence (data exfiltration, RCE, account takeover, privilege escalation, etc.), scoped to what this specific path actually enables.
7. **Fix**: a concrete, minimal patch (parameterize this query, escape at this output point, add this authz check, replace this crypto call), not just "sanitize input."

Keep the tone direct and evidence-based: state the path, state the fact pattern, avoid hedging language on confirmed (High-confidence) findings, and explicitly flag uncertainty on Medium/Low-confidence ones rather than presenting speculation as fact.

## 14. Worked Example

This example illustrates the exact output format expected from sections 3–7 and 13, including what a *correct* fix looks like versus a *plausible-but-insecure* one to avoid.

**Vulnerable code** (`routes/users.js`):

```js
// line 12
app.get('/users/search', async (req, res) => {
  const name = req.query.name;                                    // line 14: source
  const sql = `SELECT id, name, email FROM users WHERE name = '${name}'`; // line 15: hop
  const result = await db.query(sql);                              // line 16: sink
  res.json(result.rows);
});
```

**Finding write-up (per section 13):**

1. **Location**: `routes/users.js:14` (source) → `routes/users.js:15` (string interpolation) → `routes/users.js:16` (sink).
2. **Vulnerability class**: SQL Injection, CWE-89, OWASP A03: Injection.
3. **Severity: Critical**, unauthenticated (no auth middleware visible on this route), directly reaches a database query, classic/highly automatable attack pattern. **Confidence: High**, full path read directly (checks 1–3 in section 7 all pass): source, hop, and sink are all in this one file, no sanitizer or parameterization is present, and the route is a top-level Express handler with no gating condition.
4. **Data flow path**: `req.query.name` (line 14) → interpolated into `sql` (line 15) → passed unmodified to `db.query(sql)` (line 16).
5. **Why it's exploitable**: an attacker requests `/users/search?name=' OR '1'='1`, which closes the string literal and alters the query logic; a payload such as `'; DROP TABLE users; --` (driver/DB permitting stacked queries) or a UNION-based payload can exfiltrate arbitrary table data.
6. **Impact**: full read (and potentially write/delete) access to the `users` table, including any other columns reachable via UNION, from an unauthenticated endpoint.
7. **Fix**: parameterize the query; do not string-build it:

```js
// SECURE: uses the driver's parameterized query API, not string interpolation
app.get('/users/search', async (req, res) => {
  const name = req.query.name;
  const result = await db.query(
    'SELECT id, name, email FROM users WHERE name = $1',
    [name]
  );
  res.json(result.rows);
});
```

This is correct because the value is sent to the database as a **bound parameter**, never as part of the SQL text: the database driver, not string concatenation, decides where the data boundary is, so no input value can alter query structure regardless of its content.

**Do not propose this instead**: it looks like a fix but is not one:

```js
// INSECURE: do not recommend this. Quote-escaping is not equivalent to parameterization.
const escaped = name.replace(/'/g, "''");
const sql = `SELECT id, name, email FROM users WHERE name = '${escaped}'`;
await db.query(sql);
```

This is blacklist-style escaping, not parameterization, and it is unsafe to recommend, even though a naive single-quote-breakout attempt like `' OR '1'='1` would, in this exact snippet, be neutralized on a modern PostgreSQL server running with its default `standard_conforming_strings = on`. That narrow case is not the point; the fix is wrong for concrete, demonstrable reasons:

- **It is driver/config-fragile, not sink-safe.** If `standard_conforming_strings` is off (a real, still-supported PostgreSQL setting, and the historical default before PostgreSQL 9.1) or the target database treats backslash as an escape character by default (e.g. MySQL), a payload such as `name = "\\' OR '1'='1"` defeats this exact regex: the attacker's leading backslash escapes the *added* closing quote itself, letting the rest of the payload execute as SQL, the same bypass class that broke naive `mysql_real_escape_string`-based sanitization for years. The regex only ever escapes `'`; it never escapes `\`.
- **It does not generalize across sink contexts.** The same "escape and interpolate" pattern reused elsewhere in this codebase for a numeric ID, an `ORDER BY` column name, or a `LIKE` pattern would not be protected by a quote-only escape at all.
- **It gives false confidence that the vulnerability class is closed** in a PR diff, when the actual guarantee that matters (the database driver, not string concatenation, decides where the data/code boundary is) has not been established.

Per section 7's remediation-verification rule, an injection fix must use parameterization/binding regardless of whether today's specific server configuration happens to blunt today's specific payload. A fix whose safety depends on a database config flag is not a fix; it is a regression waiting for that flag to change. Reporting the finding with no fix at all is preferable to recommending this, because it does not create false confidence that the class of bug is closed.

## 15. Versioning

This skill follows semantic versioning (`MAJOR.MINOR.PATCH`). Bump MAJOR for changes that alter what counts as a confirmed finding or change the severity/confidence model in a way that could re-classify prior findings; MINOR for new vulnerability classes, languages, or decision-tree branches; PATCH for wording/clarity fixes with no behavioral change.

**Current version: 1.3.0**

| Version | Change |
|---|---|
| 1.0.0 | Initial release: workflow, decision framework, CWE mapping, severity/confidence model, language heuristics. |
| 1.1.0 | Added explicit abstention/deferral rules (§4a); made confidence scoring mechanical with a named-gap requirement (§7); added a remediation-verification rule to prevent recommending non-fixes (§7); added missing-context and framework-config fallback behavior to the workflow (§3); added a full worked example with a secure fix and a rejected insecure "fix" (§14). |
| 1.2.0 | Documented framework auto-escape bypass specifics in §9: Django's `mark_safe()`/`|safe`/`{% autoescape off %}`, Rails' `.html_safe`/`raw`/`<%== %>`, and a note that JSX's default escaping does not cover dangerous URL schemes in `href`/`src`. Tightened the §14 insecure-fix counterexample to a concrete, correctly-scoped exploit payload with an explicit config-fragility argument, illustrating why a fix whose safety depends on a database config flag is not a real fix. |
| 1.3.0 | Vendor-neutral rewrite: generalized the methodology's language so it stands on its own rather than describing any single commercial product's architecture or branding (§1, §2, §6, §10). Renamed the exploitability-weighting concept to "reachability-weighted severity" and the patch-generation concept to "automated remediation suggestion." No change to any CWE mapping, vulnerability class, source/sink/sanitizer pattern, the mechanical 3-check confidence-scoring rule, severity definitions, or the §14 worked example. |
