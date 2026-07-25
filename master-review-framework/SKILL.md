---
name: master-review-framework
description: Comprehensive multi-lens code review combining context-graph-based AI PR review and multi-pass verification, deterministic structural pattern analysis, semantic security analysis (cross-file taint SAST), credential-exposure analysis (secret scanning), eight best-practice-synthesized disciplines (accessibility, observability, API design, production readiness, database/data-integrity, threat modeling, testing strategy, CI/CD & release engineering), and a cross-cutting AI-agent-reliability layer, into one deduplicated, prioritized review. Use for full repository or full PR reviews that need to be as thorough as running all thirteen specialist skills together.
---

# Master Review Framework: Multi-Lens Orchestrated Code Review

## 1. Purpose

This skill is an **orchestration layer**, not a sixth independent methodology. It exists to run a full code or PR review the way a mature engineering organization actually does it in practice: not one tool, but several complementary systems whose outputs get merged, cross-checked, and prioritized by someone who understands what each one is good at and where each one is blind.

**Default behavior: every applicable lens runs, in one pass, with no mid-review checkpoint.** When a request implies breadth (see "When to invoke this skill vs. an individual one," directly below), this skill runs all thirteen lenses whose applicability rules are met, straight through to a single merged report. It does not run a subset of lenses and then stop to ask whether to continue with the rest. Repo size changes how deeply each lens runs (the scoping tiers in §7 Phase 1), never whether an applicable lens runs at all, and that depth is decided and disclosed up front, not discovered midway through and used as a reason to pause.

It composes thirteen other skills in this collection: five built around a distinct, independently-developed reasoning discipline of their own, eight synthesized from established best-practice literature where no single reference discipline was the right fit, plus one cross-cutting reliability layer that applies to how all thirteen are executed, not a fourteenth review lens:

**Independent reasoning disciplines:**
- **`context-graph-review`**: context-graph-aware AI reasoning about correctness, business logic, cross-file impact, and PR intent.
- **`multi-pass-verification`**: ticket/intent compliance, review-effort estimation, focused "possible issues" scoping, and a product/PM lens.
- **`structural-pattern-analysis`**: deterministic, AST-based structural pattern matching with explicit severity/confidence per rule.
- **`semantic-security-analysis`**: semantic, cross-file taint tracing for security vulnerabilities, CWE/OWASP-mapped.
- **`credential-exposure-analysis`**: secret scanning with live-credential verification and full git-history coverage.

**Synthesized from best-practice standards:**
- **`accessibility`**: WCAG 2.2 / ARIA Authoring Practices: semantic HTML, keyboard operability, screen-reader compatibility, contrast, focus management.
- **`observability`**: OpenTelemetry conventions / OWASP logging guidance / SRE practice: structured logging, secrets/PII leakage into logs, log injection, tracing/metrics instrumentation.
- **`api-design`**: REST/HTTP semantics, Microsoft/Google API guidelines: resource modeling, breaking-change detection, versioning, pagination/error-response consistency.
- **`production-readiness`**: Twelve-Factor App / Google SRE / resilience patterns: timeouts, retries, circuit breakers, idempotency, concurrency safety, safe rollout.
- **`database-data-integrity`**: ACID/isolation-level theory, expand-contract migration practice: unsafe migrations, transaction-boundary errors, N+1 queries, missing constraints/indexes.
- **`threat-modeling`**: STRIDE / trust-boundary analysis: architecture-level attack-surface review (new endpoints, new external integrations, new admin capabilities), evaluated at design time, not line-level like `semantic-security-analysis`.
- **`testing-strategy`**: test-pyramid shape, test-theater detection, manual mutation-testing reasoning, fuzz-target gaps, flaky-test patterns, missing regression tests.
- **`ci-cd-release-engineering`**: CI/CD pipeline supply-chain risks (e.g. `pull_request_target` misuse), blocking-vs-advisory gate semantics, progressive-rollout/rollback safety, DORA-metric awareness.

**Cross-cutting reliability layer (not a review lens):**
- **`ai-agent-reliability`**: grounding, hallucination-resistance, and tool-routing discipline that governs *how* an AI agent executes any of the above thirteen lenses (or this framework itself): never assert an unread cross-file fact, never invent a spec/rule-id citation, never fabricate a "learning" or "prior finding," disclose tool-verified vs. reasoned-only findings. Apply it continuously throughout every phase below, not as a separate phase; see §7's opening note.

