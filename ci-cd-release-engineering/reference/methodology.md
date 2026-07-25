# CI/CD & Release-Engineering Methodology: Reference

Version: tracks `SKILL.md` §14 (Versioning & Changelog); this document and
`SKILL.md` are versioned as one unit; a change to either that alters what
gets flagged, how a pattern example is written, or the blocking-vs-advisory
mapping bumps the version in `SKILL.md` §14.

This document supports `../SKILL.md` with deeper background on the
methodologies this skill synthesizes. Like the reference documents for
`production-readiness`, `accessibility`, `observability`, `api-design`, and
`database-data-integrity`, and unlike the reference documents for
`context-graph-review`, `multi-pass-verification`,
`structural-pattern-analysis`, `semantic-security-analysis`, and
`credential-exposure-analysis`, which reverse-engineer a single commercial
product, this document summarizes
**public, citable methodology and vendor documentation**. These are primary
sources, cited directly below without "unverified" caveats, though several
are platform-specific (GitHub Actions) where noted rather than universal
across every CI platform.

## 1. Google SRE book: Release Engineering (Ch. 8)

Source: *Site Reliability Engineering* (Beyer, Jones, Petoff, Murphy,
eds.), Google, https://sre.google/sre-book/release-engineering/.

The chapter frames release engineering as its own discipline, distinct
from software engineering, built on four principles this skill draws on
directly:

- **Self-service model.** Teams should be able to release on their own
  schedule using standard, well-documented tooling, rather than depending
  on a release engineer's manual intervention for every release. Review
  relevance: a pipeline that requires an undocumented manual step to
  produce a release is itself a release-engineering gap, parallel to the
  "toil" concept in the SRE book's Ch. 5 that `production-readiness`
  already draws on.
- **High velocity.** Frequent, small releases reduce the delta between
  releases and therefore the risk and diagnostic difficulty of any single
  release; the same principle DORA's batch-size research (§2 below)
  independently arrives at from empirical study rather than SRE practice.
- **Hermetic builds.** A build should be fully reproducible from source:
  independent of the state of the build server, using pinned toolchain and
  dependency versions, so the same input always produces the same output.
  Review relevance: this is the direct basis for this skill's
  build-reproducibility issue category (pinned dependency versions,
  committed lockfiles enforced in CI, not merely present).
- **Enforcement of policies.** The SRE book specifically recommends that
  release policies (required tests passing, required reviews, required
  approvals) be enforced by tooling, not by convention or trust; this is
  the direct basis for this skill's merge-gate/required-check review pass
  and the blocking-vs-advisory convention in `SKILL.md` §6: a policy that
  isn't mechanically enforced by the CI gate isn't actually a policy.

The same chapter (and Ch. 17, "Testing for Reliability") documents
canarying and staged rollout as core release-safety practice, not an
optional extra for teams with spare engineering capacity; the basis for
this skill's progressive-rollout review pass.

## 2. DORA / *Accelerate*: the four keys

Source: Forsgren, Humble, Kim, *Accelerate: The Science of Lean Software
and DevOps* (IT Revolution Press, 2018), and the annual *State of DevOps
Report* (DORA, DevOps Research and Assessment, now part of Google Cloud),
https://dora.dev.

The research program's central empirical finding is that four metrics,
measured together, reliably distinguish elite/high-performing software
delivery organizations from low performers, and (critically for how this
skill uses them) that these metrics move *together*: contrary to the
intuitive assumption that speed trades off against stability, elite
performers score well on both simultaneously.

The four keys:

