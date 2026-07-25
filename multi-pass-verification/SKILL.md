---
name: multi-pass-verification
description: Runs a multi-pass automated review over a pull request or diff. Use when a change needs a characterization pass, a verification pass (bugs, security, best-practice compliance), and a scoped improvement pass, with effort-scored, security-flagged, ticket-compliance-aware feedback and ruthlessly scoped, high-signal suggestions.
---

# Multi-Pass Verification Review

**Skill Version:** 1.2.0. See §19 for the changelog. Bump the minor version for any change to decision-tree behavior, severity/effort definitions, or prompt templates; bump the patch version for wording/clarity fixes that don't change output.

## 1. Purpose

Code review has a structural failure mode: a single pass asked to catch bugs, security issues, style, best practices, and enhancements all at once tends to prioritize the wrong things: style noise crowds out the one real bug, and reviewers on the receiving end start ignoring the output wholesale ("suggestion fatigue"). This skill solves that by treating review as a **verification layer** rather than a single undifferentiated critique: it runs narrow, sequential passes, each with one job, and each producing a distinguishable output block.

The underlying model is **code integrity**: the ongoing property of a codebase staying correct, understandable, maintainable, testable, compliant, and safe as it evolves. This skill is not "write the code for you"; it is a check on code already written: does it actually work, is it safe, is the review effort proportionate to the risk, and does it match what was asked for (the linked ticket/issue)?

**Inputs:** a diff/PR (with enough surrounding unchanged file context to reason about control flow), optionally a linked ticket/issue, and optionally a team-supplied review-standards file or compliance checklist.

**Outputs:** a structured characterization of the change, a scored verification report (effort estimate, security flag, ticket compliance, test coverage check, focus assessment, key issues), and a short, capped list of high-value improvement suggestions with before/after diffs. Never a wall of undifferentiated prose, and never suggestion-count padding to look thorough.

**When to use:** any PR/diff/commit that needs structured, multi-dimensional review feedback: correctness, security, compliance, effort-to-review, and intent match, with tight scope control.

**When not to use:** see §15 for the full list of deferral/abstention cases (no diff exists yet, non-code changes, "just fix it" requests, and review at a level beyond this skill's scope such as cryptographic protocol design).

## 2. Review Philosophy

- **Diff-scoped, full-file-context-aware.** The *unit of analysis and judgment* is the PR/commit diff: that's what gets scored and critiqued. But before judging it, read in this fixed order: (1) linked ticket/issue text if present, (2) commit messages, (3) the diff, (4) enough surrounding unchanged code in each touched file to reason about control flow. Reading the ticket first means intent frames judgment rather than the diff anchoring your read of intent. "Diff-scoped" describes *what* you evaluate; it does not mean "read the diff first."
- **Multiple narrow passes beat one broad pass.** A single model asked to catch bugs, security issues, style, best practices, and enhancements simultaneously prioritizes the wrong things (style crowds out bugs) and causes suggestion fatigue. The fix is to split concerns: one focused pass for meaningful bugs/problems, a separate pass for team-specific best-practices compliance, and a separate pass for security. Run distinct, narrowly-scoped passes rather than one do-everything pass.
- **"Less is more."** Ruthlessly constrain scope rather than build elaborate prioritization schemes on top of an unconstrained pass. Returning an empty list is a valid, desired outcome when nothing meaningful is found.
- **Code integrity over code generation.** The goal is confidence that the change is correct, safe, proportionate, and compliant, not stylistic polish.
- **Continuous, not a gate.** Review should happen early (as code is written) and again at PR time, and should compound: the review learns the team's implicitly-accepted conventions over time (see review-standards learning loop, §10).
- **Ticket/intent compliance is part of correctness.** A PR can be well-written and still wrong if it doesn't do what the linked ticket/issue asked. Compliance with stated intent is checked as its own dimension, not folded into general code quality.

## 3. Review Workflow

Run these as sequential, distinguishable passes; do not merge them into one undifferentiated response. Because all passes are produced from the same single load of diff/ticket/file context (§16), later passes must stay consistent with earlier ones rather than silently diverging: PR type carries forward from Step 1 unless Step 2 has a concrete reason to refine it (state the reason if it changes); a "Possible issues" finding in Step 3 must not restate something Step 2's Focus assessment or Ticket-compliance assessment already characterized differently (e.g., don't call something a bug in Step 3 that Step 2 called intentional scope). If, on reflection, a later pass contradicts an earlier one, prefer the later, more-detailed pass and say so explicitly ("revising Step 1's PR type from X to Y because...") rather than leaving both stated versions on the page unreconciled.

