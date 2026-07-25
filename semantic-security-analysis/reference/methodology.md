# Semantic Security Analysis: Methodology Reference

This document is supporting depth for `../SKILL.md`. It lays out the engineering rationale behind this skill's methodology: why it is built the way it is, what mechanisms keep false positives low, and how severity, confidence, and remediation are derived. Where a section states a design principle rather than a hard external fact, that is noted explicitly.

## 1. Scope: what this methodology is, and what it is not

This methodology is a **semantic, data-flow-driven security review approach** for first-party application source code: it traces how untrusted data moves through a codebase, in the editor, in pull requests, or via a standalone pass over a repository or diff. It is deliberately scoped to first-party code-flow analysis and is **not**:

- **Dependency/CVE scanning**: auditing third-party/open-source packages for known vulnerabilities and license issues is a distinct discipline (software composition analysis, SCA) with its own data source (vulnerability advisory databases) rather than first-party code-flow tracing.
- **Container/base-image scanning**: auditing container or OS-package layers.
- **Infrastructure-as-code scanning**: auditing IaC templates (Terraform, CloudFormation, etc.) for misconfiguration.
- **Git-history secrets scanning**: this methodology does detect **hardcoded secrets embedded in currently-visible source** as part of its own rule set (CWE-798/CWE-547-class findings, see section 9), but that is pattern/flow detection within first-party code as it exists today, not a dedicated git-history/commit-scanning product, and it does not perform live-credential validation (checking whether a discovered key is still active).

Keeping this boundary explicit matters: conflating first-party code-flow findings with dependency advisories or infra misconfiguration produces reports that mix unrelated remediation owners and remediation types.

## 2. Design approach: rule-grounded semantic reasoning

The detection approach combines two complementary modes of reasoning, deliberately kept in tension with each other:

- **A deterministic core**: a catalog of known sources, sinks, and sanitizers, organized per language/framework and mapped to CWE classes (see section 9). This catalog is what makes a finding checkable rather than a vibe: a reviewer (human or AI) can point at the exact rule a source/sink/sanitizer judgment rests on.
- **Contextual/generalizing reasoning**: recognizing that a given function behaves as a source, sink, or sanitizer even when it is not literally present in the deterministic catalog, e.g., a custom ORM wrapper that is functionally a parameterized-query sanitizer, or an internal helper that is functionally a dangerous sink because it shells out. This is necessary because no fixed catalog can enumerate every framework, wrapper, or internal helper a real codebase will contain.

**Why grounding matters more than raw generalization**: contextual reasoning, unconstrained, tends to produce plausible-sounding but wrong judgments, such as a helper that is *assumed* to sanitize because it has a name like `clean()` or `validate()`, when its actual behavior does not close the vulnerability class. The discipline this methodology enforces is that every contextual judgment must still be tied back to a concrete, checkable question ("what does this specific sink require to be safe, and does this specific function's read behavior satisfy that requirement?") rather than asserted from a superficial resemblance to a known-safe pattern. This is the same discipline codified mechanically in the confidence-scoring rule (`../SKILL.md` §7): an inferred-rather-than-read judgment is capped at Medium confidence and must name the specific inference, never presented as a certainty.

## 3. Data-flow / taint analysis: how detection works

The detection process, applied consistently regardless of language:

1. **Read code as a semantic model, not raw text.** Reasoning is grounded in types, scopes, and control flow, not a regex/keyword scan.
2. **Identify sources**: points where data enters the program from outside the trust boundary (HTTP params, form/body data, environment variables, file reads, deserialized objects, CLI args, third-party API responses).
3. **Identify sinks**: operations whose safety depends on the data reaching them (query execution, shell/process execution, dynamic code evaluation, file path operations, HTML/DOM output, outbound network requests, deserialization, cryptographic calls).
4. **Trace taint along the path** from source to sink, across function calls and **across file boundaries**. This cross-file, cross-function tracing is the core differentiator versus line-local pattern matching. A vulnerability is frequently not contained in one file: user input can enter through a request handler in one module and reach a database query in a completely different one, and the path between them must be walked hop by hop rather than assumed.
5. **Evaluate sanitizers**: determine, for each hop, whether an effective sanitizer, validator, or authorization check sits on the path, and whether it is actually adequate for the specific sink context it precedes (see section 2 above on why this must be checked, not inferred from a function's name).
6. **Only report a finding if a complete, unsanitized, reachable path exists.** Requiring a fully resolved path, as opposed to "contains a risky token," is the core mechanism this methodology uses to keep false positives low relative to legacy/pattern-based approaches, which flag any risky-looking call site regardless of whether it is ever fed attacker-controlled data.

Cross-file/interfile tracing is expected to work for typical statically- and dynamically-typed languages alike, though the practical difficulty of full interfile resolution varies by language (e.g., languages with very dynamic method dispatch make call-graph resolution harder). Where interfile resolution genuinely cannot be completed for a given hop, that gap must be named explicitly and confidence capped accordingly (`../SKILL.md` §4a, §7) rather than silently assumed away.

## 4. False-positive reduction: design principles

This methodology reduces false positives (relative to keyword/pattern-only scanning) through three concrete mechanisms, applied as design principles rather than backed by any specific claimed accuracy number:

- **Requiring a full resolved source-to-sink path**, not a keyword/pattern hit, before a candidate is reported as a confirmed vulnerability.
- **Recognizing effective sanitizers by what they actually do at the relevant sink**, not only by matching a fixed allow-list of sanitizer function names, while still requiring that recognition to be grounded in a checkable rule (section 2), not an assumption.
- **Confirming reachability** before finalizing any finding: unreachable code (dead code, test-only paths, permanently-disabled feature flags, or paths already gated by a prior, effective, non-bypassable check) does not retain a Critical/High rating, and in many cases should not be reported as a confirmed finding at all (`../SKILL.md` §4).

No specific false-positive-rate percentage is asserted by this methodology; any such figure depends heavily on codebase, language, and reviewer diligence, and asserting one without an independently audited benchmark would be a claim this document cannot back. The underlying, defensible design principle is simply: **a finding gated on confirmed reachability produces fewer false positives than one gated only on a pattern match**, and this document's confidence-scoring rule (`../SKILL.md` §7) exists specifically to keep that guarantee mechanical rather than aspirational.

Suppression of a finding that has been triaged as an accepted risk or confirmed false positive should be handled explicitly and durably, e.g., a project-level policy keyed on vulnerability class/CWE/severity/location so a previously-triaged finding does not silently resurface identically on a later pass without a note that it was already reviewed, rather than by quietly omitting it with no record.

## 5. Severity levels

This methodology uses four severity levels: **Critical, High, Medium, Low**, grounded in intrinsic impact (roughly CVSS-aligned: confidentiality/integrity/availability impact and attack complexity). Severity for a first-party code-flow finding is derived from the nature and impact of the specific weakness identified (e.g., an unauthenticated injection-to-RCE pattern rates higher than a low-impact information disclosure), not from a published CVSS score for a catalogued CVE. First-party code-flow findings are not catalogued CVEs, so there is no external score to defer to; the severity judgment has to be made directly against the impact/reachability factors in `../SKILL.md` §6.

## 6. Reachability-weighted severity: layering context on top of raw severity

A raw intrinsic-impact severity rating alone tends to cluster many findings at the same level with no way to rank within it. This methodology layers additional context on top of raw severity, a **reachability-weighted severity** approach, using these factors:

- **Severity level**: the intrinsic, CVSS-aligned impact rating.
- **Exploit maturity**: is this a well-known, easily automated attack pattern, or a theoretical/novel one requiring significant attacker effort?
- **Reachability**: is the vulnerable code flow actually invoked from an externally reachable entry point in this application? This is treated as a first-class part of the detection itself (section 3, step 6), not merely a post-hoc scoring adjustment layered on afterward.
- **Fixability**: is there a known, concrete, verifiable remediation available (see section 7)?
- **Additional weighting factors**: how often the same vulnerable pattern recurs across the codebase, whether the finding sits in a "hot" file (one that is itself an entry point for tainted data, or lies inside an actively-exercised code path), and the sensitivity of the data reachable at the sink (credentials, PII, financial data, infrastructure secrets weighted up).

The stated purpose of this layered approach is to move a team away from "fix everything rated Critical/High" toward "fix what's actually reachable and exploitable first," the same reachability-first philosophy `../SKILL.md`'s Decision Framework (§4) and Severity (§6) sections encode directly.

## 7. Automated remediation suggestion: design principles

Beyond detection, this methodology proposes concrete remediation patches, not just descriptions of the problem. A remediation suggestion should be produced through a process with these properties:

1. **Grounded in the actual finding**: the patch targets the specific vulnerability class and path just traced, not a generic template.
2. **Informed by known-correct resolution patterns for that vulnerability class**: e.g., for SQL injection the correct pattern is parameterization/binding, not escaping; for XSS it is context-aware output encoding at the actual output context; for SSRF it is resolving the hostname and validating the resulting IP, not a pre-DNS-resolution string match; for insecure deserialization it is a schema-validated format, not a try/catch wrapper around the unsafe call (see `../SKILL.md` §7 "Remediation verification" for the full per-class rule).
3. **Validated before being presented**, along at least two axes:
   - **Security integrity**: does the patched code actually eliminate the traced vulnerability, re-checked by re-running the same source-to-sink trace against the patched version and confirming the path no longer resolves?
   - **Functional parity**: does the patch preserve the original behavior for legitimate inputs, without introducing a new defect?
4. **Iterated on failure, not surfaced as a single unverified guess**: if a candidate patch fails either validation axis, the specific failure should be identified and the patch revised, rather than presented anyway with a caveat.
5. **Withheld rather than guessed when verification isn't possible**: if the reviewer cannot articulate concretely why a proposed fix closes the specific attack vector just traced, the correct action is to state that the vulnerability is confirmed but that the correct remediation needs further input, rather than offering an unverified patch (`../SKILL.md` §7, final bullet).

## 8. Language and framework coverage

This methodology's source/sink/sanitizer heuristics (`../SKILL.md` §9) are written to generalize across languages, with explicit worked heuristics currently covering JavaScript/TypeScript/Node.js, Python (Flask/Django), Java/Kotlin (Spring), C#/.NET, Go, and Ruby (Rails), chosen as a representative, actively-maintained set of ecosystems where the source/sink/sanitizer catalog (section 2) is well understood. The same tracing methodology (section 3) applies to any language with a resolvable call graph; extending the heuristics table to an additional language means adding its specific source/sink/sanitizer catalog entries, not changing the underlying tracing approach.

## 9. Vulnerability class → detection pattern → CWE table

| Vulnerability Class | Typical Detection Pattern (source → sink) | Primary CWE(s) | OWASP Top 10 (2021) |
|---|---|---|---|
| SQL Injection | User input concatenated/interpolated into a query string passed to a DB execute call | CWE-89 | A03: Injection |
| NoSQL Injection | User input passed as query operators/object into a NoSQL driver call (e.g., MongoDB `$where`, unsanitized filter objects) | CWE-943 | A03: Injection |
| OS Command Injection | User input passed into a shell/process-exec call (`exec`, `system`, `Runtime.exec`, `subprocess` with `shell=True`) | CWE-78 | A03: Injection |
| Reflected/Stored/DOM XSS | Unescaped user input written into HTML/DOM output or template render | CWE-79 | A03: Injection |
| Server-Side Request Forgery | User-controlled value used to build a URL/host for an outbound server-side request | CWE-918 | A10: SSRF |
| Path/Directory Traversal | User input used to build a filesystem path without canonicalization/containment check | CWE-22, CWE-23 | A01/A03 |
| Insecure Deserialization | Untrusted bytes passed to native deserialization (`pickle.loads`, `ObjectInputStream`, `BinaryFormatter`, `Marshal.load`) | CWE-502 | A08: Software and Data Integrity Failures |
| Hardcoded Secret / Credential | String literal assigned to a variable/field representing an API key, password, or token | CWE-798, CWE-259, CWE-547 | A07 (adjacent) |
| Broken/Missing Authentication | Endpoint or session logic lacking or incorrectly implementing identity verification | CWE-287, CWE-306 | A07: Identification and Authentication Failures |
| Broken Access Control / IDOR | Object lookup by ID without ownership/tenant check tied to the authenticated principal | CWE-862, CWE-863, CWE-639 | A01: Broken Access Control |
| Weak/Broken Cryptography | Use of deprecated algorithms (MD5/SHA1/DES/ECB), insecure randomness, hardcoded keys/IVs | CWE-327, CWE-330, CWE-326 | A02: Cryptographic Failures |
| Sensitive Data Exposure | Logging or storing secrets/PII without protection | CWE-532, CWE-312, CWE-200 | A02/A09 |
| XXE | XML parser configured to resolve external entities on untrusted XML input | CWE-611 | A05 (adjacent) |
| Open Redirect | User-controlled value used directly as a redirect target | CWE-601 | A01 (adjacent) |
| Security Misconfiguration | Debug mode enabled, permissive CORS, disabled TLS verification in production code paths | CWE-16, CWE-489, CWE-295 | A05: Security Misconfiguration |
| Prototype Pollution (JS/TS) | Untrusted keys merged into an object without guarding `__proto__`/`constructor.prototype` | CWE-1321 | A03/A08 |

This table is the detailed reference version; `../SKILL.md` §5 carries the operational quick-reference version. Keep both in sync when either changes. CWE/OWASP references are public standards and are cited directly rather than attributed to any product.

## 10. Workflow integration

Regardless of the specific tooling used to run it, this methodology is designed to fit into these integration points:

- **Editor-time**: real-time, as-you-write feedback with inline explanation, so a security flaw is visible to the author before it is ever committed.
- **PR/MR-time**: an automatic pass over changed lines/files on every pull/merge request, with inline findings before merge (`../SKILL.md` §8, prompt 5).
- **Standalone/CI pass**: a full-repository or full-diff pass runnable on demand or on a schedule, independent of editor or PR integration.
- **Triage/suppression**: a durable way to mark a specific finding (by class, location, or CWE) as an accepted risk or confirmed false positive so it does not silently resurface unexplained on a later pass, without simply deleting the historical record of the decision (see section 4 above).

## 11. Explicit non-goals (recap)

- Does not evaluate third-party/open-source dependency code for known CVEs; that is software composition analysis, a separate discipline using dependency advisory data rather than first-party code-flow tracing.
- Does not scan container base images or OS packages.
- Does not scan infrastructure-as-code templates for misconfiguration.
- Secrets detection is a byproduct of first-party source-level rules (hardcoded-secret patterns in currently-visible source), not a dedicated git-history/commit-scanning capability, and does not include live-credential validation.

## Changelog

Paired with `../SKILL.md`'s own version; bump this file whenever the skill's version bumps for a reason that touches the rationale documented here.

| Version | Change |
|---|---|
| 1.0.0 | Initial research compilation. |
| 1.1.0 | Consolidated research-caveat disclosures into a single upfront note. |
| 1.2.0 | CWE table (§9) covers the full mapping used by the skill's category tables. |
| 1.3.0 | Vendor-neutral rewrite: the document stands on its own rather than describing any single commercial SAST product's architecture, engine, or scoring-feature branding. Sections are organized around design rationale (scope, rule-grounded reasoning, taint-analysis mechanics, false-positive-reduction principles, severity model, reachability-weighted severity, remediation-suggestion process, language coverage, workflow integration). Design principles worth keeping (e.g., "requiring confirmed reachability reduces false positives versus pattern-matching alone") are stated as this methodology's own reasoning rather than attributed to any vendor's claimed numbers. No change to any CWE mapping, vulnerability class, or the vulnerability-class/detection-pattern table (§9). |
