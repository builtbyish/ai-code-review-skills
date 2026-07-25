# Multi-Pass Verification: Design Rationale & Methodology Notes

**Companion doc version:** 1.2.0. Tracks `SKILL.md`'s Skill Version at the minor-version level; bump this file's version whenever a claim here is added, corrected, or re-sourced, independent of whether `SKILL.md`'s prescriptive behavior changed.

Deep-dive supporting material for `SKILL.md`. This document explains *why* the skill is built the way it is: the failure modes a single-pass review runs into at scale, and the engineering fixes that motivate the pass structure, severity/effort/confidence model, and noise-reduction techniques in `SKILL.md`. Uncertainty is flagged explicitly wherever a claim is directional/illustrative rather than independently verified.

---

## 1. The problem this design solves

Automated PR review sits at the intersection of two disciplines: **code review** (are the specific lines in this diff correct, safe, and compliant) and **code integrity** more broadly (the ongoing property of a codebase staying correct, understandable, maintainable, testable, compliant, and safe as it evolves, not a one-time gate). The goal is not "write the code for you" but "confirm the code that was written actually works, is safe, and matches what was asked for." That requires both:
- **Continuous review**: automatic review of code changes, ideally as code is written, not only at PR time.
- **Continuous testing**: running functional tests on every commit/PR, treating testing as integral to development rather than a separate downstream gate.

## 2. How the review reasons about a change

### 2.1 Diff + full-file context
A review pass that only sees `+`/`-` lines cannot reliably judge whether a changed function's error handling is complete, whether a control-flow branch is reachable, or whether a variable is used elsewhere in the file; that requires pulling in surrounding unchanged code. Treat the diff as the *unit of judgment* (what gets scored and critiqued) but not the *sole unit of context* (what gets read).

### 2.2 Specialization over one generalist pass
The core architectural finding behind this skill's multi-pass design: **a single reviewer (human or model) trying to catch everything at once catches less reliably than several narrowly-scoped reviewers each catching one thing.** Splitting concerns (one pass for backend logic bugs, one for security, one for style/best-practice compliance, one for architectural/risk framing) lets each pass "know exactly what to look for and what to ignore," which is the mechanism by which specialization raises recall without a corresponding rise in false positives. `SKILL.md`'s workflow (characterization, verification, improvement, optional compliance) is this specialization principle applied to a compact, transparent sequence rather than an opaque swarm of parallel agents: the *what* (narrow, single-purpose passes) is preserved; the *how* (sequential and inspectable vs. many concurrent specialized agents) is a legitimate implementation choice a reviewer or tool builder can make either way.

### 2.3 Persistent context across passes
Effective multi-pass review benefits from context that persists across a review, not just within a single file: recognizing that a currently-flagged pattern was previously raised and accepted or dismissed, and tracking how a codebase's structure evolves over time rather than re-deriving everything from scratch, single-file, every run. Exact implementation mechanics (embeddings vs. symbol graph vs. conversation-history store) are an engineering choice; the requirement is directional: some persistent memory of prior findings/dispositions materially improves signal-to-noise over stateless review.

### 2.4 Ticket / issue compliance
A verification pass should explicitly check whether a PR fulfills its linked ticket's stated requirements. This is a distinct dimension from code quality, checked separately rather than folded into general review commentary. A more elaborate variant generalizes this into arbitrary team-defined compliance rules (see §6 below).

### 2.5 Security as a first-class, separately toggleable check
Security should be a first-class, separately labeled section of the verification pass (not a subcategory buried inside general suggestions), producing an explicit yes/no plus reason, escalating to a named issue when a concern is found. Complementary deterministic security tooling (dependency/vulnerability scanners) should be treated as a separate, tool-based scan layered alongside the model-driven review, not something the LLM pass needs to reproduce from scratch.

## 3. Pass-by-pass reference

The four (or five, with the optional compliance pass) passes in `SKILL.md` §3 correspond to these functional roles:

### Characterization pass
Generates: **type**, **summary**, **walkthrough** (file-by-file breakdown), and **suggested labels**. A large-PR handling strategy (splitting very large diffs across multiple sub-passes rather than truncating context) keeps this pass accurate even when a PR is too large to read in one shot. Free-text steering (e.g., "focus on file X") should be honorable as a hard filter on scope. Supporting placement markers so a hand-written PR description and generated sections can coexist is a reasonable implementation nicety, not a requirement.

