# Context-Graph Review: Design Rationale & Reference Notes

Deeper supporting material for `../SKILL.md` (companion to Skill Version 2.0.0+; see SKILL.md §16 for the changelog. This reference file's own content doesn't carry a separate version number). This file is not loaded into every invocation of the skill; consult it when more exhaustive detail, examples, or design rationale is needed than the top-level skill file provides.

This document lays out the reasoning behind each mechanism in the skill: what problem it solves, why it's shaped the way it is, and how its pieces fit together. Where a design choice reflects a broader, independently documented engineering concept (a public standard, a well-known failure mode, a widely used static-analysis tool), that's cited directly. Where a claim is this skill's own design goal rather than a measured fact, it's flagged as such rather than presented as an audited result.

---

## 1. What problem this addresses, for whom, at what stage

Automated review tooling generally optimizes for one of two failure modes: either it stays shallow (pattern-match a diff, flag everything that looks superficially risky, produce a wall of low-value comments) or it stays narrow (defer entirely to linters/type-checkers, catching only mechanically-detectable issues and missing anything that requires understanding what the surrounding system actually does). Neither replaces the judgment a senior engineer applies when reviewing a colleague's PR: reading the change in light of the whole system, deciding what's worth raising, and explaining *why*.

This skill targets that middle ground: first-pass review that reasons about system-level consequences, not just diff-local pattern matching, while staying disciplined about signal-to-noise so a human reviewer's attention is spent on judgment calls rather than re-deriving what a careful first pass should already have caught.

The primary moment of use is the pull request / merge request, reviewing at open and on subsequent pushes (incremental review), but the same reasoning applies pre-commit, in an IDE, or against a bare diff with no platform integration at all.

## 2. How the review pipeline works

### 2.1 Context assembly, not diff-only reading

A reviewer, human or automated, who only sees the diff is flying without instruments. This skill's design target is to assemble multiple distinct sources of context before reasoning about a single line: the diff itself, a freshly-built map of how the edited code connects to the rest of the repo (the "context graph"), any linked issue/ticket, CI/lint output, the PR description and commit history, and the team's accumulated review preferences.

A useful design heuristic here (not a measured, audited ratio, just a target worth aiming for) is roughly equal weight between code-under-review and surrounding context in what gets reasoned about: for every line of diff, pull in a comparable amount of the context needed to judge it correctly (the function it calls, the caller that depends on it, the test that exercises it), rather than either starving the reasoning of context or drowning it in irrelevant material. In practice this means active deduplication, compression, and ranking of retrieved context: pulling in the three callers that matter, not the thirty files that merely mention the same identifier.

### 2.2 Code graph analysis

Every review builds a dependency map of the code involved in the change: how the edited symbols connect to the rest of the repository (callers, references, related tests), scanning definitions, references, and, where available, commit history to build a lightweight architecture map. This is what lets the analysis reason across files, not just lines, and catch bugs whose actual cause or consequence sits outside the diff's visible hunks.

Semantic indexing of functions, classes, tests, and prior changes (rather than keyword/text matching alone) is what makes it possible to surface parallel/duplicate implementations elsewhere in the repo, and to retrieve tests relevant to a change by what they exercise rather than by name overlap.

### 2.3 Investigative tool use

Rather than calling a fixed, hard-coded set of lookups, an implementation of this approach is well served by letting the reviewing agent issue its own search commands (grep-equivalents, AST-pattern search, file reads) to investigate the codebase as needed for the specific change in front of it. The right query depends on what the diff touches, and a fixed toolset can't anticipate that in advance.

### 2.4 External static-analysis integration

This skill's methodology treats external linters, formatters, and SAST (static application security testing) tools as a complementary input, not a replacement for the reasoning above: where such tools are available in a project (whatever the team already runs in CI: a JS/TS linter, a Python linter, a Go vet-equivalent, a secrets scanner, a general-purpose AST-pattern matcher, etc.), their output is a useful additional signal to fold into Step 5 of the workflow ([SKILL.md §3](../SKILL.md#3-review-workflow)) and to run through the same grounding step as any other candidate finding (§2.5 below). The specific roster of tools available varies by project and language and isn't part of this methodology; what matters is the integration pattern: ingest external tool output as unverified candidates, then verify before surfacing.

AST-pattern-based search in particular (matching structural code patterns rather than plain text or regex) is a useful primitive for finding "all call sites shaped like X" during the cross-file check in Step 4. The general technique, independent of any specific tool, is the reusable part.

### 2.5 Verification / grounding layer

