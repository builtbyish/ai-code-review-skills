# AI Code Review Skills

A set of Claude Code skills for reviewing code across security, architecture, quality, accessibility, testing, and operational readiness. Built for use with Claude Code, and written to work whether you are an experienced engineer or someone who has been building with AI and wants a second set of eyes before shipping.

## What this is

Most AI coding assistants are good at writing code and inconsistent at reviewing it. A single pass over a codebase might catch an obvious bug but miss a leaked API key, a missing authorization check, an accessibility gap, or a migration that will lock a production table. This project is a collection of focused review skills, each covering one discipline in depth, plus a master framework that runs all of them together and merges the results into one report.

Each skill defines its own workflow, decision framework, severity model, and confidence scoring, and includes a checklist and worked examples so the review is consistent from run to run instead of depending on what the model happens to think of that day.

## What is included

Thirteen review skills, each independently usable:

- **context-graph-review**: builds a map of a changed piece of code and its usages before commenting, verifies findings against the actual code, and tiers issues by severity.
- **multi-pass-verification**: reviews a change in stages, characterizing what changed, checking for bugs and security issues, checking it against a linked ticket, and scoring the effort to fix each finding.
- **structural-pattern-analysis**: deterministic pattern matching for known bad code shapes. Prefers running the real `semgrep` CLI when it is installed and falls back to manual, clearly labeled pattern matching when it is not.
- **semantic-security-analysis**: traces tainted data from source to sink across files and functions, with severity weighted by whether the path is actually reachable.
- **credential-exposure-analysis**: finds leaked secrets and credentials in the current code and in git history, and requires explicit authorization before ever attempting to verify whether a found credential is live.
- **accessibility**: reviews UI code against WCAG and ARIA guidance.
- **observability**: reviews logging, tracing, and alerting so a production incident is actually debuggable.
- **api-design**: reviews REST, GraphQL, and gRPC contracts for breaking changes and consistency.
- **production-readiness**: reviews timeouts, retries, circuit breakers, idempotency, and safe rollout.
- **database-data-integrity**: reviews migrations, transactions, and query patterns for data safety, with locking behavior documented per database engine.
- **threat-modeling**: reviews new features for new attack surface at the architecture level, independent of whether any single line of code is exploitable.
- **testing-strategy**: reviews whether existing tests actually verify behavior, or just execute code without asserting anything meaningful.
- **ci-cd-release-engineering**: reviews CI/CD pipeline configuration and release process for supply chain risk and safe rollout.

Plus one supporting skill:

- **ai-agent-reliability**: a set of grounding rules that apply underneath every other skill. It requires every finding to be tied to code the model actually read, forbids inventing a rule ID or CWE number when uncertain, and requires the model to say whether a finding came from an actual tool or from its own reasoning. This is not a review lens on its own and produces no findings by itself.

And the orchestrator:

- **master-review-framework**: composes all thirteen review skills into one pass. It defines a shared severity scale, a shared category taxonomy, and rules for merging findings that multiple skills catch independently, as well as for handling the case where two skills disagree with each other. When you ask for a full review, this is the skill that runs, and it runs every applicable lens by default rather than a partial set.

## Installing this with Claude Code

Claude Code looks for skills in `~/.claude/skills/` for skills available across all your projects, or in `.claude/skills/` inside a specific project for skills scoped to that project.

Clone this repository:

```
git clone https://github.com/builtbyish/ai-code-review-skills.git
```

Then copy the skill folders into your skills directory. For all projects:

```
cp -r ai-code-review-skills/* ~/.claude/skills/
```

Or for a single project, from inside that project's root:

```
mkdir -p .claude/skills
cp -r /path/to/ai-code-review-skills/* .claude/skills/
```

Restart Claude Code (or start a new session) and the skills will be available.

## Using it

Once installed, you do not need to remember any skill names. Just ask normally:

- "Review this codebase" or "is this ready to ship" will trigger `master-review-framework`, which runs every applicable skill and gives you one combined report, organized by severity, with a roadmap for what to fix first.
- "Check for any secrets I might have committed" will trigger `credential-exposure-analysis` on its own.
- "Review this API endpoint" will trigger `api-design`.
- Any other request that matches a specific skill's description will trigger that skill directly.

A full review of a real codebase can take a while and will use a meaningful number of tokens, since it is reading through your code carefully across many categories rather than skimming. That is expected for a full review. If you want something quick, ask for a narrower check instead, such as just the security or secrets pass.

## What this does not do

This is a set of instructions for a language model, not a replacement for dedicated security or static analysis tooling. Where a skill can invoke a real external tool (for example, the actual `semgrep` CLI), it will, and it says so in its output. Where no such tool is available, it says that too, and marks its findings as manual review rather than tool verified. Nothing here should be your only line of defense for a production system handling real user data, real payments, or anything else with real consequences if it fails. Use it as a thorough second opinion, not a certification.

## Contributing

If you find a gap, a mistake, or a category this library should cover and does not, open an issue or a pull request. Each skill follows the same structure (purpose, workflow, decision framework, severity model, examples, checklist, and a versioning section), so a new contribution should follow the same shape.

## License

MIT. See LICENSE.