| Metric | Definition | Elite-performer benchmark (per DORA's published research) | Review relevance |
|---|---|---|---|
| **Deployment frequency** | How often an organization successfully releases to production. | On-demand / multiple times per day. | A change bundled into a large, infrequent release is itself evidence of a lower point on this axis; soft signal only, never a blocking finding (per `SKILL.md` §6). |
| **Lead time for changes** | Time from code committed to code successfully running in production. | Less than one hour (elite); one day to one week (high). | A long-lived feature branch or a PR that has been open for weeks before merge is a leading indicator of degraded lead time; surface it as process feedback. |
| **Change failure rate** | Percentage of deployments causing a failure in production requiring remediation (rollback, hotfix, patch). | 0–15% (elite). | Directly connects to this skill's rollback-safety and progressive-rollout passes: a high-blast-radius change shipped without a staged rollout or tested rollback path is exactly the kind of change that drives change failure rate up when it goes wrong. |
| **Time to restore service (MTTR)** | Time to recover from a production failure. | Less than one hour (elite). | Connects to whether a rollback plan is not just present but *fast*; a rollback that technically works but takes six hours to execute doesn't meaningfully support a low MTTR. |

**Batch size and trunk-based development.** *Accelerate*'s research
associates smaller batch sizes and trunk-based development (short-lived
branches merged frequently into a shared mainline, as opposed to
long-lived feature branches with large, infrequent merges) with better
scores on all four keys; larger batches increase the surface area of any
single release, making it harder to isolate what caused a given failure
and increasing lead time by construction. This is the empirical grounding
for treating "trunk-based vs. long-lived branches" as a DORA-adjacent
review signal, alongside the more general software-engineering argument
for trunk-based development at https://trunkbaseddevelopment.com.

**Why these are soft signals, not gates, in this skill.** DORA's own
research is organizational and statistical: it describes what
distinguishes elite-performing *organizations* over time, not what should
happen to any single PR. Blocking an individual merge because it implies a
less-than-elite deployment frequency would be a category error: DORA
metrics describe a trend to manage, not a per-change defect to fix. This
skill therefore caps every DORA-derived finding at Informational/Low and
marks it advisory-only in the `SKILL.md` §6 table, regardless of how
significant the underlying pattern looks in a single instance.

## 3. Progressive delivery: canary, blue-green, feature flags

- **Canary release**: a new version is deployed to a small subset of
  infrastructure/traffic first, monitored against a control group (the
  rest of the fleet on the previous version), and only promoted to 100%
  if the canary's health signals look acceptable. Documented as a core
  pattern in the Google SRE book's release-engineering and testing
  chapters, and independently described by Martin Fowler
  (https://martinfowler.com/bliki/CanaryRelease.html).
- **Blue-green deployment**: two complete, identical production
  environments ("blue" = current live, "green" = new version); traffic is
  switched from blue to green once the green environment is verified,
  with the old blue environment kept warm as an instant rollback target.
  Documented by Martin Fowler (https://martinfowler.com/bliki/BlueGreenDeployment.html).
  The key release-safety property this skill checks for is not just that
  a blue-green *mechanism* exists in the deploy tooling, but that the
  previous environment is actually kept available long enough to serve as
  a real rollback target, not torn down immediately on cutover.
- **Feature flags at release time**: decoupling *deploy* (code is
  present in production) from *release* (the code path is actually active
  for users) via a runtime toggle. This skill's review interest is
  narrower than general feature-flag hygiene (flag debt, stale flags):
  specifically, at release time, is a flag actually wired to gate the
  risky code path (not merely present in config while the code executes
  unconditionally), and is there a fast, independent disable mechanism
  that doesn't require a new deploy to exercise.

## 4. GitHub Actions security hardening: `pull_request_target` and related risks

Primary sources:

- GitHub Security Lab, "Preventing pwn requests"
  (https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
  the original, widely-cited documentation of the `pull_request_target`
  + untrusted-checkout pattern, coining the "pwn request" term for a fork
  PR obtaining code execution with base-repo secrets.
- GitHub Docs, "Security hardening for GitHub Actions"
  (https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
  GitHub's own current, canonical guidance, covering: `permissions:`
  scoping (least privilege for `GITHUB_TOKEN`), risks of script injection
  via untrusted event context input in `run:` steps, third-party action
  pinning by SHA, and the specific risks of `pull_request_target` and
  `workflow_run` triggers with respect to secrets.
- GitHub Docs, "Events that trigger workflows": documents that
  `pull_request` from a fork PR runs with a read-only `GITHUB_TOKEN` and
  no access to repository secrets by default, while `pull_request_target`
  and `workflow_run` run in the context of the base repository, with its
  full token permissions and secrets, regardless of where the PR came
  from. This asymmetry is the entire basis of the vulnerability class.

### 4.1 The core mechanism, precisely

1. `pull_request_target` (or `workflow_run` triggered by a `pull_request`
   workflow) fires in the base repository's security context: it gets the
   base repo's `secrets.*` and a `GITHUB_TOKEN` scoped per the base repo's
   `permissions:` (default or declared), **regardless of whether the
   triggering PR came from a fork**.
2. If the job then checks out the PR's own head commit
   (`ref: github.event.pull_request.head.sha` or `.head.ref`), rather
   than staying on the base branch, it now has fork-author-controlled
   code physically present in the runner's filesystem.
3. If the job then executes anything from that checkout (a build script,
   a test command, an npm/pip install that runs lifecycle scripts, a
   linter with plugin auto-discovery) the fork PR author's code runs with
   step 1's secrets and token. The PR author does not need write access
   to the repo, does not need the PR to be merged or even reviewed; only
   for the workflow to run, which happens automatically on PR open/sync
   for most configured workflows.

### 4.2 Script/expression injection: a related but distinct risk

Separately from the checkout-based mechanism above, directly interpolating
an untrusted event-context expression into a shell command
(`run: echo "${{ github.event.pull_request.title }}"` or similar with
`.body`, a commit message, or a branch name) allows an attacker to craft
a title/body/branch name containing shell metacharacters that break out of
the intended command. GitHub's hardening guide recommends passing such
values through an environment variable first
(`env: PR_TITLE: ${{ github.event.pull_request.title }}` then
`run: echo "$PR_TITLE"`) so the value is never directly substituted into
the parsed shell command line. This risk exists independent of
`pull_request_target`: it applies to any trigger where the interpolated
field is attacker-controlled, including plain `pull_request`.

### 4.3 Recommended mitigations, per GitHub's own guidance

- Prefer plain `pull_request` for anything that builds/tests/executes
  fork PR code: GitHub's default secret/token withholding for fork PRs
  under this trigger is itself the mitigation.
- When `pull_request_target`/`workflow_run` is genuinely needed (e.g., to
  post a comment back on the PR from a privileged context, label it, or
  run a privileged step against *known, non-PR-controlled* content),
  never combine it with a checkout of the PR head commit followed by
  execution of anything in that checkout. If a build artifact from an
  untrusted job must be consumed by a privileged job, pass it as an
  uploaded/downloaded artifact (data), not by re-checking-out and
  re-executing code in the privileged context.
- Pin every third-party action to a full commit SHA, not a mutable tag:
  GitHub's hardening guide calls this out explicitly as a supply-chain
  control: a tag can be repointed by the action's maintainer (voluntarily
  or via a compromised account) to different, potentially malicious code
  without the SHA pin in your workflow changing.
- Declare `permissions:` explicitly and minimally, at the workflow and/or
  job level, rather than relying on the org/repo default (which, on older
  repositories, can default to broad `read/write` for all scopes).

## 5. Sources

- Google SRE Book: https://sre.google/sre-book/release-engineering/
  (Ch. 8, "Release Engineering"); Ch. 17, "Testing for Reliability"
  (canarying/staged rollout).
- Forsgren, Humble, Kim, *Accelerate: The Science of Lean Software and
  DevOps* (IT Revolution Press, 2018); DORA / *State of DevOps Report*,
  https://dora.dev.
- Trunk-based development: https://trunkbaseddevelopment.com.
- Martin Fowler, "CanaryRelease": https://martinfowler.com/bliki/CanaryRelease.html;
  "BlueGreenDeployment": https://martinfowler.com/bliki/BlueGreenDeployment.html.
- GitHub Security Lab, "Preventing pwn requests":
  https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/.
- GitHub Docs, "Security hardening for GitHub Actions":
  https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions.
- GitHub Docs, "Events that trigger workflows":
  https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows.