### Verification pass
Produces a structured set of toggleable sections: PR type, review-effort estimate (1–5), a secondary "estimated time-to-build" framing (optional, off by default in most implementations), security concerns, ticket compliance, tests check, a focused-PR/can-be-split check, an optional numeric PR score, and an optional scan for leftover TODOs. A sensible default configuration: PR type, effort estimate, security, ticket compliance, and tests-check on by default; time-to-build estimate, split-check, numeric score, and TODO-scan available but off by default, since they add noise for the common case. Whichever fields are surfaced should be **edited in place on re-run** (each new verification invocation updates the existing review output) rather than accumulating a growing pile of duplicate comments on the same PR thread.

**Open question**: the precise internal schema a review tool uses to represent verification-pass output (literal keyed fields vs. free-form structured text) is an implementation detail that doesn't affect the *behavior* this skill specifies. Treat the output *sections* as the authoritative contract (this file, §3) and the exact internal representation as an unconstrained implementation choice.

### Improvement pass
Produces suggestions with three parts each: one-line summary, expandable rationale, before/after diff snippet. Two categories: **"Possible issues"** (real defects) vs. **"General"** (style/maintainability/readability), with a focus-only-on-problems default that restricts output to the problems category unless general suggestions are explicitly requested.

Presentation can support a grouped/prioritized table view by default, plus an optional "committable" inline-diff mode for one-click apply; a visibility threshold can decide which suggestions get extra prominence (e.g., both a summary table entry and an inline comment) versus just the summary entry. Useful quantitative knobs: a per-component suggestion cap (default ~3, see `SKILL.md` §3 Step 3), a chunk-processing cap for large diffs, a score threshold (default 0, i.e., no floor unless a team sets one), free-text steering, and an optional conversational follow-up affordance so a user can ask about a specific suggestion without re-running the whole pass.

A useful variant: scoping suggestions down to a single changed code component rather than the whole PR. This is functionally a narrower-scoped mode of the same improvement pass, not a separate capability.

### Inquiry pass
An interactive follow-up mode: answer why a finding was raised or how a suggested fix works, and support explicit finding dispositions (e.g. **Rejected / Deferred / Intentional**) rather than a flat accept/ignore binary. This three-way disposition taxonomy is a specific, useful detail worth carrying into review tooling design generally: it treats reviewer feedback on findings as structured signal (feeding the acceptance-history mechanism in §5), not just noise to be discarded.

## 4. Impact evaluation / scoring

- The verification pass publishes a **review effort estimate**, 1–5.
- Improvement-pass suggestions carry an **importance/score** value, used to filter low-value suggestions against a threshold and to decide which suggestions get extra visibility.
- The most useful methodological finding here (§7 below) is that an explicit, elaborate numeric priority scheme across several categories performed *worse* than simply narrowing scope per pass. Don't over-invest in a scoring rubric as a substitute for scope discipline: `SKILL.md` §7 defines an explicit, checkable rubric (likelihood real × severity × actionability) precisely so the skill doesn't need to depend on an undisclosed or over-engineered internal scoring formula.

## 5. Review-standards files & the acceptance-learning loop

A durable four-phase system for keeping a review grounded in a team's actual (not generic) conventions:
1. **Issue discovery**: the improvement pass scans for genuine problems, independent of any review-standards file.
2. **Suggestion tracking**: every suggestion a human explicitly **accepts** is logged somewhere durable and queryable (e.g., a wiki page or tracked file).
3. **Periodic pattern analysis**: on a regular cadence (e.g., monthly), accepted suggestions are analyzed to generate a derived, team-specific standards reference, representing practices the team has implicitly approved through repeated adoption.
4. **Application in future reviews**: later improvement-pass runs check code against these learned patterns and label matches distinctly (e.g., "Learned best practice"), separate from a manually-authored review-standards file.