None of the five independent-reasoning-discipline skills meaningfully cover accessibility, operational debuggability, API contract stability, production resilience, data-layer safety, architecture-level threat modeling, test-quality review, or CI/CD pipeline safety. These eight gap skills close that space using mature, independently documented standards rather than guesswork (see each skill's own Purpose section for its specific sourcing). The eight gap skills' own reference docs mark each claim `[Established]` or `[Synthesis]`; consult that distinction directly rather than assuming uniform certainty across a skill's content.

### When to invoke this skill vs. an individual one

Invoke **master-review-framework** when:
- The user asks for a "full review," "comprehensive review," "deep review," "security + quality review," or "review this like a real team would": anything implying breadth across security, correctness, architecture, and maintainability at once.
- The user is reviewing a full repository, a large/high-risk PR, or preparing for a release/audit and wants a single prioritized report rather than five separate outputs.
- The user hasn't specified a narrow lens and the stakes (production code, security-sensitive area, unfamiliar codebase) justify the larger pass.

**Once invoked, this skill runs every applicable lens to completion in a single pass.** Applicability is still filtered by the per-lens rules in Phase 5 (skip `accessibility` if there's no UI, skip `database-data-integrity` if there's no schema/query code, and so on), but every lens that applies runs, and the report covers all of them together. A mid-review "would you like me to also check X?" checkpoint is not a valid way to end this skill's run. There are exactly two legitimate reasons to narrow scope, and both are settled before Phase 2 begins, never discovered partway through and used as grounds to stop:
1. A hard token/time budget stated explicitly up front, by the user or the environment, before the review starts. The scoping tiers in §7 Phase 1 exist so a stated budget can be honored without dropping the cheap, deterministic lenses; they adjust depth, not whether a lens runs.
2. The user's own request is already narrowly scoped (see below), in which case the right tool is the individual skill, not this framework.

Invoke one of the **individual skills directly** instead when the user's ask is narrow and says so:
- "Just check for secrets" / "did I commit any keys" → `credential-exposure-analysis` alone.
- "Run a security SAST pass on this module" → `semantic-security-analysis` alone.
- "Give me a fast structural lint-style pass" → `structural-pattern-analysis` alone.
- "Review this PR for context/correctness/style, not a security audit" → `context-graph-review` alone.
- "Does this PR meet the ticket, what's the review effort" → `multi-pass-verification` alone.
- "Check this UI for accessibility" → `accessibility` alone.
- "Is this change debuggable in production / are we logging the right things" → `observability` alone.
- "Review this new API endpoint's contract" → `api-design` alone.
- "Is this service ready to run in production" → `production-readiness` alone.
- "Review this migration/schema change" → `database-data-integrity` alone.
- "Does this new endpoint/integration open up any new attack surface" → `threat-modeling` alone.
- "Are the tests for this change actually any good" → `testing-strategy` alone.
- "Review this GitHub Actions/CI pipeline change" → `ci-cd-release-engineering` alone.

`ai-agent-reliability` is never invoked alone for a code-review task: it has no review category of its own. It is always active underneath whichever lens(es) are running, in this framework or standalone.

A narrow-lens request answered with the full thirteen-lens machinery is as much a miscalibration as a full-repo audit answered with only one lens; match the tool to the ask. But a full-review request answered with only some of the applicable lenses, on the assumption the user will ask for the rest if they want it, is not a calibration choice: it is an incomplete review reported as though it were complete.

## 2. Why Thirteen Lenses, Not One: How They Compose

No single methodology in this collection covers the full space on its own. Each one is strong exactly where the others are weak:

| Lens | Unique strength | What it catches that the others miss |
|---|---|---|
| **Structural pattern analysis** (deterministic structural) | No hallucination risk: a pattern either matches the AST or it doesn't. Fast, exhaustive, reproducible. | Catches the exact, known-bad shape every time, including cases an LLM might reason past because the surrounding code "looks fine" in context, or might miss on a large diff due to attention limits. Also the only lens with zero false-negative risk *for the specific patterns it's tuned for*. |
| **Semantic security analysis** (semantic taint SAST) | True cross-file/cross-function data-flow tracing from a concrete source to a concrete sink, with CWE/OWASP mapping and reachability-weighted severity. | Complements context-graph review's reasoning specifically for security: context-graph review reasons about *whether a human would care*, taint tracing proves *whether the vulnerability is actually exploitable* via an unbroken tainted path. Use taint tracing to verify a security hypothesis context-graph-based reasoning raises but can't fully substantiate from diff context alone. |
| **Credential exposure analysis** (secret verification) | The only lens that can convert "this looks like a secret" into "this is confirmed live and exploitable right now" via provider API verification, and the only one that scans full git history by default, not just the working tree. | No amount of LLM reasoning or static pattern matching can tell you whether a leaked credential is still active; that requires an actual authentication attempt against the issuing provider. This is the load-bearing lens for turning a Critical-severity *guess* into a Critical-severity *fact*, and for catching secrets that were removed from HEAD but still live in history. |
| **Context-graph review** (context-graph AI reasoning) | Reads the whole repo graph, PR intent, and team review-conventions memory; reasons like a senior engineer about correctness, cross-file contract breakage, and whether something *actually matters* to a human reviewer. | Catches business-logic bugs, broken implicit contracts, and "this technically works but is wrong for this domain" issues that no deterministic pattern or taint trace can express; these require understanding intent, not just structure. Also the primary source of narrative context (what changed and why) that gives every other lens's findings meaning. |
| **Multi-pass verification** (ticket compliance + effort scoring) | Adds a product/PM lens: does the change do what was asked, is the PR appropriately scoped, how much reviewer effort does it warrant. | No static or security tool has any concept of "intent" as defined by a ticket; only an LLM reading the ticket and the diff together can tell you the code is technically clean but doesn't solve the stated problem, or solves more than was asked (scope creep). Also the source of the effort-to-review / effort-to-fix signal that shapes the roadmap in §9. |
| **Accessibility** (WCAG/ARIA) | Only lens that reasons about the end user experience of people using assistive technology; no security or correctness tool has any concept of screen-reader semantics or focus order. | Catches UI code that is functionally and securely "correct" but unusable for a real segment of users (missing labels, keyboard traps, insufficient contrast), none of which any other lens is looking for at all. |
| **Observability** (OTel/SRE) | Only lens that reasons about what happens *after* deploy: can an on-call engineer actually debug this from the logs/metrics/traces it emits. | Catches missing correlation IDs, secrets/PII leaking into logs, and silent failure paths with no signal: issues invisible in a diff review focused on whether the code is "correct," since the code can be perfectly correct and still be a black box in production. |
| **API design** (REST/HTTP semantics) | Only lens that reasons about the contract as a promise to external consumers over time, not just whether this diff's code is internally consistent. | Catches breaking changes to a public/internal contract (removed field, tightened validation, changed status code) that pass every other lens cleanly because the code within the service is entirely correct; the defect is only visible from the consumer's side. |
| **Production readiness** (12-factor/resilience) | Only lens that reasons about failure modes of dependencies and infrastructure the code will run under: timeouts, retries, idempotency, config externalization. | Catches code that is functionally correct in the happy path and passes a security/quality review cleanly, but will cascade-fail, double-charge, or hang forever the first time a downstream dependency is slow or unavailable. |
| **Database/data-integrity** (ACID/migrations) | Only lens that reasons about persisted-data safety and migration-time locking behavior, not just query correctness in isolation. | Catches a migration that will lock a production table for an hour, or a missing constraint that lets bad data in, even though the application code reading/writing that data looks completely fine. |
| **Threat modeling** (STRIDE/trust boundaries) | Only lens that asks "what new door did this change open" at the architecture level, independent of whether any specific line is exploitable. | Catches a new webhook receiver with no signature check, or a new admin capability with no elevation-of-privilege review, even when every individual line of code is clean: `semantic-security-analysis`'s taint tracing has nothing to trace because there's no vulnerable *line*, only a missing *control*. |
| **Testing strategy** (test-pyramid/mutation reasoning) | Only lens that judges whether the tests accompanying a change actually verify behavior, rather than just existing or passing. | Catches "test theater" (assertion-free tests, tautological mocks) and missing regression tests for bug fixes; a change can pass every other lens and still ship with tests that would never have caught the bug being fixed. |
| **CI/CD & release engineering** (pipeline/rollout safety) | Only lens that reviews the delivery mechanism itself (the pipeline definition and rollout plan) rather than the application code the pipeline delivers. | Catches a `pull_request_target`-with-untrusted-checkout supply-chain hole, an unpinned third-party Action, or a risky change going to 100% of traffic with no staged rollout, none of which live in application source at all. |

**The composition principle**: deterministic lenses (structural pattern analysis, credential-exposure verification) establish *ground truth* with near-zero hallucination risk; semantic/taint lenses (semantic security analysis) establish *reachability and exploitability*; AI-contextual lenses (context-graph review, multi-pass verification) establish *intent, business relevance, and cross-file/human judgment*; the eight best-practice-synthesized lenses (accessibility, observability, API design, production readiness, database/data-integrity, threat modeling, testing strategy, CI/CD & release engineering) each establish *a distinct dimension of "will this actually work well for the people and systems depending on it"* that the other lenses structurally cannot see because it isn't a correctness, security, or intent question. `ai-agent-reliability` establishes none of these dimensions itself (it's the discipline that keeps every other lens's output actually grounded in code the agent verified rather than plausible-sounding invention. Run the review lenses in the order in §7 so later, more expensive/subjective passes can be grounded by earlier, cheaper/objective ones)and so contextual reasoning is verifying and enriching deterministic hits rather than re-discovering them from scratch.

## 3. Unified Category Taxonomy

Every finding must be tagged with exactly one primary category (secondary/cross-cutting tags are allowed but one category owns the finding for reporting purposes):

1. **Security**: general security weaknesses not covered by a more specific category below.
2. **Architecture**: structural/design-level issues: poor separation of concerns, layering violations, tight coupling, wrong abstraction level.
3. **Code quality**: general craftsmanship: readability, unnecessary complexity, duplicated logic.
4. **Maintainability**: long-term cost/risk: dead code, magic numbers, inconsistent patterns, poor modularity.
5. **Performance**: inefficiency: N+1 queries, unbounded loops, unnecessary recomputation, blocking calls on hot/async paths.
6. **Scalability**: behavior under growth: unbounded memory/connections, missing pagination, single-instance assumptions, lack of horizontal-scale readiness.
7. **Reliability**: resilience under failure: missing retries/timeouts, unhandled edge cases, single points of failure.
8. **Bug detection**: concrete correctness defects: logic errors, off-by-ones, race conditions, wrong conditionals.
9. **Business logic**: code that is syntactically fine but implements the wrong rule, wrong calculation, or violates a domain invariant.
10. **Error handling**: swallowed exceptions, missing error propagation, unhelpful error messages, unhandled promise rejections.
11. **Testing**: missing coverage, test-theater, brittle/flaky tests, no regression test for a fixed bug (see `testing-strategy`'s own finer-grained taxonomy for test-pyramid-shape and fuzz-gap findings specifically).
12. **Documentation**: missing/outdated docstrings, README drift, undocumented breaking changes.
13. **Naming**: unclear, misleading, or inconsistent identifiers.
14. **Code smells**: recognizable anti-patterns (god objects, shotgun surgery, feature envy, long parameter lists).
15. **Complexity**: high cyclomatic/cognitive complexity, deeply nested conditionals, functions doing too much.
16. **Secrets/Credentials**: hardcoded or leaked keys, tokens, passwords, connection strings (see `credential-exposure-analysis`'s verification tiers, §4, and the Phase 4 scan procedure, §7).
17. **API security**: auth/input handling specific to API surfaces: missing rate limiting, mass assignment, verb/method confusion, unsafe deserialization of API payloads.
18. **Authentication**: identity verification flaws: missing/broken login checks, session fixation, weak credential handling.
19. **Authorization**: access-control flaws: missing permission checks, IDOR, privilege escalation, tenant-isolation breaks.
20. **Input validation**: unvalidated/unsanitized data crossing a trust boundary (the general case; injection-specific instances also get a Security tag).
21. **Dependency risks**: vulnerable, unpinned, or unmaintained third-party packages; risky version bumps.
22. **Configuration mistakes**: insecure defaults, debug mode in production, permissive CORS, missing security headers.
23. **Infrastructure issues**: IaC/container misconfiguration touched by the change (Dockerfile, Terraform, K8s manifests). CI/CD pipeline-definition risks specifically (untrusted-checkout patterns, unpinned Actions, gate-bypass) are owned by `ci-cd-release-engineering`; tag those there first, roll up to this category for the merged report.
24. **Technical debt**: deliberate or accumulated shortcuts with a known future cost, distinct from an active bug.
25. **Developer experience**: friction for future contributors: confusing setup, poor local ergonomics, unclear extension points; reported only when directly touched by the change under review.
26. **Accessibility**: WCAG/ARIA violations: missing labels, keyboard-inoperable controls, insufficient contrast, broken focus order, screen-reader incompatibility.
27. **Observability**: missing/incorrect structured logging, absent correlation IDs, no metrics/tracing on a critical path, secrets or PII leaking into logs, silent failure with no operational signal.
28. **Production readiness**: missing timeouts/retries/circuit breakers, non-idempotent operations on retryable paths, unsafe concurrency, hardcoded config that should be externalized, unsafe rollout/rollback.
29. **Database/data-integrity**: unsafe/locking migrations, missing constraints, transaction-boundary errors, N+1 queries, missing/incorrect indexes.
30. **Trust boundary / attack surface**: a new or weakened trust-boundary crossing itself (new externally-reachable endpoint, new external integration/webhook, new file-upload/deserialization path, new admin capability, a data-sensitivity escalation) as identified by `threat-modeling`, distinct from a specific exploitable line (that's Security/Injection-family categories above); this category exists for the "a door was opened with no lock on it" observation even when no single line is independently vulnerable.
31. **CI/CD & release safety**: pipeline supply-chain risk (untrusted-checkout patterns, unpinned third-party Actions, secrets exposed to fork PRs, overly broad token permissions), unsafe rollout (no staged/canary path for a high-risk change), untested rollback, as identified by `ci-cd-release-engineering`.

This taxonomy is a superset of all thirteen source vocabularies (`context-graph-review`'s Bugs/Security/Performance/Reliability/API-Contract/Maintainability/Style/Docs/Tests/Dependencies; `multi-pass-verification`'s Possible-bugs/Security/Best-practices/General/Ticket-compliance/Tests/PR-hygiene; `structural-pattern-analysis`'s security/correctness/best-practice/maintainability/performance/portability; `semantic-security-analysis`'s CWE-mapped vulnerability classes; `credential-exposure-analysis`'s secret categories; plus the accessibility/observability/api-design/production-readiness/database-data-integrity/threat-modeling/testing-strategy/ci-cd-release-engineering skills' own category tables): map any source-specific label to the closest entry above rather than inventing new categories per review. `ai-agent-reliability` contributes no category of its own; a grounding/hallucination-resistance failure in the review process itself is not a finding *about the code under review* and is never reported in the §9 report, since it's a discipline the reviewer applies silently while producing every other category's findings.

"API security" (17) is the security-specific slice of API-surface issues (auth, rate limiting, mass assignment). General contract/versioning/consumer-breakage issues from the `api-design` skill belong under a more specific read of Architecture (2) or Reliability (7), depending on the failure mode, tagged secondarily with that skill's own finding category. When a review is specifically running the `api-design`, `observability`, `production-readiness`, `database-data-integrity`, `threat-modeling`, `testing-strategy`, or `ci-cd-release-engineering` lenses, consult that sibling skill's own finer-grained category table (wherever it currently lives in that skill's document; do not hardcode a section number here, since sibling skills version independently) for the finer-grained tag, then roll up to this taxonomy's 31 categories for the merged master report.

**Tie-break rule when a finding plausibly fits more than one specific category.** "One category owns the finding" (above) is a rule, not just an aspiration: apply it mechanically:

1. If one candidate category is **Security (1)**, it never wins a tie: Security is explicitly the residual bucket ("not covered by a more specific category below"); a more specific category always outranks it.
2. Otherwise, tag by **root cause, not by surface or consequence**: ask "what single code change would eliminate this finding?" and pick the category that names *that* change. Example: an API endpoint trusts a client-supplied `user_id` field to decide whose record to return, with no ownership check (the fix is "add an ownership check," which is Authorization (19), not Input validation (20) (no malformed input is involved) and not API security (17) (17 is reserved for API-surface-specific mechanics like rate limiting/mass-assignment/verb confusion)a missing ownership check is an authorization defect that merely happens to be reachable via an API).
3. If the root-cause test still yields two equally valid categories (rare, e.g., a single defect that is simultaneously "missing auth check" and "missing input validation" because the same missing guard would have caught both), pick the category whose definition text names the concrete mechanism most specifically, and record the other as a secondary tag. Never split one root cause into two primary-category findings; that violates §6.3.
4. When genuinely torn between two categories after applying 1–3, default to the **narrower/more specific** of the two (e.g., Authentication (18) over Security (1); API security (17) over Architecture (2)), since specificity is more useful to a reader filtering the §9 Category Reports than generality.

## 4. Unified Severity Model

Use exactly five tiers for every finding, regardless of which lens produced it:

| Unified tier | Definition | Blocks merge? |
|---|---|---|
| **Critical** | Will cause data loss, a security breach, an outage, or is a confirmed-live leaked credential. Exploitable now or breaks core correctness unconditionally. | Yes, always. |
| **High** | Likely real bug or meaningful security weakness under plausible/realistic conditions; well-formed secret pattern with unconfirmed live status; broken auth/authz on a reachable path. | Yes, in most cases. |
| **Medium** | Real, narrow-impact issue, or a significant maintainability/architecture problem; best-practice/compliance violation; unverified-generic secret match. | Should fix before merge or track explicitly if deferred. |
| **Low** | Legitimate but minor improvement: non-blocking correctness/quality issue, missing test for a rare edge case, unclear naming. | No, optional. |
| **Informational** | Observation, nitpick, or positive-pattern note with no action required to merge: style preference, alternative phrasing, filtered/placeholder secret, "worth knowing" context. | No. |

**"Blocks merge?" is a design intent, not a wired CI mechanism.** This framework doesn't itself have merge-gate authority; that requires actual pipeline configuration. `ci-cd-release-engineering` owns the canonical severity-to-gate-behavior mapping (its own severity-definitions section) that a real CI setup should implement; this table's "Blocks merge?" column is the policy that mapping is built to enforce. When both this framework and `ci-cd-release-engineering` are in scope, defer to its table for exact gate wiring and cite it rather than restating gate mechanics here.

### Reconciling the five source vocabularies

| Source | Their scale | Maps to unified tier |
|---|---|---|
| `context-graph-review` | Critical | Critical |
| | Major | High |
| | Minor | Medium or Low, tie-break by impact: if the fix, left undone, would ship a real defect a user could hit, use Medium; if it's a pure quality/style preference, use Low |
| | Observation | Informational |
| `multi-pass-verification` | Critical | Critical |
| | High | High |
| | Medium | Medium |
| | Low | Low or Informational (style-only → Informational) |
| `structural-pattern-analysis` | ERROR (≈ current-platform Critical/High) | Critical or High, derived from that skill's own likelihood × impact guidance: high likelihood + high impact → Critical; otherwise High |
| | WARNING (≈ Medium) | Medium |
| | INFO (≈ Low) | Low |
| `semantic-security-analysis` (reachability-weighted severity) | Critical | Critical |
| | High | High |
| | Medium | Medium |
| | Low | Low |
| `credential-exposure-analysis` | Critical–Verified/Active | Critical |
| | Critical–Historical, plausible-live | Critical |
| | High–Unverified well-formed | High |
| | Medium–Unverified generic/entropy | Medium |
| | Low/Informational–Filtered placeholder | Informational |
| `multi-pass-verification` effort estimate (1–5) | *(not a severity; see below)* | Carried separately as **Estimated effort**, never substituted for severity |

**Effort and severity are independent axes.** A trivial one-line fix can be Critical (rotate a leaked key); a large refactor can be Low (a nice-to-have architecture cleanup). Never let effort-to-fix silently downgrade severity; report both.

## 5. Confidence Scoring (0–100%)

Every finding gets a single confidence score, independent of severity, expressed as a percentage so scores from different lenses can be combined arithmetically (see §6):

| Band | Range | Meaning | Source-lens equivalents |
|---|---|---|---|
| **Confirmed** | 90–100% | Directly proven: a verified-live credential, a fully traced unsanitized source-to-sink path with confirmed reachability, an exact deterministic pattern match on unambiguous code. | `credential-exposure-analysis` Verified; `semantic-security-analysis` High confidence with confirmed reachability; `structural-pattern-analysis` HIGH confidence exact match; `context-graph-review` "this will break" grounded claims. |
| **High** | 70–89% | Strong evidence, one plausible gap in visibility (e.g., a sanitizer's effectiveness assumed from a well-known safe framework default, a call site not fully enumerated but pattern strongly suggests risk). | `semantic-security-analysis` Medium confidence; `structural-pattern-analysis` MEDIUM; `context-graph-review` Medium confidence; `multi-pass-verification` High-confidence suggestion. |
| **Moderate** | 40–69% | Plausible and worth surfacing, but real uncertainty remains: pattern-matched without full taint confirmation, generic-entropy secret match, business-logic concern inferred from partial context. | `credential-exposure-analysis` Unverified generic/entropy; `semantic-security-analysis` Low confidence; `structural-pattern-analysis` LOW confidence broad pattern; `context-graph-review` Low confidence/question. |
| **Low** | 15–39% | A hunch or weak signal, worth a one-line mention, never a blocking claim. | `multi-pass-verification` Low confidence hunch not otherwise dropped. |
| **Speculative** | 1–14% | Should almost always be dropped rather than reported; only keep if the potential impact is severe enough that even a small chance of being real justifies a flagged, clearly-hedged mention. | N/A |

State the numeric confidence and a one-clause reason in every finding (§8 schema, "Confidence score" field); never leave it implicit in tone.

## 6. Deduplication Strategy: Corroboration, Not Noise

Because five methodologies scan the same code, the same underlying issue will often surface from more than one lens. The goal is **one finding, cited by all lenses that caught it**, with confidence *increased* by corroboration, never separate near-duplicate entries.

### 6.1 Recognizing the same underlying issue

Two candidate findings are the same underlying issue when they share:
- **The same location**: same file, and overlapping line range or the same function/symbol, and
- **The same root cause**: not just the same category, but the same specific defect (e.g., "this exact string literal is a hardcoded credential," not merely "both are Security findings in this file").

Common corroboration patterns to actively look for:
- A **hardcoded secret** flagged by both `credential-exposure-analysis`-style scanning (pattern/entropy match, possibly verified live) and `semantic-security-analysis`/`structural-pattern-analysis`-style hardcoded-credential detection (CWE-798 structural match). → Merge into one Secrets/Credentials finding; cite both methodologies; if `credential-exposure-analysis`-style verification confirmed it live, that dominates the severity (Critical) regardless of what the other lens alone would have assigned.
- An **injection vulnerability** flagged by `structural-pattern-analysis`-style structural pattern match (raw SQL concatenation shape) and `semantic-security-analysis`-style taint trace (confirmed source-to-sink path). → Merge; the taint trace upgrades confidence to Confirmed even if the structural match alone would only justify High.
- A **missing authorization check** flagged by `context-graph-review`-style contextual reasoning ("this route reads another user's data with no ownership check, which looks wrong given the rest of this API's pattern") and `structural-pattern-analysis`-style missing-guard structural sweep. → Merge; the structural sweep proves the guard is genuinely absent (not just missed in review), the contextual reasoning proves it's exploitable business impact, not a false structural alarm.
- A **scope-creep / ticket-noncompliance** finding from `multi-pass-verification`-style ticket-compliance checking that also shows up as an unexplained/unrelated hunk in `context-graph-review`-style cohort analysis. → Merge into one PR-hygiene finding.

### 6.2 How to merge

1. Pick the **highest severity** among the corroborating findings as the merged severity (a confirmed-live secret is Critical even if a structural scan alone would have called it Medium).
2. **Increase confidence**, don't average it: two independent methodologies agreeing is stronger evidence than either alone. Concrete rule, so two independent implementers land on the same number: take the **higher** of the two source confidence scores as the floor, then **move up one full confidence band** from that floor (§5) if both contributing methodologies are independently at Moderate confidence (40%) or above; if either contributing methodology is below Moderate (i.e., Low or Speculative), do not bump a band: corroboration involving a weak signal isn't strong evidence, so just take the higher of the two scores as-is. Confirmed (90–100%) is the ceiling regardless of how many methodologies corroborate. Example: a Moderate-confidence (55%) structural match plus a Confirmed-confidence (95%) taint trace: floor is 95% (already Confirmed, both ≥Moderate), so it stays Confirmed, citing corroboration as the reason it's at the high end of that band. A second example: a High-confidence (75%) structural match plus a High-confidence (80%) contextual read, both ≥Moderate. Floor is 80% (High), so bump one band to Confirmed (report at 90%, the band floor), noting corroboration as the reason for the promotion.
3. List **all contributing methodologies** in the finding's "Which methodology(ies) detected it" field (§8): this is itself valuable signal to the reader about how solid the finding is.
4. Keep a single "Evidence" section that includes the distinct evidence each lens contributed (e.g., the entropy/verification detail from the secret scan *and* the CWE/data-flow detail from the SAST scan) rather than duplicating narrative.

### 6.3 What is NOT a duplicate

Don't over-merge. Two findings in the same file/function are **separate** findings if the root cause differs, even if the category matches, e.g., a missing authorization check and a separate SQL-injection risk in the same handler are two findings, not one, even though both are "Security" in the same function. When in doubt, ask: "if I fixed one, would the other still exist?" If yes, they're separate.

### 6.4 Resolving Contradictory Cross-Lens Recommendations

Corroboration (§6.1–6.2) is two lenses *agreeing*. This subsection covers the opposite and more dangerous case: two lenses independently examining the same code produce **mutually exclusive recommendations**: applying one straightforwardly makes the other's concern worse, not just "different framings of the same issue." This is a distinct failure mode from a duplicate and must never be silently resolved by picking whichever lens ran last or whichever finding sounds more authoritative.

**Recognizing a genuine contradiction** (not just two findings in the same area): the two recommendations share a location, and applying recommendation A as literally stated would defeat, undo, or actively worsen the concern behind recommendation B (or vice versa) (not merely that they address different aspects of the same code. Canonical example: `production-readiness` flags a missing retry on a payment-capture call and recommends adding one; `database-data-integrity` (or `semantic-security-analysis`/`context-graph-review`-style reasoning about the same call) flags that the operation is not idempotent)a bare retry on transient failure can double-charge the customer. Recommendation A ("add a retry") and recommendation B ("this write must not be retried as-is") are in direct tension at the same call site.

**Resolution procedure, applied during Phase 7, before scoring:**

1. **Never silently pick a side.** Do not report only the higher-severity lens's recommendation and drop the other; that hides a real engineering tradeoff from the reader, who is the one who has to actually resolve it.
2. **Report it as one finding, not two**, tagged with both contributing methodologies and a title that names the tension itself (e.g., "Retry recommended on payment capture without idempotency guarantee"), using the standard §8 schema; this is a normal finding, not a special report section.
3. **Determine whether the conflict is resolvable by sequencing rather than by choosing.** Most real instances are: the safety-establishing recommendation must land first, and the resilience/availability recommendation becomes safe to apply only after it does. State that sequencing explicitly in the "Recommended fix" field (§8 field 12) instead of endorsing either lens's fix in isolation, e.g., "Add an idempotency key (or equivalent dedupe check) to the capture call first; only once that exists is it safe to add the retry `production-readiness` correctly identifies as missing." If no such sequencing resolves it (a genuine either/or tradeoff with no safe combined path), say so explicitly and present both options with their respective risk, rather than forcing a false resolution.
4. **Use "Potential regressions from the fix" (§8 field 16) to carry the *other* lens's concern.** This is precisely what that field is for: applying recommendation A naively regresses concern B. Never leave this field generic ("none identified") when a known cross-lens conflict exists at that location.
5. **Severity is the higher of the two** (consistent with §6.2's merge rule for corroboration): a contradiction where one side is Critical (e.g., financial double-charge risk) is reported as Critical even if the other side's recommendation alone would only be Medium (e.g., a resilience best-practice gap).
6. This is a distinct dedup outcome from both §6.2 (merge, confidence increases) and §6.3 (stay separate, unrelated root causes): a genuine contradiction merges into **one** finding like §6.2, but confidence in the *combined recommendation* is not increased by corroboration logic; score confidence on each lens's underlying observation independently, since the two lenses are correct about different, conflicting things, not corroborating the same claim.

## 7. End-to-End Review Workflow

Run these phases in order. Later phases consume and enrich earlier phases' output rather than re-deriving it from scratch.

**Standing overlay: `ai-agent-reliability` applies to every phase below, not as its own step.** Before treating any candidate finding from any phase as final, apply its grounding rules: every claim must cite the exact quoted code it concerns (never a paraphrase); every cross-file claim must name the actual call site located (never assume one exists because it "should" be there); never state a specific CWE/OWASP/rule-id/spec-attribute-name unless genuinely certain (say "verify against current spec" instead of guessing); never fabricate a "prior finding" or "team convention" from pattern-matching alone; disclose whether a finding came from an actually-invoked tool (real Semgrep CLI, an MCP-exposed analyzer) or unaided reasoning. This is a discipline applied continuously, exactly like the False-Positive Discipline in §10; both govern *how* every phase's output gets produced, not *what* gets reviewed.

### Phase 1: Repo / architecture understanding
- Establish scope: full repo, PR/diff, or specific paths. Identify language(s), frameworks, and the project's own conventions (linter configs, CLAUDE.md/AGENTS.md-equivalent guidance, `best_practices.md`, existing CI checks).
- Build the `context-graph-review`-style context graph: for a PR, map every changed symbol to its other usages; for a full-repo review, map the major module boundaries and their dependency directions.
- Read any linked ticket/issue/PRD (`multi-pass-verification`-style) to establish stated intent before judging the code against it.
- Note what's already enforced by existing tooling (linters, type-checkers, CI-gated SAST); don't re-derive checks another system already owns, defer to it, and stay silent unless it's failing.

**Scoping tier: this framework decides its own depth up front and discloses it, before running Phase 2 onward.** The tiers below are how the full review adapts to repo size while still running every applicable lens; they are not a menu of excuses to stop partway through and ask permission to continue.

| Repo/diff size | Strategy |
|---|---|
| Small diff (roughly under ~500 changed lines, or a targeted PR) | Run all nine phases exhaustively over the full changed surface plus its direct callers/callees. No sampling. |
| Medium repo/PR (multi-thousand-line diff, or a service-sized repo) | Run Phases 2–4 (structural, taint, secrets) exhaustively: they're cheap and deterministic, never sample them. Run Phase 5 (discipline-specific) and Phase 6 (AI-contextual) over every changed file plus one hop of blast radius; sample further only if a single phase would otherwise exceed the available token/time budget. |
| Large repo/monorepo audit (full-repo review, not diff-scoped) | Phases 2–4 still run exhaustively across the whole repo; they scale near-linearly and are the cheapest source of ground truth. For Phases 5–6, apply risk-weighted module sampling, decided and disclosed up front rather than discovered midway through: prioritize modules that are internet-facing, handle auth/payments/PII, have the highest churn (recent commit frequency), or already have open Critical/High findings from Phases 2–4. Name in the report which modules were sampled and which were skipped, and never silently truncate: an unreviewed module is reported as "not reviewed this pass," not omitted. |

There is no unlimited-budget assumption: Phases 2–4 are the exhaustive, low-cost backbone precisely so a token/time-constrained large-repo audit still gets full deterministic + security + secret coverage even when the expensive contextual passes (5–6) must be sampled.

**Multi-repo / multi-service reviews.** When a single logical change spans several repositories (e.g., a contract change to a shared API plus its two consumer services, or a monorepo-adjacent set of linked PRs), treat scope as the union of the changed surfaces, not each repo in isolation, and do the following explicitly rather than running the framework once per repo and stapling the outputs together:
- State the set of repos/PRs in scope in the report's Executive Summary before any findings, so the reader knows the review's actual boundary.
- Run Phases 2–4 per repo (they're structural/local and don't benefit from cross-repo context), but build **one shared Phase 1 context graph** that includes the cross-repo contract surface (shared OpenAPI/proto/schema, shared ticket) so Phase 6's contextual reasoning can catch a producer/consumer mismatch that no single-repo pass would ever see (e.g., repo A's `api-design` pass and repo B's `production-readiness` pass each look clean in isolation, but repo A removed a field repo B's client still reads).
- Apply §6 dedup and §6.4 conflict resolution **across repo boundaries**, not just within one repo: a corroboration or a contradiction between a finding in repo A and a finding in repo B is exactly as real as one within a single file, and is often the whole reason a multi-repo review was requested instead of two independent single-repo ones.
- In the §9 Category Reports, sub-group by repo/service within each category when the finding count makes an undifferentiated list hard to act on, but keep the §9 Detailed-Findings-by-Severity ordering unified across all repos in scope: a Critical in repo B is not less urgent than a Critical in repo A just because repo A was reviewed first.

### Phase 2: Static / structural pass (`structural-pattern-analysis`-style)
- Run the deterministic structural sweep: dangerous-sink enumeration, missing-guard sweep, deprecated/unsafe-API sweep, correctness anti-patterns (see the `structural-pattern-analysis` skill's own pass structure; do not hardcode its section number here, since it versions independently. Prefer invoking the real `semgrep` CLI/MCP tool when available, per that skill's own real-tool-first behavior).
- Every hit gets a rule-id-style name, category, severity, and confidence immediately: this pass is cheap and exhaustive, run it early so later passes can reference its findings instead of re-discovering the same shapes.

### Phase 3: Security / taint pass (`semantic-security-analysis`-style)
- For every source/sink pair not already resolved by Phase 2's structural findings, run full source-to-sink taint tracing across function and file boundaries.
- Confirm reachability for every candidate before finalizing severity.
- Cross-reference against Phase 2: a `structural-pattern-analysis`-style structural hit that this phase can trace end-to-end gets upgraded to Confirmed confidence (§6.2).

### Phase 4: Secret scan pass (`credential-exposure-analysis`-style)
- Scan working tree and full git history (not just HEAD) for credential patterns and generic high-entropy strings.
- Attempt verification wherever a safe check is feasible; classify every result Verified/Unverified/Unknown/Filtered, and never leave verification status implicit.
- Cross-reference against Phases 2–3: a hardcoded-credential structural/taint finding and a `credential-exposure-analysis`-style pattern match on the same literal get merged per §6.

### Phase 5: Discipline-specific passes (accessibility / observability / API design / production readiness / database-data-integrity / threat modeling / testing strategy / CI-CD & release engineering)
- Only run each of these when the diff/repo actually touches that surface: skip `accessibility` if no UI code changed, skip `database-data-integrity` if no schema/migration/query code changed, skip `threat-modeling` unless a new/weakened trust boundary is actually being introduced (see that skill's own trigger condition; it should fire rarely), skip `ci-cd-release-engineering` if no pipeline/workflow file, release process, or deploy configuration changed, and so on. Running a discipline pass over code it has nothing to say about produces no findings and wastes effort, not a false negative.
- Apply each relevant skill's own workflow and heuristics in full (see that skill's own document for its specific pass structure; do not hardcode its section numbers here, since sibling skills version independently of this framework). These are heuristic/standards-based passes, not AI-contextual judgment, so run them alongside Phase 2's structural sweep in spirit: concrete, checklist-driven, low-hallucination-risk.
- `testing-strategy` specifically should run whenever the diff adds/modifies tests, adds behavior with no accompanying test change, fixes a bug (check for a regression test), or touches input-parsing/deserialization/protocol-handling code (check for fuzz/property-based coverage): all four are its trigger conditions, not just "tests were touched."
- Cross-reference against Phases 2–4 where relevant. For example, a hardcoded config value flagged by `production-readiness` may be the same literal a secret scan already caught (apply §6 dedupe); a `threat-modeling` finding about a new webhook with no signature check may corroborate or contradict a `production-readiness` finding about that same webhook's retry behavior (check §6.4).

### Phase 6: AI contextual / business-logic pass (`context-graph-review` + `multi-pass-verification`-style)
- Now that deterministic and discipline-specific ground truth exists (Phases 2–5), run the higher-judgment passes: correctness/business-logic reasoning, cross-file contract-breakage checking, ticket/intent compliance, focused-PR assessment, test-coverage-vs-behavior-change checking.
- This phase is explicitly informed by Phases 2–5's findings, e.g., when reasoning about a flagged sink, use the taint trace from Phase 3 as grounding rather than re-guessing exploitability from scratch.
- This is also where categories with no deterministic or standards-checklist signature at all get covered: architecture, maintainability, code smells, complexity, naming, documentation, business logic, developer experience.

### Phase 7: Cross-reference & dedupe
- Apply §6: identify every pair/group of findings across all phases sharing location + root cause, merge them, upgrade confidence, list all contributing methodologies.
- Also actively check for the opposite pattern: two lenses at the same location whose recommendations conflict rather than corroborate (§6.4). Resolve per that procedure before scoring; this check is easy to skip because it requires looking for disagreement, not just overlap, so do it as a deliberate pass, not incidentally.
- Re-scope: drop anything that turned out to be already covered by existing project tooling (Phase 1), a documented placeholder/example (`credential-exposure-analysis`-style filtering), a framework-guaranteed-safe pattern (`semantic-security-analysis`-style), or a previously-dismissed team preference/learning (`context-graph-review`-style).

### Phase 8: Score & prioritize
- Assign final unified severity (§4) and confidence (§5) to every surviving finding.
- Compute category scores (0–100) for the executive summary (§9) using the mechanical point-deduction formula in `reference/methodology.md` §3: start each category at 100, subtract a fixed point value per finding weighted by that finding's confidence band, floor at 0. Do not improvise a different weighting; the formula exists precisely so two independent runs against the same repo land on comparable numbers. In brief: Critical −25, High −12, Medium −5, Low −1.5 per finding, each multiplied by the confidence-band midpoint (Confirmed 1.0 / High 0.8 / Moderate 0.55 / Low 0.27 / Speculative 0.08); Informational findings don't subtract but ≥3 in one category gets a one-line under-investment note. Mark a category "N/A, not assessed" rather than defaulting it to 100 when the change genuinely didn't exercise it. Category scores are directional signals for prioritization, not a certified audit metric; state this explicitly in the report.
- Attach `multi-pass-verification`-style effort-to-fix and `context-graph-review`-style effort/tradeoff framing to each finding.

### Phase 9: Report
- Assemble the full report per §9. Lead with the executive summary, then detailed findings by severity, then category reports, then positive findings, then the roadmap.

## 8. Finding Schema

Report **every** finding using this exact schema, no field is optional; write "None identified" or "N/A" explicitly rather than omitting a field:

1. **Title**: one-line, specific, names the defect (not "Security issue," but "Unsanitized `user_id` reaches raw SQL query in `getOrder`").
2. **Description**: 2–4 sentences: what's wrong, in plain language.
3. **Category**: exactly one primary category from §3 (plus optional secondary tags).
4. **Severity**: one of Critical/High/Medium/Low/Informational (§4), with a one-clause justification.
5. **Confidence score**: 0–100% (§5), with a one-clause reason.
6. **Affected files/functions**: precise file paths, line numbers, and function/symbol names.
7. **Why it matters**: concrete consequence if unaddressed (business, security, reliability, or user impact, not generic).
8. **How it was detected**: which phase/technique found it (structural match, taint trace, secret verification, contextual reasoning, ticket-compliance check, etc.).
9. **Which methodology(ies) detected it**: e.g., "structural-pattern-analysis-style structural match + semantic-security-analysis-style taint trace (corroborated)" or "context-graph-review-style contextual reasoning only."
10. **Evidence**: the actual code snippet(s), the traced data-flow path (source → hop → sink), the verification result, or the specific ticket clause not satisfied: whatever concretely grounds the claim.
11. **Potential impact**: what an attacker/user/on-call engineer would actually experience if this fires in production.
12. **Recommended fix**: a specific, actionable remediation, not "sanitize input."
13. **Example implementation**: an actual before/after code snippet showing the fix, when feasible; if not feasible (e.g., an architectural finding), describe the concrete first step.
14. **Estimated effort**: Trivial (<5 min) / Small (<30 min) / Moderate (needs design thought or a follow-up PR) / Large (needs discussion, out of scope for this change).
15. **Risk if ignored**: what compounds or gets worse over time if this is deferred indefinitely.
16. **Potential regressions from the fix**: what could break by applying the recommended fix; state "none identified" explicitly if genuinely none, rather than omitting the field.

## 9. Report Structure

1. **Executive Summary**: 2–4 sentences of overall narrative, plus a **0–100 score per category**: Overall, Security, Maintainability, Performance, Architecture, Reliability, Testing, Documentation, Technical Debt. State explicitly that these are directional/relative scores (per §7 Phase 8), not a certified metric.
2. **Detailed Findings by Severity**: Critical first, then High, Medium, Low, Informational. Each finding uses the full schema (§8). Never bury Critical/High findings under a wall of Low/Informational ones.
3. **Category Reports**: findings grouped by the §3 taxonomy, for readers who care about one dimension (e.g., "show me everything Security-tagged" or "everything Testing-tagged") independent of severity ordering.
4. **Positive Findings**: what's already good: sound patterns, well-tested modules, appropriately used guards/sanitizers, good architectural decisions. This is not padding; it tells the team what to keep doing and prevents the report from reading as uniformly negative when it isn't.
5. **Suggested Roadmap**: organized by horizon, using each finding's severity + effort:
   - **Immediate** (before merge / this sprint): all Critical, and High findings with Trivial/Small effort.
   - **Next sprint**: remaining High, and Medium findings with Trivial/Small effort.
   - **Medium-term**: remaining Medium, and Low findings worth scheduling deliberately (architecture/maintainability items with real but non-urgent payoff).
   - **Long-term**: Large-effort architectural/technical-debt items, and Informational observations worth revisiting later.

## 10. False-Positive Discipline

Carry forward the conservative posture all five source methodologies converge on independently; this convergence itself is evidence it's correct, not optional:

- **Verify before asserting.** Every candidate finding (self-generated or lens-generated) is a hypothesis to check against the actual code, not a fact to report; this mirrors `context-graph-review`'s and `semantic-security-analysis`'s grounding requirement.
- **State uncertainty explicitly, in the confidence field, not just in tone.** Never let hedge-words substitute for an actual confidence score.
- **Don't duplicate existing tooling.** If a linter/type-checker/CI gate already enforces something and it's passing, that's not a finding.
- **Respect explicit suppressions and prior team decisions**: inline disable comments, ignore-policy files, previously-dismissed `context-graph-review`-style review-conventions memory, documented placeholder/example secrets.
- **Recognize framework-guaranteed safety** (parameterized queries, auto-escaping templates, ORMs in default mode) as effective mitigation, not a residual finding, unless explicitly bypassed.
- **Silence is a valid, sometimes correct output** for any given phase or category: an empty "no findings" in a category is a real result, never pad the report to look thorough.
- **Only report what genuinely matters.** A review that produces 60 findings nobody acts on is worse than one that produces 12 that all get fixed. This is `multi-pass-verification`'s "less is more" finding and `context-graph-review`'s "signal over volume" principle, both independently arrived at, and it governs the whole framework's output discipline.
- **When genuinely uncertain whether something is a false positive, report it at reduced confidence rather than silently dropping it**: the cost of a missed Critical is categorically worse than the cost of one appropriately-hedged Moderate-confidence finding.

## 11. Reusable Master Checklist

- [ ] For a full-review request, every applicable lens ran in this single pass, with no mid-review checkpoint asking whether to continue; any narrowing was either a token/time budget stated up front or the user's own request already being narrowly scoped.
- [ ] Scope established (full repo / PR / paths); language(s)/framework(s) identified; existing tooling and conventions inventoried.
- [ ] Context graph built (changed symbols → usages) and linked ticket/intent read before judging code.
- [ ] Phase 2 (`structural-pattern-analysis`-style structural pass) run: dangerous sinks, missing guards, deprecated APIs, secret-literal sweep, correctness anti-patterns.
- [ ] Phase 3 (`semantic-security-analysis`-style taint pass) run: sources and sinks enumerated, data flow traced across files/functions, reachability confirmed, sanitizers checked.
- [ ] Phase 4 (`credential-exposure-analysis`-style secret scan) run: working tree + full git history scanned, verification attempted where feasible, every result classified Verified/Unverified/Unknown/Filtered.
- [ ] Phase 5 (discipline-specific passes) run for every surface actually touched: `accessibility` for UI changes, `observability` for logging/tracing changes, `api-design` for endpoint/contract changes, `production-readiness` for services/background jobs/external-dependency code, `database-data-integrity` for schema/migration/query changes, `threat-modeling` for new/weakened trust boundaries only, `testing-strategy` for test changes, untested new behavior, untested bug fixes, or parsing/deserialization/protocol-handling code, `ci-cd-release-engineering` for pipeline/workflow-file, release-process, or deploy-configuration changes.
- [ ] `ai-agent-reliability` grounding rules applied throughout (not as a separate checklist item to complete once, but as a standing constraint on every other item above): every finding cites quoted code, every cross-file claim names a real located call site, no invented spec/rule-id citations, no fabricated learnings/prior findings, tool-vs-reasoning provenance disclosed.
- [ ] Phase 6 (`context-graph-review` + `multi-pass-verification`-style contextual pass) run: correctness/business-logic reasoning, cross-file contract checks, ticket compliance, focused-PR assessment, test-coverage-vs-change checking.
- [ ] Phase 7 dedupe applied: same-location + same-root-cause findings merged, severity taken as the max, confidence increased (not averaged, using the §6.2 band-bump rule) for corroborated findings, all contributing methodologies listed.
- [ ] Phase 7 contradiction check applied (§6.4): checked for, not just corroboration, across all phases and (if in scope) across repos; any genuine conflict resolved via sequencing or explicit tradeoff, never silently dropped or side-picked.
- [ ] Phase 8 scoring applied: unified severity + 0–100% confidence on every finding; category scores computed for the executive summary; effort-to-fix attached to every finding.
- [ ] Every finding uses the full 16-field schema (§8); no field silently omitted.
- [ ] Report assembled in the §9 order: executive summary → findings by severity → category reports → positive findings → roadmap.
- [ ] False-positive discipline applied throughout (§10): nothing duplicates existing tooling, nothing ignores an explicit suppression, uncertainty stated as a number not a vibe.
- [ ] Positive findings included, not just problems.
- [ ] Roadmap horizons populated using severity + effort, not severity alone.
- [ ] If the review spans multiple repos/services, scope was stated explicitly, dedup/conflict resolution (§6, §6.4) was applied across repo boundaries, and severity ordering stayed unified across repos.

## 12. Versioning & Changelog Convention

This skill is versioned independently of the thirteen sibling skills it composes. Because §1–§10 depend on each sibling's `name`/purpose (stable) but not on any sibling's internal section numbers (explicitly not stable; see §3 and §7 Phase 2/5), a sibling skill's internal rewrite does not by itself require a version bump here; a change to this framework's own taxonomy (§3), severity/confidence model (§4–§5), dedup rules (§6), phase order (§7), schema (§8), report structure (§9), or scoring formula (`reference/methodology.md` §3) does.

- **Format**: `MAJOR.MINOR` (e.g., `1.2`). MAJOR increments on a breaking change to the finding schema (§8), report structure (§9), or the category taxonomy (§3): anything that would invalidate a previously-generated report's shape or make its category set incomplete. MINOR increments on additions and clarifications that don't break existing report consumers: a clarified category boundary, refined scoping guidance, a corrected cross-reference, a renamed sibling-skill reference, or a new discipline-specific lens whose addition doesn't itself require a category realignment.
- **Current version**: 2.2. The framework composes all thirteen lenses (five independent-reasoning-discipline skills plus eight best-practice-synthesized disciplines) and the `ai-agent-reliability` cross-cutting layer under a unified 31-category taxonomy, a five-tier severity model with 0-100% confidence scoring, deduplication with confidence-corroboration and cross-lens contradiction resolution (§6), a 9-phase workflow (§7), and a 16-field finding schema (§8).
- **Changelog discipline**: record every version bump as a one-line entry (version and what changed) directly below this line, oldest first; do not maintain a separate changelog file for this skill.

| Version | Change |
|---|---|
| 1.0 | Initial orchestration framework composing ten specialist skills into one unified taxonomy, severity model, and review workflow. |
| 1.1 | Added the mechanical category-scoring formula, the large-repo/monorepo scoping tiers, and decoupled cross-references to sibling skills' own section numbers so each sibling can version independently without breaking this document. |
| 1.2 | Added a concrete confidence-corroboration formula for merged findings, a category tie-break rule for findings that plausibly fit more than one category, §6.4 cross-lens contradiction resolution, and multi-repo/multi-service scoping guidance. |
| 2.0 | Added three discipline-specific lenses (`threat-modeling`, `testing-strategy`, `ci-cd-release-engineering`) and the cross-cutting `ai-agent-reliability` layer to the composed-skill set; expanded the category taxonomy from 29 to 31 categories (Trust boundary/attack surface, CI/CD & release safety); extended Phase 5 and the checklist to cover the new lenses' trigger conditions. |
| 2.1 | Brought Phase 5's and the checklist's trigger conditions for `testing-strategy` and `ci-cd-release-engineering` fully in line with those skills' own stated triggers, and clarified the MAJOR/MINOR bump-policy wording above so it agrees with how taxonomy changes are actually versioned. |
| 2.2 | Renamed all references to the five originally vendor-identified sibling skills to their current vendor-neutral names (`context-graph-review`, `multi-pass-verification`, `structural-pattern-analysis`, `semantic-security-analysis`, `credential-exposure-analysis`) throughout the composition table, taxonomy, severity/confidence tables, dedup examples, workflow phases, schema, false-positive discipline, and checklist; updated the severity- and confidence-vocabulary reconciliation tables to match those skills' current terminology. No change to the taxonomy, severity/confidence models, dedup rules, the §6.4 contradiction-resolution procedure, phase order, schema, report structure, or false-positive discipline: this is a naming-only pass. |
