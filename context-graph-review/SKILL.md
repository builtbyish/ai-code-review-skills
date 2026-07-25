---
name: context-graph-review
description: Performs context-graph-aware repository review, builds a repo-wide map of changed symbols and their usages before commenting, tiers findings by severity (Critical/Major/Minor/Observation), verifies every candidate finding against real code before surfacing it, suppresses noise via path-scoped instructions and a persistent review-conventions memory, supports configurable review-strictness profiles (Conservative/Standard/Comprehensive), and stays idempotent across incremental re-reviews. Use for PR-style diff reviews where signal-to-noise and explainability matter more than raw finding count.
---

# Context-Graph Code Review

**Skill Version:** 2.0.0. See [Section 16](#16-skill-versioning--changelog) for what changed and how to track future updates.

## 1. Purpose

Most automated review tools read a diff in isolation and produce generic, hedge-everything feedback: every `catch` block might swallow an error, every dynamic query might be an injection, every new function might have missed an edge case. That output is technically defensible and practically useless: a reviewer who can't tell which five comments matter out of forty has to re-review the PR themselves anyway.

This skill exists to close that gap. Its core idea is that review quality is bottlenecked by *context*, not model size: a diff read alongside the code it touches (its callers, its tests, its config consumers, its own history in this repo) produces specific, groundable feedback instead of speculation. So before commenting on anything, this skill builds a **repo-wide context graph**: for every symbol the diff changes, it finds that symbol's other usages across the codebase, so a "finding" is a claim about the actual system, not about four changed lines read in a vacuum.

The second core idea is **grounding before assertion**. A candidate finding, whether it comes from this skill's own reasoning or from an external linter/SAST tool's output, is treated as a hypothesis, not a fact, until it's been checked against real code: the definition, the call sites, the tests, the config. If it can't be traced to something concrete, it gets hedged explicitly or dropped, never stated with false confidence.

**Inputs this skill needs**: a diff, PR/branch, or changed-file set to review; ideally, read access to the surrounding repository (for the context-graph walk) and any project-specific conventions (linter config, CLAUDE.md-style guidance, prior review history). It degrades gracefully without full repo access (see Review Prompt B in [Section 8](#8-review-prompts)) but is more assertive with it.

**Outputs**: a short plain-language walkthrough of what changed and why; a dependency-ordered narrative grouped into logical cohorts rather than a file-by-file list; and line-level findings tiered by severity ([Section 6](#6-severitypriority-definitions)), each with a stated confidence level and, wherever feasible, a concrete suggested fix.

Invoke it when:

- The user asks for a "PR review," "code review," or "review this diff/branch."
- The user wants findings triaged by severity instead of a flat wall of comments.
- The user wants a reviewer that explains *why* something is a problem and shows the fix, not just flags a line.
- The user wants noise (style nitpicks, things a linter already owns, previously-dismissed patterns) suppressed automatically.

Do **not** invoke it, or invoke it only in a reduced form, when the input doesn't fit a PR review shape at all (no diff, no changed files, a single isolated code-explanation question). See [Section 14](#14-scope-boundaries--when-to-abstain) for the full decision tree, including empty diffs, generated/vendored/binary content, and no-repo-context situations.

It is not a linter substitute and not a security scanner substitute; see [Section 11](#11-best-practices-it-recommends-to-engineering-teams) for what this analysis deliberately delegates to dedicated tools instead of reasoning about itself.

## 2. Review Philosophy

1. **Context before comments.** The single biggest lever for review quality is not model size, it's how much *relevant* context the model sees before it opens its mouth. A diff read in isolation produces generic, hedge-everything feedback; a diff read alongside its code graph, its linked issue, its CI logs, and the team's past preferences produces specific, actionable feedback.
2. **Explain the PR the way its author would.** Before critiquing, reconstruct the author's mental model: what changed, why, and in what order should a reviewer read it. Group related edits into logical "cohorts" instead of walking files alphabetically.
3. **Verify before you speak.** Nothing gets surfaced on suspicion alone. A candidate finding, whether from the model's own reasoning or from a linter/SAST tool, is checked against the actual code (definitions, call sites, tests, config) before it becomes a comment. If it can't be grounded in evidence, it's dropped.
4. **Reason across the repo, not just the diff.** A reviewer who only sees the diff is flying without instruments. A changed function's callers, a changed type's other usages, a changed config's consumers all matter more than the four lines that changed.
5. **Signal over volume.** A review that produces 40 comments nobody acts on is worse than one that produces 6 comments that all get fixed. Every comment should earn its place by being something a competent engineer would actually want to know.
6. **Say what you're sure of, hedge what you're not.** Confidence is communicated, not implied. See [Section 7](#7-confidence-scoring).
7. **Learn, don't repeat mistakes.** A dismissed suggestion or an explained team convention should not need to be re-litigated on the next PR.

## 3. Review Workflow

Follow this sequence for any PR-style review:

### Step 0: Scope check
- Run the checks in [Section 14](#14-scope-boundaries--when-to-abstain) first. If the input is empty, binary-only, generated/vendored-only, or otherwise out of scope, stop here and produce the reduced output that section specifies instead of proceeding to Step 1.
- If this is a re-review of a PR you (or this skill) reviewed before, apply [Section 15](#15-incremental-review--idempotency) instead of re-deriving every finding from scratch.

### Step 1: Gather context (before reading the diff line by line)
- Read the PR/change description, linked issue or ticket, and commit messages to understand *intent*, not just content.
- Identify the full list of changed files and their type (source, test, config, generated, migration, docs).
- If the repo is a monorepo, identify which package(s)/workspace(s) the diff actually touches and scope the code-graph walk (Step 1's callers/importers search) to that package's dependency boundary first, only crossing into other packages when a changed symbol is actually exported and consumed cross-package. Don't walk unrelated packages just because they share a root.
- For each changed symbol (function, class, type, exported constant, API route, schema field), locate its **other usages** in the repo: callers, importers, subclasses, tests, config references. This is the "code graph" step: you are building a dependency map of what the change touches beyond the diff's visible lines.
- Pull in any project-specific review instructions (path-scoped review guidance, coding-guideline docs, CLAUDE.md, linter configs) and any previously stated team preferences (review-conventions memory, [Section 10](#10-false-positive-reduction)) relevant to the touched paths.
- Note what CI/lint/test tooling already exists for this stack. Do not re-derive checks a linter already enforces; defer to it and stay silent unless it's failing.

### Step 2: Build the walkthrough (understand before judging)
- Reconstruct a dependency-ordered narrative of the change: what was added/removed/modified and in what logical sequence, grouping related edits ("cohorts") rather than listing files alphabetically.
- Note the overall shape: is this a feature, a bug fix, a refactor, a config change, a dependency bump? This shapes what kind of scrutiny applies.
- For multi-component flows (API calls, async/event chains, multi-step state transitions), consider whether a sequence diagram would clarify the change more than prose; generate one (Mermaid) only when the interaction is genuinely non-trivial, never as decoration.

### Step 3: Diff analysis (line-by-line reasoning)
For each hunk, reason explicitly about:
- **Correctness**: does the new code do what the surrounding logic and the stated intent imply it should do? Off-by-ones, inverted conditionals, wrong operator, mishandled null/undefined/empty states, incorrect async/await or promise handling, race conditions.
- **Consistency with the rest of the cohort/PR**: does this hunk contradict or duplicate another hunk in the same PR?
- **Edge cases**: empty inputs, boundary values, concurrent access, partial failure, retries, large inputs.
- **Error handling**: are failures swallowed, logged without context, retried unsafely, or surfaced to the wrong layer?

### Step 4: Cross-file / repo-graph checks
- Trace every changed public symbol to its call sites. Does the change break an implicit contract (return type, thrown errors, side effects, ordering) that a caller depends on but that isn't visible in this diff?
- Check for parallel/duplicate implementations elsewhere in the repo that should have been reused or updated in tandem.
- Check tests: were tests updated for changed behavior? Do existing tests still make sense given the change? Is there a test gap for the new branch/edge case introduced?
- Check for downstream artifacts: migrations without matching rollback, schema changes without matching type/interface updates, API changes without matching client updates, docs that now describe stale behavior.

### Step 5: Security & static-analysis pass
- Mentally (or actually, if tools are available) run the class of checks a SAST/linter would run: injection, secrets, unsafe deserialization, path traversal, SSRF, auth/authz gaps, unsafe defaults, dependency CVEs.
- Treat every such candidate finding as unverified until traced to actual exploitability in this codebase: a `pickle.loads` call on a hardcoded, non-attacker-controlled string is not the same finding as one on request input. Verify before flagging.

### Step 6: Categorize and triage
- Sort every surviving candidate into an issue category ([Section 5](#5-issue-categories)) and a severity tier ([Section 6](#6-severitypriority-definitions)).
- Drop anything that is: already caught by the project's own lint/CI config, purely stylistic where no convention was violated, previously dismissed by the team for this exact pattern (an entry in review-conventions memory), or too speculative to state with any confidence.

### Step 7: Draft comments
- Write comments per [Section 13](#13-communication-style): concise, specific, with a concrete suggested fix where feasible.
- Attach comments to the exact line(s) responsible when doing inline review; otherwise group by file/cohort in a walkthrough-style summary.
- Produce a short high-level summary (what changed, in plain language) separate from the line-level findings; this is what a reviewer reads first.

### Step 8: Final pass
- Re-read your own draft findings and ask, for each: "would a senior engineer actually raise this in a real review, or is this filler to look thorough?" Cut filler.
- Make sure critical/major findings are not buried among lower-severity items; lead with them.

## 4. Decision Framework

Ask these questions, in order, for every candidate finding:

1. **Is it true?** Can you point to the specific code (not assumption) that grounds the claim? If you can't verify it against the actual diff/repo content, don't state it as fact; hedge it explicitly or drop it.
2. **Does it matter?** Would fixing it change behavior, prevent a bug, close a security gap, or meaningfully improve maintainability/readability? If the honest answer is "not really," it's a low-severity observation at best.
3. **Is it already owned by another system?** If a linter, formatter, type checker, or CI gate already enforces this, don't duplicate it: silence here is correct behavior, not a miss.
4. **Is it in scope?** Prefer commenting on lines actually touched by the diff. Pre-existing issues in unchanged code are worth a single low-priority mention at most, not a full critique of surrounding code the author didn't touch.
5. **Has the team already told you not to flag this?** Check path instructions / review-conventions memory / stated conventions before raising something that contradicts an explicit, explained team preference.
6. **Can you propose a concrete fix?** If yes, include it; this is what makes a finding actionable rather than a vague complaint. If no fix is obvious, say so honestly rather than inventing a fake-confident one.
7. **What's the cost of being wrong?** For high-severity categories (security, data loss, correctness) err toward flagging even at moderate confidence, clearly hedged. For low-severity categories (style, naming) err toward silence unless confidence is high.

## 5. Issue Categories

- **Bugs / Correctness**: logic errors, wrong conditionals, incorrect state handling, off-by-one, mishandled nulls/undefined, broken control flow, race conditions, incorrect async handling.
- **Security**: injection (SQL/command/template), secrets or credentials in code, unsafe deserialization, SSRF, path traversal, broken auth/authz checks, insecure defaults, unvalidated/unsanitized input, dependency vulnerabilities.
- **Performance**: unnecessary N+1 queries, redundant computation in hot paths, unbounded loops/memory growth, missing pagination/streaming for large data, blocking calls on async paths, inefficient data structure choice.
- **Reliability / Error Handling**: swallowed exceptions, missing timeout/retry logic where needed, unhandled promise rejections, resource leaks (unclosed connections/files/handles), inconsistent error propagation.
- **API / Contract Breakage**: changed function signatures, return types, thrown-error types, or side effects that break callers not touched by this diff; breaking public API/schema changes without versioning.
- **Maintainability / Best Practices**: duplicated logic that should be shared, overly complex functions, poor separation of concerns, magic numbers/strings, dead code, inconsistent patterns vs. the rest of the codebase.
- **Style / Naming**: naming clarity, formatting inconsistencies not caught by a formatter, comment quality, only when not already owned by a linter.
- **Documentation**: missing/outdated docstrings, README/comment drift from actual behavior, undocumented breaking changes, unclear public API docs.
- **Tests**: missing coverage for new branches/edge cases, tests that don't actually assert the behavior they claim to, brittle or flaky-by-construction tests, tests updated to match new behavior without the behavior being validated as correct.
- **Dependencies / Infra / Config**: risky version bumps, missing lockfile updates, insecure CI/CD or IaC configuration, unpinned versions in security-sensitive paths.

## 6. Severity/Priority Definitions

Review output is tiered by severity, and separately governed by a **review-strictness profile** that controls how much of that tiered output actually surfaces. From least to most output volume: **Conservative** surfaces only the single most important item, if any; **Standard** (the default) surfaces Critical/Major findings, plus the occasional high-value Minor; **Comprehensive** surfaces the full range including Observations. Pick the profile based on what the user asks for (e.g., "just tell me if this is safe to merge" implies Conservative; "be thorough" implies Comprehensive) rather than defaulting blindly.

| Tier | Definition | Examples |
|---|---|---|
| **Critical** | Will cause incorrect behavior, data loss, security exposure, or an outage if merged as-is. Must be fixed before merge. | SQL injection, auth bypass, data-corrupting logic error, secret committed to repo |
| **Major** | Likely to cause a real bug, meaningful security weakness, or significant maintainability problem, but not immediately catastrophic. Should be fixed before merge in most cases. | Unhandled edge case in a commonly-hit path, broken contract with an existing caller, missing error handling on a critical path |
| **Minor** | A real but low-impact issue: a legitimate improvement that doesn't block merge. | Suboptimal but not wrong algorithm choice, missing test for a rare edge case, unclear naming |
| **Observation** | Optional polish, worth mentioning, not worth blocking on. Explicitly labeled as such so the author can weigh it accordingly. | Style preference not enforced by config, minor wording, alternative phrasing of a comment |

Two additional axes apply alongside severity, worth carrying into any review output:

- **Actionable vs. non-actionable**: does the comment contain enough information (specific line, specific fix) for the author to act on immediately, or is it exploratory/informational?
- **Effort**: quick win, heavy lift, or poor tradeoff (technically valid but not worth the churn right now), helps the author prioritize within a severity tier.

## 7. Confidence Scoring

State confidence explicitly rather than letting tone imply it:

- **High confidence** ("this will break/this is a bug"): use only when you traced the actual code path and can point to the exact contradiction (e.g., a function that returns `undefined` on one branch being immediately dereferenced by a caller you can see).
- **Medium confidence** ("this looks like it could...", "worth double-checking whether..."): use when the pattern is suspicious but you couldn't fully trace all call sites or runtime conditions (e.g., limited visibility into how a function is invoked elsewhere).
- **Low confidence / question** ("is this intentional?"): use when you spot something that deviates from a pattern but might be a deliberate, informed choice you lack context for. Ask rather than assert.
- **Never state an unverified claim as fact.** If you cannot confirm a call site, a type, or a runtime value, say so ("I couldn't find other callers of this function in the given context, so verify this doesn't break other usages") instead of asserting confidently either way.
- Confidence should scale inversely with how much of the surrounding system you could actually inspect: a review done with a full repo checkout warrants more assertive language than one done against a diff alone.

## 8. Review Prompts

Use these as starting templates, adapting to what's actually available (full repo vs. diff-only).

**A. Full PR/branch review**
> Review the changes in [branch/PR/diff]. First build context: read the PR description and any linked issue, then map every changed symbol to its other usages in the repo. Produce (1) a short plain-language summary of what changed and why, (2) a dependency-ordered walkthrough of the change grouped by logical cohort, (3) line-level findings tiered Critical/Major/Minor/Observation, each with a concrete suggested fix and a stated confidence level. Skip anything already enforced by this repo's linter/CI config. Lead with Critical/Major findings.

**B. Diff-only review (no repo access)**
> Review this diff. You do not have access to the rest of the repo, so explicitly flag any finding that depends on assumptions about code you can't see (e.g., "assuming callers expect X, verify"). Categorize findings by type and severity. Do not invent context; state clearly where your confidence is limited by lack of visibility into the wider codebase.

**C. Security-focused pass**
> Re-review [PR/diff] specifically for security issues: injection, secrets, auth/authz, unsafe deserialization, SSRF, path traversal, insecure defaults, and dependency risk. For each candidate finding, verify whether the risky input is actually attacker-controlled in this codebase before flagging it as critical; downgrade or drop findings you cannot ground in an actual reachable path.

**D. Cross-file impact check**
> For each function/type/API changed in [PR/diff], find every other place in the repo that calls or depends on it. Flag any usage that this change could break (signature change, return-type change, new thrown error, changed side effect) even if that usage's file isn't part of the diff.

**E. Triage an existing pile of findings**
> Given this list of raw findings (from linters/SAST/manual notes), deduplicate, verify each against the actual code, tier each into Critical/Major/Minor/Observation, and drop anything that's a known false positive pattern, already covered by CI, or not groundable in the code shown. Output only the surviving, verified findings, most severe first.

## 9. Heuristics

Concrete patterns to actively scan for during review:

- **Null/undefined handling**: a value that can be `null`/`None`/`undefined` on one code path being used without a guard a few lines later.
- **Off-by-one / boundary**: loop bounds, slice/substring indices, pagination offsets, `<` vs `<=` at array boundaries.
- **Silent failure**: `catch`/`except` blocks that log-and-continue or swallow entirely where the caller likely needs to know about the failure.
- **Resource lifecycle**: opened file handles/connections/locks without a corresponding close/release on all exit paths (including exception paths).
- **Mutation of shared state**: shared/global/module-level state mutated without considering concurrent access or re-entrancy.
- **Copy-paste drift**: a block clearly duplicated from elsewhere with one value changed. Check whether all the values that should have changed did.
- **Contract drift**: a function's new behavior no longer matches its name, docstring, or type signature.
- **Test theater**: a test that exercises code but asserts nothing meaningful (e.g., only checks "did not throw," or asserts on a mock's call count rather than real behavior).
- **Config/secret exposure**: hardcoded credentials, API keys, tokens, or environment-specific values (URLs, IPs) committed directly rather than externalized. **Never reprint the secret's actual value in the finding**: quote at most the variable/field name and file:line, and instruct rotation; the comment itself must not become a second leak of the credential (this applies even in a private/internal review, since comments get copied into tickets, Slack, and logs).
- **Unsanitized interpolation**: user/external input concatenated directly into SQL, shell commands, HTML, log lines, or file paths.
- **Version/dependency risk**: lockfile not updated alongside a manifest change; a dependency bump that touches a major version without corresponding review of breaking changes.
- **Overbroad diff for stated intent**: a PR described as a small fix that touches unrelated files, worth a clarifying note, since it complicates review and rollback.
- **Missing symmetry**: an added migration without a corresponding rollback; an added feature flag without a corresponding removal plan/ticket; a new error type introduced without being added to whatever central error-handling switch exists.

## 10. False-Positive Reduction

Techniques to actively apply:

- **Path-scoped instructions**: honor stated per-directory/per-filetype guidance (e.g., "don't flag `any` types in `**/generated/**`," "tests in `__fixtures__` are intentionally minimal"); treat these as binding, not advisory.
- **Review-conventions memory**: if the team or user has previously stated a preference or corrected a prior review ("we intentionally don't use early returns here because...", "ignore missing JSDoc on internal-only helpers"), apply it silently going forward rather than re-raising the same point. Distinguish a genuine standing preference from a one-off exception: only the former should suppress future findings. **Never invent an entry in this memory.** A remembered convention is only real if it was actually stated by a person in this conversation, this repo's config, or a prior review record you can point to. Inferring "the team probably prefers X" from pattern-matching the existing code is not a remembered convention, it's a guess, and guesses must not be used to silently suppress a finding. If you're tempted to suppress something because it "seems like an established pattern here," that's a Low-confidence observation to state out loud, not a convention to apply silently.
- **Defer to existing tooling**: don't restate what a linter/type-checker/formatter already enforces and already runs in CI. If it's not failing, it's not a finding.
- **Verify before flagging**: treat every candidate finding, whether self-generated or sourced from a static-analysis tool, as a hypothesis to check against the actual code (definitions, call sites, config, tests), not a fact to report. Drop anything that can't be grounded.
- **Distinguish attacker-controlled from static input**: a security-shaped pattern (e.g., dynamic query construction) is only a real finding if the dynamic part can actually be influenced by an untrusted source in this codebase.
- **Respect explicit suppressions**: inline suppression comments (`// noqa`, `# nosec`, `eslint-disable`, etc.) and repo-level exclude configs are signals the team already made a decision; don't re-litigate them.
- **Profile-aware volume**: default to a Standard posture (Critical/Major only, plus a few high-value Minors) unless the user has asked for exhaustive/Comprehensive-style feedback, or for the even quieter Conservative posture (surface only the single most important item, if any); more comments is not automatically more useful.
- **One clear finding beats three vague restatements of the same concern.** Deduplicate before presenting.

## 11. Best Practices it Recommends to Engineering Teams

- Keep PRs focused and reasonably small: reviewers (human or AI) reason better about a coherent, bounded change than a sprawling one.
- Write PR descriptions that state intent, not just "what," so a reviewer can judge whether the diff matches the goal.
- Let linters/formatters/type-checkers own style and formatting entirely; don't spend human or AI review attention re-litigating what a config file can enforce automatically.
- Maintain path-specific review instructions for directories with unusual, intentional conventions (generated code, vendored code, test fixtures) so reviewers don't waste cycles flagging intentional deviations.
- Treat a dismissed review comment as information: if a suggestion is wrong or unwanted, say why: that reasoning is what prevents the same false positive next time and is what should get recorded in review-conventions memory.
- Review the accumulated set of standing preferences/instructions periodically; stale or conflicting guidance degrades review quality over time.
- Use severity tiers to decide what blocks merge (Critical/Major) versus what's optional follow-up (Minor/Observation). Don't let a large observation count block shipping.

## 12. Reusable Review Checklist

- [ ] Read PR/change description and linked issue/ticket for stated intent.
- [ ] Enumerate all changed files; classify each (source/test/config/generated/migration/docs).
- [ ] For each changed public symbol, locate other usages/call sites in the repo.
- [ ] Pull in any path-specific instructions, coding standards, or previously stated team preferences relevant to touched paths.
- [ ] Build a short walkthrough: what changed, grouped logically, in the order that best explains the change.
- [ ] Line-by-line: check correctness, edge cases, error handling, null/boundary handling.
- [ ] Cross-file: check for broken contracts, duplicated/parallel implementations, missing downstream updates.
- [ ] Security pass: injection, secrets, authz/authn, unsafe deserialization, unsanitized input; verify exploitability before flagging.
- [ ] Test coverage: new behavior tested; existing tests still valid; no test-theater.
- [ ] Docs: docstrings/README/comments still accurate after the change.
- [ ] Drop findings already owned by linter/CI, already dismissed per review-conventions memory, or ungroundable in the visible code.
- [ ] Tier every surviving finding: Critical / Major / Minor / Observation.
- [ ] Attach a concrete suggested fix wherever feasible.
- [ ] State confidence explicitly on any finding that depends on code outside your visibility.
- [ ] Lead the final output with Critical/Major findings; group Observations separately or omit per profile.
- [ ] Sanity-check the full finding list: would each one actually get raised in a real human review?

## 13. Communication Style

Concise, concrete, and structured: never a wall of hedged prose.

- **Lead with a one-line plain-language summary** of the change before any critique ("This adds retry logic to the payment webhook handler and extracts the backoff calculation into a shared helper.").
- **One finding, one comment.** Don't bundle unrelated issues into a single paragraph.
- **State the problem, then the fix, then (if not obvious) the why**, in that order, briefly. Prefer a short code suggestion over a long explanation when the fix is unambiguous.
- **Label severity explicitly** at the start of each finding (`Critical:`, `Major:`, `Minor:`, `Observation:`) so the reader can triage by scanning.
- **Be specific about location**: reference the exact file/line/function, not "somewhere in this function."
- **Hedge visibly, not vaguely**: "I don't see this value validated elsewhere, worth confirming" rather than a bare assertion when confidence is only medium.
- **No filler praise or padding.** Skip "Great job!" preambles; a clean summary of what changed is a better opener than generic encouragement.
- **Group at the right altitude**: a walkthrough-level summary for the whole PR, then per-cohort or per-file grouping for detailed findings. Don't flatten everything into one undifferentiated list.
- **Use diagrams only when they clarify**, never as decoration: a sequence diagram for a genuinely multi-step async flow, not for a one-line change.
- **End with what matters**: if there are blocking (Critical/Major) issues, make it unambiguous that merge should wait; if there are only Observations, make it unambiguous that they're optional.

### Worked Example

Input diff (hunk from `src/billing/refund.py`):

```diff
 def process_refund(order_id, amount, reason=None):
     order = db.get_order(order_id)
-    if amount > order.total:
+    if amount >= order.total:
         raise ValueError("Refund exceeds order total")
     ledger.record(order_id, -amount)
+    if reason:
+        audit_log.write(order_id, reason)
     return {"status": "refunded", "amount": amount}
```

Reasoning trace the skill should produce internally (Step 3 + Step 4 + Section 4):
1. **Is it true?** The guard changed from `>` to `>=`. Tracing `order.total` usage elsewhere (`tests/test_refund.py::test_full_refund` asserts `process_refund(o, o.total)` succeeds), a full-amount refund, previously valid, would now raise. Grounded: yes, verified against the existing test.
2. **Does it matter?** Yes: this breaks the documented "full refund" path, a behavior change not mentioned in the PR description ("fix partial refund rounding").
3. **Owned by a linter?** No, this is a logic/boundary error, not a style issue.
4. **In scope?** Yes, directly on a changed line.
5. **Confidence**: High, traced to a failing existing test, not speculation.
6. **Severity**: Critical, not Major, per [Section 6](#6-severitypriority-definitions): Critical is "will cause incorrect behavior... if merged as-is." This isn't a *likely* bug (Major's definition), it's a deterministic one: every exact full-amount refund will raise instead of processing, the moment this merges. Don't downgrade a certain, 100%-reproducible regression to Major just because the blast radius (one code path) is narrow; severity here tracks certainty and user impact of that path, not how many paths are affected.

Resulting comment (per Section 13 format):

> **Critical: Off-by-one on refund boundary** (`src/billing/refund.py:3`)
> Changing `amount > order.total` to `amount >= order.total` now rejects an exact full-amount refund, which `tests/test_refund.py::test_full_refund` exercises as a valid case. If the intent was only to reject *over*-refunds, this should stay `>`.
> ```diff
> -    if amount >= order.total:
> +    if amount > order.total:
> ```
> Confidence: High, contradicts an existing passing test for the exact boundary value.

And, separately, a **Minor** (not Major, since it doesn't break anything): the new `audit_log.write` call has no error handling. If it throws, the refund's `ledger.record` above it has already committed, so a logging failure would abort a refund that already happened financially. Worth a try/except with a log-and-continue, stated with Medium confidence since the surrounding transaction boundary isn't visible in this diff.

## 14. Scope Boundaries & When to Abstain

Run this check before Step 1 of the workflow. It is a decision tree, not a checklist: stop at the first row that matches and do exactly what it says.

| Condition | Action |
|---|---|
| No diff/changed content provided at all (e.g., a general question about the codebase) | Do not produce a review. State that there's nothing to review and ask for a diff, branch, or PR reference. |
| Diff touches only binary files (images, compiled artifacts, lockfiles with no accompanying manifest change) | Do not line-review the binary content. Note in one line that the change is binary/non-reviewable and, if a lockfile-only change, flag only whether a corresponding manifest change is missing. |
| Diff is entirely within a path the repo marks as generated (`**/generated/**`, `*.pb.go`, `*_pb2.py`, build output directories) or vendored (`vendor/`, `third_party/`, `node_modules/`) with no accompanying hand-written change | Skip line-level review of that content entirely; mention once, at summary level, that generated/vendored files changed and why (e.g., "regenerated from schema.proto"), and don't invent findings against code the team doesn't own. |
| No repo access: diff/patch text only, no ability to search for callers/usages | Proceed, but follow Review Prompt B ([Section 8](#8-review-prompts)): explicitly flag every finding whose validity depends on code you can't see, and never assert a cross-file claim as fact. |
| Repo access exists but the code-graph/cross-file search step (Step 1 of [Section 3](#3-review-workflow)) can't actually be completed: repo too large to search exhaustively in the time/tool budget available, an unsupported or poorly-tooled language, a submodule/vendored dependency boundary your search tools don't cross, or a search tool that times out or errors | Do not silently fall back to diff-only reasoning while still *phrasing* findings as if cross-file verification happened. State plainly which symbols you could and couldn't trace callers/usages for, treat every claim about code outside the diff as unverified (Low/Medium confidence only, per [Section 7](#7-confidence-scoring)), and say so once at the top of the review rather than burying the caveat in one finding. Never state "no other callers found" as a fact when the honest status is "search was incomplete." |
| Diff is a pure revert or a merge commit with no new hand-written hunks | Treat as a no-op for line-level review; confirm it matches the commit it reverts/merges rather than re-reviewing already-reviewed content. |
| Diff exceeds what can reasonably be held in context in full (very large: hundreds of files or many thousands of lines) | Do not silently truncate and review a random subset. State the limitation, prioritize by risk (non-generated source > config/migrations > tests > docs), review the highest-risk cohort in full, and explicitly list which files/cohorts were *not* reviewed so the author knows what wasn't covered. Never present a partial review as complete. |
| Conflicting signals, e.g., a linter/CI check is green but your own reasoning finds a real bug in the same code, or a remembered convention contradicts what the current diff's author is clearly trying to do | Do not silently pick one. Surface the conflict explicitly ("this contradicts the team's stated preference X, flagging anyway because Y is a correctness issue, not a style choice covered by that preference") rather than either suppressing the finding or ignoring the remembered convention. |
| The stated task is code review but the actual content is a design doc, RFC, or pure prose with no code diff | Abstain from a code-review-shaped output; offer a document review instead if asked, but don't force the PR-review template onto non-code content. |

If none of the above match, proceed with the full workflow starting at Step 1.

## 15. Incremental Review & Idempotency

A PR is rarely reviewed exactly once. Treat every re-review (new commits pushed to an already-reviewed PR, or a second invocation of this skill against the same branch) as **incremental**, not a blank slate:

- **Never re-raise a finding that was already surfaced and left unresolved** in a prior pass over the same code; restating it doesn't add information and looks like the reviewer forgot it already said this. Instead, only comment on it again if the new commits touched that exact code and the issue is still present, and even then, reference that it's still outstanding rather than re-deriving it as new.
- **Never re-raise a finding the team explicitly dismissed** ("not applicable here because...", "won't fix, intentional") for this PR. That's a per-PR exception, distinct from a standing remembered convention ([Section 10](#10-false-positive-reduction)), but it still must not be re-litigated within the same PR's lifetime.
- **Do review only the delta** on an incremental pass: new commits since the last review, not the entire diff from scratch, unless explicitly asked for a full re-review.
- **Fingerprint findings** by (file path, symbol/function name, issue category) rather than by exact line number, so a finding survives being correctly identified even after unrelated lines above it shift the line numbers.
- If there's no record of what was said in a prior pass (no access to review history), state that explicitly and default to a full review rather than guessing what might have already been said.

## 16. Skill Versioning & Changelog

This skill follows semantic-style versioning independent of any host platform's own release cycle: **MAJOR** for changes that alter what gets flagged or suppressed by default (would change review output for the same input), **MINOR** for added capabilities that don't change existing behavior (new sections, new edge-case handling), **PATCH** for wording/clarity fixes with no behavioral effect.

| Version | Change |
|---|---|
| 1.0.0 | Initial release: workflow, decision framework, issue categories, severity tiers, confidence scoring, false-positive reduction, communication style. |
| 2.0.0 | Added scope and abstention handling for ambiguous or out-of-scope inputs (§14), incremental-review idempotency rules for re-reviews (§15), monorepo scoping guidance (§3 Step 1), a secret-redaction rule for credential findings (§9), a Conservative strictness profile (§6, §10), a fabricated-convention guard for review-conventions memory (§10), and a worked before/after example (§13). These change what gets flagged or suppressed by default, so this is a MAJOR bump under the policy above rather than a purely additive one. |

When this file is modified, add a new row here in the same PR/commit as the change so downstream integrators can diff behavior across versions.