Guidance for a manually-authored team review-standards file (repo root): keep it concise, prefer concrete before/after code examples over abstract bullet points, keep it project-specific (not generic advice), and keep it short enough for reliable processing (a few hundred lines is a reasonable ceiling; very long standards files degrade adherence). Violations against this file are surfaced as "Organization best practices" suggestions, distinct from the general possible-issues category.

The compliance-checking approach is explicitly two-phase by design: **exploratory scanning** (open-ended issue discovery, no predefined restriction) plus **targeted verification** (checking against the established, team-validated pattern set), kept as separate passes deliberately, to maintain the capacity to catch novel issues while still grounding suggestions in actual team feedback.

## 6. Custom compliance checklists

A reasonable structure for a team-supplied compliance rule, as a checklist entry:
```yaml
- title: "Error Handling"          # required
  compliance_label: true            # required: whether a violation produces a PR label
  objective: "All external API calls must have proper error handling"   # required
  success_criteria: "Try-catch blocks around external calls with logging"   # at least one of success/failure required
  failure_criteria: "External API calls without error handling"
```
- Local usage: drop the checklist file in the repo root.
- Global/hierarchical usage: a dedicated shared-settings location can hold standards common across teams/languages/repos in a larger organization, with per-team or per-language overrides layered on top.
- Ticket-compliance-specific behaviors worth replicating: a label/flag for PRs with no linked ticket, and an explicit scope-creep check that flags diff content unrelated to the linked ticket.
- Compliance violations should feed back into review output as: security labels (e.g., "possible security concern"), custom violation labels (e.g., "failed compliance check"), effort estimates (1–5), and review comments that get edited in place across pushes rather than duplicated.

## 7. Noise reduction: the scope-elimination case study (highest-value single finding)