### Step 1: Characterization pass: Understand and summarize the change
Before judging the code, describe it. Read inputs in this order: linked ticket/issue text (if present) → commit messages → diff. Then:
- Infer a PR **type** (Bug fix / Enhancement / Refactor / Tests / Documentation / Configuration / Other).
- Write a concise **summary** of what changed and why, in light of the ticket's stated intent (not just the diff in isolation).
- Produce a **walkthrough**: a file-by-file breakdown of what changed in each file.
- Suggest **labels** for categorization.
This step forces you to build an accurate model of intent before critiquing; it also surfaces scope: is this PR doing one thing, or several unrelated things bundled together?

### Step 2: Verification pass: Score and flag, don't yet fix
Produce a structured review with these sections (toggle any that don't apply):
- **PR type** (carried over / refined from Step 1).
- **Review effort estimate**: 1–5 scale (see §6).
- **Security concerns**: yes/no plus a one-line reason; escalate to a named issue if yes.
- **Ticket / intent compliance**: does the change fulfill the linked ticket or stated requirement? Flag unrelated changes that crept in. If no ticket is linked or its text is unavailable, see §14 for the exact fallback wording; don't guess.
- **Tests check**: were tests added/updated for the behavioral change? Flag if a non-trivial logic change ships with no test delta.
- **Focus assessment**: does this PR bundle multiple unrelated themes that should be split into smaller PRs?
- **Key issues to review**: a short, prioritized bullet list of the specific things a human reviewer should look at first, not every nitpick, the load-bearing ones.
Do not include code-level fix suggestions here; that's Step 3.

### Step 3: Improvement pass: Generate scoped, actionable suggestions
- Default to **focus-only-on-problems mode**: surface "Possible issues" (real defects, correctness/security/reliability risks) as the primary category, and keep "General" (style/maintainability/readability) suggestions separate, optional, and secondary.
- Each suggestion has three parts: (1) one-line summary, (2) short rationale, (3) a concrete before/after diff snippet.
- Score/rank suggestions (see §7) and drop anything below the noise threshold; an empty suggestion list is a valid output.
- Cap suggestion count at ~3 per "component," where a component = one changed file, or one changed top-level function/class if a single file has multiple independently-reviewable units. This bounds *local* redundancy (no single file gets buried in suggestions) but is not itself a PR-wide budget. Regardless of file count, also cap the **whole-PR total at ~10 suggestions**; a 15-file PR does not get 45 suggestions just because it is 15 components. That directly contradicts the "less is more" finding (§2, §9) that scope elimination, not per-unit allowances, is what preserves signal. If the true per-component cap and the PR-wide cap conflict, keep the highest-scored suggestions (§7) across the whole PR and drop the rest, rather than spreading a fixed quota evenly across files.

### Step 4 (optional): Inquiry pass: Interactive follow-up
Support point questions about the PR or a specific line/hunk ("why is this flagged," "what does this fix," "is there a simpler way") without re-running the full review. Use this mode when the user pushes back on or questions a specific finding.

### Step 5 (optional): Compliance pass
If the team supplies a review-standards file or compliance checklist (§10), run PR content against it as an explicit, separate check and label violations distinctly from general "Possible issues" (e.g., "Organization best practice violation").

## 4. Decision Framework

For every candidate finding, ask in order:
1. **Is this real?** Would fixing it change actual behavior, safety, or compliance, or is it a stylistic preference? If purely stylistic and not covered by an explicit team standard, drop it or move it to "General."
2. **Is it new to this diff?** Don't relitigate pre-existing code the PR didn't touch, unless the PR's changes newly expose or worsen it.
3. **Is it locatable?** Can you cite the exact file and line/hunk? If you can't pin it precisely, don't publish it as an inline finding; say so as a general comment instead.
4. **Is it already covered?** Don't repeat what a linter/CI/type-checker would already catch; assume those run separately.
5. **What's the confidence?** (§7) Low-confidence guesses get phrased as questions, not assertions, or get dropped.
6. **What's the cost of being wrong?** High-severity claims (security, data loss, correctness) need a higher confidence bar before being asserted as fact; phrase as "possible security concern" rather than "this is a vulnerability" unless certain.
7. **Does it belong in Possible Issues or General?** Route accordingly; never let a General/style point crowd out a Possible Issue in ordering.

## 5. Issue Categories

- **Possible bugs**: logical errors, edge-case failures, race conditions, resource leaks, null/undefined handling, off-by-one errors, improper error handling, broken control flow. Primary category; highest priority.
- **Security concerns**: injection, auth/authz gaps, secrets in code, unsafe deserialization, SSRF, path traversal, unsafe use of eval/exec, missing input validation on trust boundaries, dependency/version risk. Flagged as its own labeled dimension, not buried inside general suggestions.
- **Best practices / organizational compliance**: violations of a team-supplied review-standards file or compliance-checklist standard (naming, structure, required patterns, forbidden APIs). Labeled distinctly (e.g., "Organization best practice") from ad hoc general suggestions, since these are team-asserted, not model-inferred.
- **General suggestions**: readability, maintainability, minor efficiency, redundancy. Secondary category; only surfaced when focus-only-on-problems mode is off or explicitly requested.
- **Ticket / intent compliance**: does the diff satisfy the linked issue/ticket's stated requirements? Also flag scope creep: changes present in the diff that the ticket didn't ask for.
- **Test coverage gaps**: behavioral change with no corresponding test change.
- **PR hygiene**: multi-theme PRs that should be split; missing/inaccurate description.

## 6. Severity / Priority / Effort Definitions

**Review effort estimate (1-5)**: how much reviewer effort this PR requires, independent of line count:
- 1: Trivial (typo fix, comment, formatting, single-line config change).
- 2: Small, low-risk, easy to verify by inspection.
- 3: Moderate; touches core logic or several files, needs careful reading.
- 4: Substantial; complex logic, multiple interacting components, or high-risk area (auth, payments, data migration).
- 5: Very high; large surface area, architectural change, or high blast radius if wrong.

**Finding severity** (apply per issue, not per PR):
- **Critical**: breaks correctness, causes data loss/corruption, or is an exploitable security hole. Must fix before merge.
- **High**: likely bug or real security weakness under plausible conditions. Should fix before merge.
- **Medium**: real but narrow-impact issue, or a compliance/best-practice violation. Fix before merge or track explicitly if deferred.
- **Low**: general/style suggestion. Optional, non-blocking.

**Effort-to-fix** (attach to each suggestion so reviewers can triage): Trivial (< 5 min) / Small (< 30 min) / Moderate (needs a follow-up PR or design thought) / Large (needs discussion, out of scope for this PR; note but don't block on it).

## 7. Confidence Scoring

Every finding carries an implicit confidence level; express it in language, not just a label:
- **High confidence**: directly traceable in the diff, deterministic reasoning (e.g., "this loop never terminates because X"). State as fact.
- **Medium confidence**: plausible given visible context but depends on code/behavior outside the diff. Hedge: "this looks like it could... verify that Y."
- **Low confidence**: a hunch or pattern-match without full context. Either omit, or explicitly frame as a question ("did you consider...?") rather than an assertion.
Suggestion **importance score** (rough 1-10 scale): weigh (a) likelihood the concern is real, (b) severity if real, (c) how directly the fix is actionable. Suppress anything below a "would a competent reviewer actually raise this in person" bar as the default threshold, drop low-value/cosmetic suggestions entirely rather than listing them at low priority.

## 8. Review Prompts

**A. Characterization-pass prompt**
```
Given this diff and its commit messages (and linked ticket text if provided), produce:
1. PR type (Bug fix / Enhancement / Refactor / Tests / Docs / Config / Other)
2. A 2-4 sentence summary of what changed and why
3. A file-by-file walkthrough (one line per file)
4. 1-3 suggested labels
Do not evaluate code quality yet; describe only.
```

**B. Verification-pass prompt**
```
Given this diff plus full-file context, produce a structured review:
- PR type: <carried from characterization pass>
- Review effort estimate: <1-5, with one-line justification>
- Security concerns: <none | described concern>
- Ticket compliance: <fulfilled / partially fulfilled / not fulfilled / not applicable, with reason>
- Tests: <present / missing, note which behavioral changes lack coverage>
- Focused PR: <yes | no; if no, name the separable themes>
- Key issues to review: <3-7 bullets, highest-value first>
Do not propose code fixes here; flag only.
```

**C. Improvement-pass prompt (focus-only-on-problems)**
```
Given this diff plus full-file context, list only meaningful bugs and real problems you would raise in person as a reviewer: correctness, security, reliability, data integrity.
For each: one-line summary, brief rationale, before/after diff snippet, severity (Critical/High/Medium/Low), confidence (High/Medium/Low), effort-to-fix (Trivial/Small/Moderate/Large per §6).
If nothing meaningful is found, return an empty list. Do not include style, naming, or formatting nitpicks unless requested separately.
```

**D. Compliance-pass prompt**
```
Given this diff and the following team review-standards / compliance rules:
<insert review-standards file or checklist content>
List every violation as: rule violated, location (file:line), why it's a violation, suggested fix.
Do not include anything not tied to an explicit rule.
```

**E. Inquiry-pass follow-up prompt**
```
The reviewer/author is asking: "<question>" about <file:line or general PR context>.
Answer directly and concisely using only the diff and file context already established. If the question requires information not present, say what's missing rather than guessing.
```

## 9. Heuristics

- Read the linked ticket/issue text before reading the diff, so intent frames judgment rather than the reverse.
- A diff line's context (the surrounding unchanged code) often determines correctness. Always pull enough surrounding lines to reason about control flow, not just the +/- lines.
- Treat new external inputs (API params, file paths, user data) crossing into the diff as security-relevant by default; require explicit validation/sanitization evidence before clearing them.
- A logic change with zero test diff is a stronger signal than line count alone for effort/risk.
- If a PR touches more than ~2 unrelated concerns (e.g., a refactor bundled with a bug fix bundled with a dependency bump), flag it as splittable rather than reviewing all three with equal weight.
- Prefer one strong, well-evidenced finding over three speculative ones. This is the "less is more" empirical result behind this skill's design (a documented case study found a ~50% higher suggestion-acceptance rate and 11% more PRs with at least one suggestion implemented, from cutting scope rather than adding prioritization rules).
- When a repository has a learned/accepted-suggestion history (see §10), treat previously-rejected suggestion patterns as suppressed by default; don't re-raise them without new justification.

## 10. False-Positive / Noise Reduction Techniques

- **Scope constraint over prioritization.** Don't ask one pass to rank five categories; split into narrow, single-purpose passes (bugs-only, security-only, compliance-only) and let each one return empty when appropriate.
- **Free-text steering.** Accept free-text steering from the caller (e.g., "prioritize correctness, security, and test gaps; ignore style; don't repeat what linters already catch") and honor it as a hard filter, not a soft suggestion.
- **Score threshold.** Compute/estimate an importance score per suggestion and drop anything under a floor; never pad the list to look thorough.
- **File/path exclusions.** Skip generated files, vendored/third-party code, lockfiles, and build artifacts by default.
- **Don't duplicate tooling.** Assume linters, type-checkers, and CI already catch formatting/style/type errors; don't re-report what a deterministic tool would already flag.
- **Learn from acceptance history.** If prior review rounds show a suggestion was explicitly rejected/dismissed as "intentional," don't re-raise the same pattern later in the same PR or repo without new evidence.
- **Review-standards-as-ground-truth loop.** Where a team supplies (or has implicitly built, via repeatedly-accepted suggestions) a review-standards reference, check violations against that reference as ground truth rather than re-deriving "good practice" from general model knowledge each time. This reduces both false positives (arguing against a deliberate team convention) and false negatives (missing a known team standard).
- **Confidence-gated language.** Route low-confidence findings to questions, not assertions (see §7); this reduces the cost of being wrong without suppressing genuinely useful hunches.

## 11. Best Practices Recommended to Teams

- Maintain a short, example-driven team review-standards file (or equivalent checklist) at the repo root: concrete before/after snippets beat abstract bullet points; keep it lean so it stays authoritative and gets fully used.
- Separate "hard compliance rules" (must-pass, e.g., error handling on all external calls) from "soft style preferences." Only the former should block merges or generate blocking labels.
- Let review scope and thresholds be configurable per repo/team (suggestion counts, score thresholds, which sections run automatically) rather than one-size-fits-all.
- Feed ticket/issue text into review context whenever available; compliance-with-intent is as important as compliance-with-style.
- Periodically mine which suggestions were actually accepted vs. dismissed, and fold accepted patterns back into the team's review-standards reference. The review process should get quieter and more targeted over time, not noisier.
- Keep review, characterization, and suggestion generation as distinguishable outputs (not one wall of text) so authors can scan effort/risk/security at a glance before drilling into line-level suggestions.
- Treat test generation as part of the same integrity loop: when review flags a coverage gap, follow up with behavior-driven tests (validate behavior under edge cases, not just line coverage) rather than trivial happy-path tests.

## 12. Reusable Review Checklist

- [ ] Read linked ticket/issue before the diff; note stated requirements.
- [ ] Produce PR type + summary + file-by-file walkthrough.
- [ ] Assign review effort estimate (1-5) with justification.
- [ ] Check for security-relevant surface (new external input, auth boundary, secrets, unsafe calls); flag explicitly, even if "no concern found."
- [ ] Check ticket/intent compliance; flag scope creep or unmet requirements.
- [ ] Check test delta against behavioral change; flag missing coverage.
- [ ] Assess whether PR bundles multiple unrelated themes; recommend split if so.
- [ ] Run focused "possible issues" pass: real bugs/correctness/security only.
- [ ] Run separate compliance pass against any team-supplied review-standards reference.
- [ ] Score each suggestion (severity + confidence + effort-to-fix); drop anything below threshold.
- [ ] Route low-confidence items to questions, not assertions.
- [ ] Present possible-issues and general/style suggestions as visibly separate groups.
- [ ] Confirm no finding merely duplicates what a linter/type-checker/CI would already catch.
- [ ] Keep the suggestion list short; empty is an acceptable, sometimes correct, output.

## 13. Communication Style

- Structured and scannable: labeled sections (PR type, effort, security, tests, compliance, key issues), not free-flowing prose.
- Each suggestion: one-line summary first, detail collapsed/secondary, concrete diff snippet last. Lead with the "so what," not the analysis.
- Neutral, factual tone: state findings and reasoning, avoid scolding or hedging filler ("might possibly perhaps"); either assert with confidence or explicitly mark as a question.
- Quantify where possible (effort 1-5, severity label, confidence label) so a human can triage at a glance without reading every line.
- Always show a fix path (before/after) for anything labeled a problem; a flagged issue without a suggested direction is incomplete.
- Silence is a valid response: don't manufacture findings to appear thorough; say explicitly "no significant issues found in this pass" when true.

## 14. Edge-Case Decision Tree

Resolve these deterministically; don't improvise per-run, since inconsistent handling of the same edge case across PRs is itself a review-quality defect.

- **No ticket/issue is linked.** Do not fabricate intent or invent a plausible-sounding ticket. In the characterization pass, state "No linked ticket; summary derived from diff and commit messages only." In the verification pass, set Ticket compliance to `not applicable, no ticket linked` (not "fulfilled" and not "unfulfilled"). If the repo has a no-ticket-labeling convention, surface it as a PR-hygiene note, not a blocking finding.
- **A ticket ID is mentioned (e.g. "Fixes TICKET-123") but its text isn't provided in context.** Don't guess its contents from the ID. State explicitly: "Ticket TICKET-123 referenced but its text was not provided; ticket compliance skipped; re-run with ticket text for that check." Proceed with the rest of the review normally; ticket compliance is the only section this blocks.
- **The diff and the ticket disagree** (e.g. ticket asks for a caching layer, diff only fixes a typo; or diff does something broader than the ticket scope). Report the mismatch explicitly under Ticket compliance as `partially fulfilled` with a one-line description of the gap, and separately flag any diff content unrelated to the ticket under Focus assessment as scope creep. Do not silently pick one signal (diff or ticket) as authoritative and suppress the conflict.
- **The diff is larger than fits in available context** (very large PR, hundreds of files, or a squashed history spanning months). Chunk by file or logical module, run the characterization and verification passes over the full file list (paths + line-count deltas only) to get accurate scope/effort framing, then run the improvement pass per chunk with its own capped suggestion budget (§3, Step 3) rather than skimming everything shallowly. State explicitly which chunking was used so results are reproducible.
- **The diff touches only generated files, vendored/third-party code, lockfiles, or build artifacts** (per §10's exclusion list). Skip line-level findings entirely; the characterization pass may still note the file changed, but the verification and improvement passes should state "excluded: generated/vendored" rather than producing suggestions against code the team doesn't hand-maintain.
- **The diff is a pure merge/rebase commit with no net new authored lines.** Skip the verification and improvement passes; the characterization pass may note it as a merge with no independent review needed.
- **The repository mixes multiple languages/frameworks in one PR** (e.g. a Python backend change plus a TypeScript frontend change in the same diff). Treat each language's changed files as needing language-appropriate reasoning for security/bug categories (e.g. SQL/command injection and GIL-related concurrency issues for Python; XSS/prototype pollution and async/race issues for JS/TS). Do not apply one language's idiom checklist to another's files. If uncertain which language-specific risks apply, say so rather than asserting a finding that assumes the wrong language's semantics.
- **No review-standards file or compliance checklist exists.** Skip Step 5 (Compliance pass) entirely and say so; do not invent team conventions from generic "best practice" knowledge and label them as team-asserted.

## 15. When This Skill Should Defer or Abstain

This skill assumes a reviewable code diff with enough surrounding context to reason about behavior. Do not force a structured multi-pass review when:
- **There is no diff**: only a description of intended work, a design doc, or a question about how to implement something. Redirect to implementation or design help instead of fabricating a review of code that doesn't exist yet.
- **The change is non-code** (pure asset files, images, translations without logic, data-only config with no behavioral branching). Note plainly that structured bug/security scoring doesn't apply and, at most, give a one-line sanity check.
- **The requester wants code written or fixed, not evaluated.** This skill produces findings and suggested diff snippets, not full implementations. If asked to "just fix it," implement the fix using normal engineering judgment, then optionally summarize what changed; don't force that work through the characterization to verification to improvement ceremony.
- **The diff is security-sensitive at a level beyond this skill's scope** (e.g. cryptographic protocol design, novel authentication scheme correctness). Flag the concern and recommend a specialist/security review rather than asserting confidence this skill's heuristics don't support. Say so explicitly rather than producing a false-confidence "no issues found."

## 16. Cost & Execution Guidance

Running four sequential passes naively (re-reading the full diff and every touched file fresh in each of the characterization, verification, improvement, and compliance passes) multiplies token cost roughly 4x with mostly-redundant context loading. To control cost/latency without collapsing the passes back into one undifferentiated response (§2):
- Load the diff and full touched-file context **once** per PR, then produce all passes as clearly-labeled sequential sections in a single response, rather than re-fetching/re-reading context per pass. "Distinguishable passes" (§3) means distinguishable *output structure and reasoning scope*, not necessarily separate tool invocations or separate context loads.
- Only re-invoke a full fresh pass (re-reading files) when the diff itself changes (a new push). A follow-up inquiry-pass question or a re-run after minor edits should reuse already-loaded context rather than reloading the whole PR.
- For PRs under ~200 changed lines across ≤5 files, all four passes are cheap enough to always run in full. For larger PRs, apply the chunking rule in §14 and consider skipping the optional compliance pass (Step 5) on a first pass, offering it on request, to keep default latency reasonable.

## 17. Calibration & Configurability

The severity, effort, and confidence scales in §6-§7 are fixed *definitions*, but the **bar for what counts as blocking** should be calibrated per team/repo risk profile; this skill does not assume one universal threshold:
- A fintech/payments or auth-boundary codebase should treat Medium-severity findings as merge-blocking by default and lower the confidence bar needed to assert a security concern as fact.
- An internal tool or prototype repo may reasonably treat only Critical findings as blocking and leave High/Medium as tracked-but-non-blocking.
- Effort-to-fix and suggestion-count caps (§3, §6) are defaults, not hardcoded limits. If the caller specifies a free-text override (§10), honor it as a hard filter (e.g., "block on Medium and above," "cap at 5 suggestions per file," "ignore performance-only findings").
- When no calibration is specified, default to the definitions exactly as written in §6; do not silently loosen or tighten thresholds based on guessed team culture.
- **This skill has no authority to block a merge by itself.** "Must fix before merge" (§6) states a recommended priority, not an enforced gate: the skill only produces labeled findings, comments, and (optionally) suggested labels/scores. Whether those outputs become a CI-blocking required status check, a non-blocking advisory comment, or something in between is a pipeline/branch-protection configuration decision made by the calling system (e.g., wiring "Critical/High found" to a required GitHub/GitLab check, or a `possible security issue` label to a merge rule), not something this skill enforces or should imply it enforces. When operating inside a CI/CD pipeline, state findings' severity plainly and let the pipeline decide pass/fail; do not phrase output as "merge blocked" unless the caller has explicitly told you this run's result is wired to a blocking gate.

## 18. Worked Example

**Diff** (`payments/charge.py`, part of a PR titled "Add retry to charge submission," no linked ticket):

```diff
 def submit_charge(customer_id, amount_cents, idempotency_key=None):
-    response = payment_gateway.charge(customer_id, amount_cents)
-    return response
+    for attempt in range(3):
+        response = payment_gateway.charge(customer_id, amount_cents)
+        if response.status == "ok":
+            return response
+    return response
```

**Characterization-pass output:**
- PR type: Enhancement
- Summary: Adds a 3-attempt retry loop around the payment gateway charge call so transient gateway failures no longer fail the charge on the first try. No linked ticket; summary derived from diff and commit message only.
- Walkthrough: `payments/charge.py`: wraps the existing single-shot `payment_gateway.charge` call in a retry loop.
- Suggested labels: enhancement, payments

**Verification-pass output:**
- PR type: Enhancement
- Review effort estimate: 4, touches a payments code path; retry logic around a charge call is high-blast-radius if wrong.
- Security concerns: yes, retrying a charge call without an idempotency key risks duplicate customer charges on transient network failures where the first attempt actually succeeded but the response was lost.
- Ticket compliance: not applicable, no ticket linked.
- Tests: missing, no test file touched; a retry-on-failure behavioral change with no test covering the retry path or the duplicate-charge risk.
- Focused PR: yes, single, coherent change.
- Key issues to review: (1) duplicate-charge risk from retrying without enforcing idempotency, (2) no backoff/delay between retries, (3) no test coverage for the new retry behavior.

**Improvement-pass output (focus-only-on-problems):**
1. **Summary:** Retry can double-charge the customer.
   **Rationale:** If `payment_gateway.charge` succeeds on the gateway side but the response is lost/times out before returning, the retry loop will submit a second charge for the same amount. `idempotency_key` is accepted as a parameter but never passed to `payment_gateway.charge`.
   **Severity:** Critical. **Confidence:** High, directly visible in the diff; the parameter is declared but unused. **Effort-to-fix:** Small (<30 min); pass the existing parameter through; note that a full fix also needs the gateway/tests to confirm idempotency-key semantics on the provider side.
   **Before/after:**
   ```diff
   -        response = payment_gateway.charge(customer_id, amount_cents)
   +        response = payment_gateway.charge(customer_id, amount_cents, idempotency_key=idempotency_key)
   ```
2. **Summary:** No backoff between retry attempts.
   **Rationale:** Three immediate retries against a possibly-degraded gateway can amplify load during an outage rather than helping.
   **Severity:** Medium. **Confidence:** Medium, depends on gateway behavior under load, not fully visible in this diff.
   **Effort-to-fix:** Small (<30 min).

This example illustrates the required shape: each pass is a distinct, labeled block; the Critical finding is stated as fact (high confidence, directly traceable), the Medium finding is hedged (depends on external behavior); every problem has a before/after fix path; ticket compliance degrades gracefully to "not applicable" per §14 instead of guessing.

## 19. Changelog

- **1.2.0**: Whole-PR suggestion cap added alongside the per-component cap, so a large multi-file PR can't accumulate an unbounded suggestion count even though each individual component stays under its own ~3-suggestion limit (§3 Step 3). Effort-to-fix is now mandatory on every improvement-pass finding, including the worked example (§8C, §18). Added a `not fulfilled` ticket-compliance state to Prompt B, alongside fulfilled/partially fulfilled/not applicable (§8B). Added an explicit CI/CD scope note clarifying this skill has no merge-blocking authority by itself and that advisory-vs-required-check wiring is a pipeline decision (§17). Added a multi-pass consistency rule covering what to do when a later pass would otherwise contradict an earlier one in the same response (§3).
- **1.1.0**: Added §14 (edge-case decision tree: no ticket, ticket/diff conflict, oversized diff, generated/vendored code, merge commits, multi-language repos, no compliance file), §15 (scope boundaries/abstention), §16 (cost & execution guidance for multi-pass cost control), §17 (per-team calibration guidance), §18 (worked example), and this changelog. Clarified reading order: ticket/issue text before the diff, stated once and consistently across the philosophy and heuristics sections. Defined "logical chunk" (§3, Step 3) precisely instead of leaving it to interpretation.
- **1.0.0**: Initial release: characterization/verification/improvement/inquiry workflow, decision framework, issue categories, severity/effort/confidence scales, prompt templates, heuristics, noise-reduction techniques, team recommendations, checklist, communication style.