The core reliability mechanism is a verification step that checks every candidate finding, whether it came from the model's own reasoning or from an external tool, against the actual code, team conventions, and repo configuration before it's allowed to surface as a comment. This is the practical application of a well-documented failure mode in LLM-based systems: ungrounded assertion (a model stating something plausible-sounding that doesn't correspond to the actual code in front of it). The mitigation is procedural, not architectural: treat every candidate as a hypothesis, actively look for the specific code that would confirm or refute it, and drop or hedge anything that can't be traced to something concrete. See [SKILL.md §4](../SKILL.md#4-decision-framework) for the exact question sequence this drives.

Keeping the walkthrough-generation pass and the line-comment pass reasoning in separate contexts (rather than one pass doing both) helps avoid the high-level narrative bleeding unverified color into specific, groundable line findings.

## 3. Categories of issues flagged

Bugs/logic errors, security vulnerabilities (injection, secrets, unsafe deserialization, SSRF, dependency CVEs, whether found via the model's own reasoning or surfaced by an external SAST/secrets-scanning tool), performance, code style/best practices (deferring to whatever linter already owns a given language), documentation (docstring/README drift is a first-class, configurable check), and tests (coverage gaps and test-quality issues, not just presence/absence of tests).

## 4. Prioritization / triage model

### 4.1 Review-strictness profiles

Three strictness levels are worth distinguishing, since "more comments" isn't automatically better and different users want different volumes by default:

- **Conservative**: surface only the single most important item, if any. Appropriate when the user wants a fast merge/no-merge signal, not a full critique.
- **Standard** (default): fewer comments, focused on significant issues: bugs, security vulnerabilities, logic errors, potential runtime failures. Stays silent on style, naming, missing docs, and minor quality suggestions unless they rise to Major.
- **Comprehensive**: adds style, naming, documentation gaps, test-coverage concerns, and best-practices adherence on top of Standard's set, meaningfully more comments per PR, appropriate when the user explicitly wants exhaustive feedback (e.g., reviewing a junior engineer's PR in detail, or auditing a security-sensitive module).

Choose the profile based on what the user actually asked for; don't assume Comprehensive is "more thorough and therefore better." A Comprehensive review of a PR the user just wants a merge signal on buries the one thing they needed to know.

### 4.2 Comment type & severity taxonomy

Findings are classified along three independent axes: **type** (a potential defect, a refactor suggestion, or a lower-stakes observation), **effort** (quick win, heavy lift, or poor tradeoff, technically valid but not worth the churn right now), and **severity** (Critical, Major, Minor, Observation; see [SKILL.md §6](../SKILL.md#6-severitypriority-definitions)). Grouping and filtering by severity is what lets a reviewer answer "is this shippable?" without reading every comment.

Severity classification is inherently a live, context-sensitive judgment rather than a fixed rule table: the same underlying issue can reasonably shift between Major and Minor depending on blast radius, certainty, and whether a test already exercises the affected path (see the worked example in [SKILL.md §13](../SKILL.md#13-communication-style) for a case where certainty, not blast radius, is what pushes a finding to Critical).

### 4.3 "Actionable" as an independent tag

A finding being **actionable** (containing enough specific information, exact line, concrete fix, for the author to act on immediately) is orthogonal to its severity. A Critical finding stated vaguely ("this looks unsafe") is less useful than a Minor finding with an exact diff-ready fix. Aim for actionable wherever a fix is confidently known; when it isn't, say so honestly rather than manufacturing a fake-confident fix (see [SKILL.md §4](../SKILL.md#4-decision-framework) point 6).

## 5. False-positive reduction mechanisms (exhaustive)

1. **Review-strictness profiles** (Conservative/Standard/Comprehensive): coarse-grained volume control, see §4.1.
2. **Path-scoped exclusions**: glob-based include/exclude of files/directories from review entirely (e.g., exclude generated code, vendored dependencies, lockfiles).
3. **Path-scoped instructions**: natural-language, path-scoped review guidance (e.g., "don't flag missing docstrings in `**/internal/**`").
4. **Tone customization**: a short, configurable instruction adjusting review/chat tone to match team preference.
5. **Review-conventions memory**: persistent, natural-language team preferences captured over time (e.g., via a reply explaining why a suggestion doesn't apply, or bulk-imported from a coding-standards doc). Worth scoping by reach (this-repo-only vs. org-wide) since a convention correct for one codebase may not generalize. An optional approval step before a new entry takes effect helps prevent one person's one-off preference from silently becoming standing policy; a simple usage/last-used record for each entry helps catch staleness.
   Recommended practice for maintaining this memory well: (a) distinguish a systemic pattern worth persisting from a one-off exception, only the former should suppress future findings, (b) record *why* a preference exists, not just the rule, since the reasoning is what lets future review reasoning generalize correctly to adjacent-but-not-identical cases, (c) attach a remembered convention to the specific line/pattern it addresses rather than a vague general note, for precision, and (d) periodically (e.g., quarterly) review the accumulated set for staleness or internal conflict.
6. **Verification/grounding step** before any comment (model-derived or tool-derived) is surfaced; see §2.5.
7. **Respecting existing suppression mechanisms**: inline linter-disable comments and tool-native ignore files are treated as settled decisions, not re-litigated.
8. **Low-effort/low-signal detection**: evaluating whether a PR or a specific change shows signs of being low-quality or low-effort (e.g., AI-generated boilerplate with no real content) is a useful complementary signal, though the specific detection mechanism is an implementation detail outside this methodology's scope.
9. **Tying "review complete" to genuine resolution**: structurally treating a review as done only once every open thread has been explicitly resolved (rather than just "time has passed") reinforces that unresolved findings should represent real, agreed-upon issues rather than an ever-growing unaddressed list.

## 6. Communication style: structural elements

A PR-level walkthrough is best delivered as a single structured summary (separate from inline line comments), built from independently toggleable sections such as:

- a plain-language high-level summary of the change (on by default)
- a grouped table of changed files, with related changes consolidated into rows rather than one row per file
- sequence diagrams (generated only for changes involving request flows, API calls, or multi-step async processes, never for a one-line change)
- supplementary metadata: review-effort estimate, linked-issue assessment, related PRs, suggested labels/reviewers
- a collapsible wrapper around the full walkthrough, so a long summary doesn't overwhelm the PR thread by default

### Interaction commands

Whatever the invocation surface (chat comment, CLI flag, slash command), the following capability set is worth supporting consistently:

- incremental review of new changes only, vs. a complete re-review from scratch
- pause/resume automatic review during active development
- permanently disable automatic review for a specific PR
- a summary placeholder that gets replaced with the generated summary
- on-demand code generation (docstrings, unit tests)
- applying fixes for unresolved findings directly, where the platform supports it
- on-demand diagram generation
- resolving/approving once review threads are settled
- inspecting or scaffolding the review-configuration file
- proposing new path-scoped review rules based on observed patterns
- a help/command-reference listing

This same interaction surface is how review-conventions memory (§5.5) is most naturally driven in practice: a person explaining, in reply to a specific finding, why it doesn't apply is both feedback on that one comment and a candidate new entry in the standing memory.

## 7. What this methodology deliberately does not do / de-emphasizes

- It does not try to replace dedicated linters/formatters/type-checkers. It treats them as a complementary input and defers to whatever configuration a project already has, rather than imposing its own style opinions on top.
- It does not comment on everything a linter could theoretically catch by default in a Standard-strictness pass. It explicitly limits itself to bugs/security/logic/runtime-failure-class issues unless the profile is Comprehensive.
- It does not treat a static-analysis hit as a finding on its own; findings are gated behind the verification/grounding step (§2.5); raw linter-noise pass-through is exactly what this design avoids.
- It does not permanently repeat a dismissed suggestion; review-conventions memory exists specifically to prevent re-litigating settled preferences.
- Generated decoration (diagrams, supplementary flourishes) is conditional and toggleable rather than always-on filler; diagrams specifically are scoped to changes with genuine multi-step/async/API interaction.

## 8. Known limits of this design

- The exact internal architecture of a "verification" step (a distinct scoring pass, a rules-based check, or something else) is an implementation choice, not a fixed requirement of the methodology. What's load-bearing is that *some* grounding step exists and is actually applied before a finding surfaces, not its specific mechanism.
- Precision/recall benchmarking of any concrete implementation of this methodology is implementation-specific and should be measured against the actual codebase and team it's deployed on, rather than assumed from a general design description like this one.
- A review-strictness profile beyond Conservative/Standard/Comprehensive may be worth adding for a specific deployment (e.g., a "changed-lines-only, no cross-file reasoning" ultra-fast mode). Treat the three-profile set here as the well-established default, not an exhaustive ceiling.

## 9. Grounding concepts and further reading

The concepts this methodology leans on most heavily are general engineering ones, not specific to any one implementation:

- Grounding/hallucination-mitigation in LLM outputs: the general practice of requiring a model to trace a claim to retrieved, verifiable source material before asserting it, rather than relying on parametric recall alone.
- Static analysis / SAST tool categories referenced in §2.4 and §3 (injection detection, secrets scanning, dependency vulnerability scanning) correspond to well-established open-source and commercial tool categories in every major language ecosystem; teams should point this methodology at whatever tools they already run in CI rather than adopting a new, unfamiliar toolchain solely for this purpose.
- CWE (Common Weakness Enumeration) is a useful reference taxonomy for the security issue categories in [SKILL.md §5](../SKILL.md#5-issue-categories) (injection, SSRF, path traversal, etc.) when a more formal classification is needed than the plain-language categories used here.