This is the single most load-bearing empirical finding behind `SKILL.md` §9–10 (heuristics and noise reduction), worth preserving in full:
- **Original design tried**: a hierarchical review with five suggestion categories ranked by severity (bugs, security issues, style, best practices, enhancements), all evaluated in one pass with explicit priority instructions.
- **Observed failure mode**: despite explicit prioritization instructions, the reviewing model consistently over-weighted style suggestions over critical issues. The diagnosed root cause was a form of **prompt-attention hijacking**: even a passing mention of "enhancement suggestions" in the instructions could dominate the model's attention, and the sheer combinatorial volume of possible style improvements crowded out rarer, more important bug findings.
- **Resulting symptom**: "suggestion fatigue": recipients began ignoring review feedback wholesale because noise overwhelmed signal.
- **Fix applied**: not more filtering/ranking logic layered on top, but **scope elimination**. The corrected approach: identify only meaningful bugs and problems in a given pass, and return an empty list when none exist. Best-practices checking moved to an entirely separate pass/pathway (see §5's two-phase model), rather than being one more category competing for attention inside the same pass as bug-finding.
- **Measured outcome** (from the case study this finding is drawn from): roughly a 50% increase in individual suggestion acceptance rate, and about 11% more PRs with at least one suggestion actually implemented, from cutting scope per pass, not from adding a smarter ranking scheme.
- **Stated principle**: sometimes the best strategy is not building a more sophisticated prioritization scheme, but ruthlessly eliminating scope until only what truly matters remains.

## 8. Benchmark methodology worth replicating (precision/recall evaluation design)

A useful way to evaluate any automated review system's signal quality, independent of who built it:
- Construct an evaluation set by **injecting complex, realistic defects into real, already-merged PRs** from active repositories (not synthetic/toy examples). This keeps the surrounding code realistic while giving you ground truth.
- Inject two defect classes per PR: (a) **functional/logical bugs** (1–3 per PR), spanning logical errors, edge-case failures, race conditions, resource leaks, and improper error handling; and (b) **best-practice violations**, ideally derived by extracting the target repo's own actual conventions and then injecting violations of those specific conventions (repo-relative compliance-defect injection, not generic style violations).
- Define a **hit (true positive)** as a generated comment that satisfies *both*: (1) the comment text accurately describes the underlying issue, and (2) the file/line localization is correct. Both conditions should be required; a right-idea-wrong-location comment should not count as a hit.
- **Precision** = rate of tool-generated comments that correctly correspond to a ground-truth issue.
- **Recall** = rate of ground-truth issues actually surfaced by the tool.
- **F1** = harmonic mean of the two.
- A useful reusable design pattern surfaced by this kind of evaluation work: exposing a **precision/recall dial** rather than a single fixed operating point (e.g., a "precision-oriented" mode that reports only issues clearly requiring developer action, versus an "exhaustive-coverage" mode optimized for maximum recall) lets different teams and risk profiles pick where they sit on that tradeoff rather than forcing one universal default.

(Any specific comparative claim of the form "beats N other tools" is a self-reported result from whoever ran a particular instance of this benchmark methodology and should be treated as marketing framing, not independently verified evidence. The methodology above is the reusable, evidence-grounded part; a specific numeric leaderboard result is not.)

## 9. Test-generation philosophy (adjacent capability, informs the tests-check in §3)

Relevant design principles for an adjacent test-generation/coverage-closing capability, which inform why `SKILL.md`'s verification pass treats "tests check" as a first-class section rather than an afterthought:
- A sound process: **scan → analyze source & existing tests for context → generate test → validate the generated test actually runs, passes, and meaningfully increases coverage** before it's presented or committed. Tests that don't validate cleanly should not be surfaced as done.
- Explicit philosophy worth adopting: **high test coverage alone does not guarantee code quality; what matters is that tests are well-designed, relevant, and capable of detecting real issues.** Coverage percentage is a signal, not a goal.
- A deliberate anti-triviality stance is warranted: every generated or augmented test should add meaningful value; avoid redundant, assertion-free, or trivially-true tests generated purely to move a coverage number.
- **Behavioral coverage** framing: map the logical/behavioral paths through a function and identify which *behaviors* (not just which lines) are untested, then apply edge-case detection for commonly-overlooked inputs. This is a more useful mental model than line-coverage percentage alone.

## 10. Explicit non-goals / scope limits worth stating up front

- **Does not replace linters/type-checkers/CI**: the design assumes those run separately; the scoping discipline in §7 implies findings that duplicate deterministic tooling are noise to be avoided, not a target output.
- **Does not treat 100% line coverage as a goal** for an adjacent test-generation capability. Explicitly reject coverage-percentage-maximization as the success criterion in favor of meaningful/behavioral coverage (§9).
- **Does not attempt to rank multiple issue categories within a single pass**, having tried and abandoned that approach in favor of scope elimination (§7).
- A review/test-generation product operating with a customer-provided model API key should keep the trust boundary clear: when self-hosted with a customer's own model access, the data-handling relationship is directly between the user and their model provider, which is a materially different trust boundary than a hosted SaaS version of the same capability. This distinction is worth stating explicitly in any commercial packaging of this methodology, not assuming it's obvious.

## 11. Known gaps in this document, and what `SKILL.md` does instead

Each gap below states what's genuinely unconfirmed/unspecified at the level of a specific vendor's internal implementation, and the concrete workaround already encoded in `SKILL.md`, so the gap doesn't block using the skill.

| Gap | Unconfirmed detail | What `SKILL.md` does instead |
|---|---|---|
| Internal prompt templates | Exact system prompts behind any particular tool's review/improve passes are proprietary and not something this methodology depends on reproducing | `SKILL.md` §8 ships its own prompt templates, designed from first principles around the documented *output sections* (this file, §3) rather than attempting to reverse-engineer any specific product's internal prompt text. |
| Suggestion scoring formula | No universal disclosed formula for an importance/threshold score exists across implementations | `SKILL.md` §7 defines an explicit, checkable 1–10 rubric (likelihood real × severity × actionability) so the skill doesn't depend on reverse-engineering an undisclosed internal score. |
| Comparative benchmark numbers | Any specific "beats N competitors" claim is inherently self-reported marketing from whichever tool ran the comparison | Not load-bearing for this skill's behavior. §8 of this file states the F1 methodology and result-shape as a reusable evaluation design, without repeating any vendor's specific comparative claim as fact. |
| Exact inquiry-pass invocation syntax | Any one product's specific command syntax for ad hoc follow-up questions is an implementation detail, not a portable requirement | `SKILL.md` §3 Step 4 and §8E specify the skill's own inquiry-pass behavior (answer from diff/file context already established; say what's missing rather than guessing) rather than depending on any particular tool's original syntax. |
