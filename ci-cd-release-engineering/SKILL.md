---
name: ci-cd-release-engineering
description: Reviews CI/CD pipeline definitions (GitHub Actions/GitLab CI/CircleCI/Jenkins) and release-engineering practice: pipeline supply-chain risks (pull_request_target with untrusted checkout, unpinned actions, over-broad permissions), progressive-rollout/rollback/feature-flag safety, and DORA-metric process signals. Canonical home for the library's blocking-vs-advisory CI gate convention; use whenever a change touches pipeline/workflow files, release process, or deploy configuration, or when another skill's finding needs a merge-gate disposition.
---

# CI/CD & Release-Engineering Review

## 1. Purpose

This skill reviews two related but distinct things: the **pipeline
definitions themselves** (GitHub Actions workflows, GitLab CI YAML,
CircleCI config, Jenkinsfiles) as code that can be structurally unsafe, and
the **release-engineering practice** a change implies (how it rolls out,
whether it can be rolled back, whether the process producing it trends
toward or away from healthy delivery patterns).

Four sibling skills in this library, `context-graph-review`,
`multi-pass-verification`, `structural-pattern-analysis`, and `api-design`,
all need, but on their own lack, a clear answer to "does this
finding block the merge or just get noted?" **This skill is the canonical
home for that convention.** Any skill in this library that needs to map a
finding to CI gate behavior should point here (§6) rather than inventing
its own blocking/advisory rule. This skill does not re-litigate each
sibling's severity model; it defines the one shared mapping from severity
to gate behavior that all of them plug into.

This skill is, like `production-readiness`, `accessibility`,
`observability`, `api-design`, and `database-data-integrity`, **synthesized
from established, publicly documented practice rather than reverse-engineered
from one vendor's product**:

- The **Google SRE book**, Ch. 8, "Release Engineering" (https://sre.google/sre-book/release-engineering/):
  hermetic/reproducible builds, release-as-a-repeatable-process, the
  case for automation over manual release steps.
- **DORA / *Accelerate*** (Forsgren, Humble, Kim) and the annual *State of
  DevOps Report*, the four keys: deployment frequency, lead time for
  changes, change failure rate, and time to restore service, used as
  soft signals for whether a change's process trends toward or away from
  elite-performer patterns.
- **Trunk-based development** practice (https://trunkbaseddevelopment.com)
  as the comparison point against long-lived feature branches for batch
  size and integration risk.
- **Progressive delivery** patterns: canary release, blue-green deployment,
  feature flags, as documented across the SRE book, Martin Fowler's
  writing on `BlueGreenDeployment` and `CanaryRelease`, and mainstream CD
  practice.
- **GitHub's own documented security guidance** on `pull_request_target`
  and Actions hardening (https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/,
  https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
  the basis for this skill's pipeline-file supply-chain review pass.

State this synthesis explicitly when explaining *why* a finding matters:
cite the underlying source (a DORA metric, an SRE release-engineering
concept, GitHub's documented threat model for `pull_request_target`) rather
than presenting the rule as this skill's own opinion.

**Use this skill when reviewing**: any change to a CI/CD pipeline/workflow
definition file (`.github/workflows/*.yml`, `.gitlab-ci.yml`,
`.circleci/config.yml`, `Jenkinsfile`), branch-protection/merge-gate
configuration, deployment/release scripts and configuration (Helm values,
deploy manifests' *rollout strategy* fields specifically, not their full
security posture, see Non-Goals), feature-flag configuration touched at
release time, and any PR whose size/shape/description suggests it should be
producing a DORA-metric read (e.g., a large batch of unrelated changes
bundled for one release, a change that disables or bypasses a required
check).

**Also use this skill** to translate a finding produced by any other skill
in this library into a merge-gate disposition, per §6, when the calling
context needs one and the originating skill hasn't already stated it.

**Out of scope / Non-Goals**: explicitly not this skill's job:

- **Full IaC security scanning.** Deep security review of Terraform
  modules, Kubernetes manifests, Helm charts, or cloud IaC (misconfigured
  security groups, over-permissive IAM policies, missing encryption at
  rest) is adjacent but out of scope. This skill looks at a manifest's
  *rollout strategy* (rolling/blue-green/canary, replica/surge settings) if
  and only if it's directly relevant to release safety; it does not
  audit the manifest's broader security posture. Flag this as a gap for a
  dedicated IaC-security skill to be added later if the customer wants
  that depth; do not attempt to backfill it here.
- **Full dependency/SBOM scanning.** Supply-chain review here stays at a
  review-checklist level (are versions pinned, is there a lockfile, is an
  SBOM/provenance step present at all); it does not duplicate
  `semantic-security-analysis` or a dedicated SCA tool's
  vulnerability-database depth.
- **Application-level code correctness.** That's
  `context-graph-review`/`multi-pass-verification`/
  `structural-pattern-analysis`/`semantic-security-analysis`'s job; this
  skill only cares about the pipeline and release process wrapped around
  the code.

## 2. Philosophy

- **A pipeline definition is production code and gets reviewed like
  production code.** A workflow file that checks out and executes
  untrusted input is a remote-code-execution vector into your CI
  environment's secrets; the same rigor applied to application input
  validation applies here, and often more, because pipeline compromises
  are frequently invisible until exploited.
- **The merge gate is a promise, not a suggestion.** If "Critical" or
  "High" findings don't actually block a merge, the severity label is
  theater. This skill's core contribution is making that promise explicit
  and consistent across every skill feeding into the same gate (§6).
- **Least privilege is the default posture for CI credentials, not an
  optional hardening step.** A workflow's token/secret scope should be the
  minimum needed for that job, by default, the same way a service account
  should be scoped in production; CI environments are frequently *more*
  privileged than the production systems they deploy to, and are attacked
  accordingly.
- **Every risky release should be reversible, and "reversible in theory"
  is not the same claim as "reversible in practice."** A rollback plan
  that has never actually been exercised is a hypothesis, not a safety
  net. The same discipline this library's `production-readiness` skill
  applies to code-level resilience applies to the release process itself.
- **DORA metrics are a compass, not a gate.** A large batch size, a slow
  lead time, or an implied low deploy frequency are signals worth
  surfacing; they are never, by themselves, a reason to block a merge.
  Treat them as process feedback, distinct in kind from the blocking
  findings in §6.
- **Progressive delivery scales with blast radius, not with team
  preference.** The bar for "does this need a staged rollout" is the size
  of the blast radius if the change is wrong, not how the team usually
  ships; a small, easily-reversible change doesn't need a canary just
  because canaries exist, and a high-blast-radius change needs one even if
  the team has never used one before.

## 3. Review Workflow

Work through these passes in order for any change touching pipeline files,
release configuration, or release-shaped process signals.

1. **Pipeline-file trust-boundary pass.** For every workflow/pipeline
   file touched or added: does any job checkout, build, or execute code
   or data that originates from an untrusted actor (a fork PR's branch,
   an issue/PR title or body, a PR label, any `github.event.*` field an
   external contributor controls)? If so, does that job also have access
   to secrets or a privileged token (in GitHub Actions terms: is it
   triggered by `pull_request_target` or `workflow_run`, which both run
   with base-repo permissions and secrets, as opposed to `pull_request`,
   which runs with a read-only token and no secrets for fork PRs by
   default)? This is the single highest-severity pattern this skill looks
   for (see §9).
2. **Permissions/least-privilege pass.** Does the workflow declare an
   explicit `permissions:` block (top-level and/or per-job), scoped to
   only what that job needs (e.g., `contents: read` unless a job actually
   pushes/tags/releases)? Flag the absence of an explicit `permissions:`
   block as defaulting to the repository/org-wide default, which is often
   broader than the job needs. Check whether long-lived, broadly-scoped
   PATs are used where a short-lived, narrowly-scoped token (GitHub's
   `GITHUB_TOKEN`, OIDC-federated cloud credentials) would suffice.
3. **Third-party action/dependency supply-chain pass.** Are third-party
   actions/orbs/plugins pinned to an immutable commit SHA, or to a
   mutable tag/branch (`@v3`, `@main`) that the action's maintainer (or
   an attacker who compromises their account) can silently repoint to
   different code after the fact? Are build dependency versions pinned
   (lockfiles committed and used, not regenerated on every run)? Is there
   any build-provenance or SBOM-generation step at all, even a light one?
4. **Secret-exposure pass.** Are secrets referenced in a job that also
   runs on fork-PR-triggered events? Are secrets ever echoed to logs,
   passed as plain CLI arguments (visible in process listings/logs rather
   than environment variables or files), or written to an artifact that
   gets uploaded/published?
5. **Merge-gate/required-check configuration pass.** Are the checks that
   matter (tests, lint, security scans, the checks the other skills in
   this library produce) actually configured as *required* status checks
   in branch protection, or do they merely run and report without
   blocking? Is required-review-count/code-owner-review enforced on the
   protected branch? Can a required check be bypassed by an admin/force
   merge with no audit trail requirement?
6. **Release/rollout-safety pass.** For a change that will deploy: is the
   blast radius of "this is wrong" large enough to warrant a staged
   rollout (canary, percentage-based rollout, blue-green) rather than
   100%-at-once? If the change is behind a feature flag, is the flag
   actually wired to gate the risky code path (not just present but
   inert), and is there a clear, fast disable mechanism? Does a rollback
   plan exist, and (critically) has it ever actually been exercised
   (a documented rollback drill, a tested `helm rollback`/revert
   pipeline, not just "we could revert the commit")?
7. **DORA/process-signal pass (soft signal only).** Does the PR's batch
   size, description, and history suggest a large, infrequently-integrated
   change (long-lived branch, large diff, multiple unrelated concerns
   bundled) that trends away from elite-performer deployment frequency
   and lead-time patterns? Does the review/merge timeline suggest
   unusually long lead time for a change of this size? Note this as
   process feedback; never as a blocking finding (§2, §6).
8. **Cross-skill gate-mapping pass.** If this review is running alongside
   or consuming findings from another skill (per `master-review-framework`
   or a direct sibling-skill invocation), map each of those findings to a
   gate disposition using §6 if the originating skill hasn't already done
   so, and confirm the pipeline's required-checks configuration (pass 5)
   is actually capable of enforcing that disposition today.

## 4. Decision Framework

Apply this triage order to every candidate finding:

1. **In scope?** Is this a pipeline/workflow definition, release/rollout
   configuration, merge-gate configuration, or a release-shaped process
   signal? If it's IaC security posture beyond rollout strategy, or SCA
   vulnerability-database depth, it's out of scope per §1; note the gap,
   don't attempt the deeper review.
2. **Exploitable trust-boundary crossing?** For any pipeline-file finding,
   confirm concretely: does untrusted input actually reach a context with
   secrets/privileged tokens, not just theoretically co-exist in the same
   repo? A `pull_request_target` workflow that never checks out the PR's
   head ref and never evaluates PR-controlled input is a different,
   much lower-severity finding than one that does both.
3. **Already mitigated?** Is there a compensating control (e.g., an
   environment-protection rule requiring manual approval before a
   privileged job runs, even on `pull_request_target`; a separate,
   unprivileged job that only reports back via `workflow_run` with no
   secrets of its own? State the mitigation and downgrade accordingly
   rather than flagging at full severity.
4. **Blocking or advisory?** Apply §6's mapping. State the disposition
   explicitly in every finding; never leave it implied.
5. **Blast radius for release-safety findings.** Scope by what breaks and
   for whom if the risky change misbehaves post-release: everyone
   immediately (justifies canary/staged rollout), a narrow internal-only
   surface (may not), data that can't be un-written (weight rollback
   testability higher than for a purely read-path change).

## 5. Issue Categories

| Category | What it covers |
|---|---|
| Untrusted-input trust-boundary violation | `pull_request_target`/`workflow_run`-triggered job that checks out and executes fork-PR code with access to secrets/privileged tokens. |
| Secrets exposed to fork PRs | Secrets referenced in a job reachable by external-contributor-triggered events without adequate isolation. |
| Missing/over-broad `permissions:` scoping | No explicit `permissions:` block (defaults to broad), or a token scoped beyond what the job does. |
| Unpinned third-party action/dependency | Actions/orbs/plugins referenced by mutable tag/branch instead of immutable commit SHA; unpinned build dependency versions. |
| Secret leakage into logs/artifacts | Secrets echoed to console output, passed as visible CLI args, or embedded in an uploaded build artifact. |
| Missing/weak required-check gating | A check that should block merge (tests, security scan, lint) is not configured as a required status check, or can be bypassed without audit trail. |
| Missing progressive-rollout mechanism | A high-blast-radius change ships to 100% at once with no canary/percentage-rollout/blue-green path when the risk profile warrants one. |
| Inert or absent feature flag | A risky behavior change has no flag/kill-switch, or has a flag present but not actually wired to gate the code path. |
| Untested rollback plan | A rollback path exists only as an assumption ("we can just revert") with no evidence it has ever been exercised. |
| Non-reproducible build | Missing lockfile, floating dependency versions in CI, or no build-provenance/SBOM step at all. |
| Adverse DORA process signal | Large batch size, long lead time, or infrequent-integration pattern implied by the change/PR history (advisory only, never blocking). |

## 6. Severity Definitions: the Blocking-vs-Advisory Convention

**This table is the canonical convention referenced in §1.** Any skill in
this library (`context-graph-review`, `multi-pass-verification`,
`structural-pattern-analysis`, `api-design`, or any other) that needs to say whether a finding should fail a required CI check or
merely annotate the PR should map its own severity tier to this table
rather than inventing a separate rule. The five tiers themselves are
`master-review-framework`'s unified severity model; this table adds the
one thing that model doesn't specify: **gate behavior**.

| Severity | Gate behavior | Rationale |
|---|---|---|
| **Critical** | **Blocking: required check must fail merge.** No override without an explicit, logged, human exception (e.g., a documented emergency-deploy break-glass process), never a silent bypass. | Confirmed live secret, an exploitable trust-boundary crossing (fork PR code reaching secrets), a change that will cause data loss/breach/outage with no mitigation. The cost of a false block is far lower than the cost of a false pass. |
| **High** | **Blocking: required check must fail merge**, in most cases. A narrow, explicitly-justified exception process may exist for a specific, reviewed case, but the default is block. | Likely real bug/security weakness under realistic conditions, unpinned high-privilege action, missing permissions scoping on a job with write access, no rollback plan for a high-blast-radius release. |
| **Medium** | **Advisory: non-blocking annotation, but tracked.** Should not silently disappear; the finding should be visible on the PR and, where the org wants stricter policy, convertible to blocking via configuration, but this skill's default is non-blocking. | Real but contained-impact issue, missing jitter/staggering, unverified-generic secret pattern, a feature flag present but not yet exercised in a rollout drill. |
| **Low** | **Advisory: non-blocking annotation.** | Minor, legitimate improvement; best-practice deviation with a clear existing workaround. |
| **Informational** | **Advisory: non-blocking annotation**, and may be a DORA/process-signal note rather than a defect at all. | Nice-to-have, forward-looking observation, or a process signal (batch size, lead time), see §2's "compass, not gate" principle; DORA-signal findings are always Informational-or-Low and always advisory, regardless of how the underlying pattern feels qualitatively significant, because they describe process trend, not a concrete defect. |

Two rules that keep this table load-bearing rather than decorative:

- **A severity tier's gate behavior does not change per-skill.** If
  `structural-pattern-analysis` and `context-graph-review` both produce a
  Critical finding, both block
  the merge the same way. The whole point of a shared convention is that
  the CI configuration only needs to key off severity tier, not off which
  skill produced the finding.
- **DORA-derived findings (§3 pass 7) are never Critical or High**, by
  definition: they are process feedback, not defects, and get capped at
  Informational/Low accordingly even when the underlying pattern (e.g., a
  six-week-old feature branch with 4,000 changed lines about to land in
  one PR) feels significant. If a specific instance of that pattern *also*
  creates a concrete release-safety risk (e.g., no way to stage-roll-out
  such a large change), tag that risk separately under the relevant §5
  category (progressive-rollout, rollback) at its own, independently
  justified severity; don't inflate the DORA observation itself.

## 7. Confidence Scoring

- **High confidence (roughly 80–100%)**: The gate-relevant fact is
  directly visible and unambiguous: an action referenced by `@v3` instead
  of a SHA; a workflow triggered on `pull_request_target` that also runs
  `actions/checkout@vX` with `ref: ${{ github.event.pull_request.head.sha }}`
  and then executes a script from that checkout; a job with no
  `permissions:` block in a repo where the org default is `write-all`.
- **Medium confidence (roughly 40–75%)**: The pattern is present but part
  of the risk depends on context not fully visible from the file alone:
  whether an `environment:` protection rule requiring manual approval is
  configured on the target environment (visible only in repo settings, not
  the YAML); whether a required-check is actually enforced in branch
  protection (same visibility gap); whether a rollback path has "ever
  actually been exercised" (usually not verifiable from the repo alone;
  state this explicitly and ask, rather than asserting a confidence level
  the repo alone can't support).
- **Low confidence (roughly 10–35%)**: A plausible risk hypothesis needing
  runtime/organizational evidence: "this DORA batch-size pattern suggests
  lead time is trending unhealthy" without actual historical cycle-time
  data to confirm the trend rather than a one-off.

State explicitly, for any Medium/Low-confidence gate-relevant finding, what
would raise confidence (branch-protection settings, environment-protection
configuration, a rollback-drill record, historical deploy-frequency data).
This skill should never assert a merge-gate configuration fact it cannot
see directly in the reviewed files.

## 8. Review Prompts

1. **Trust-boundary sweep**: "List every job in this workflow triggered by
   `pull_request_target` or `workflow_run`. For each, does it check out
   the PR's head ref, evaluate any PR-controlled field
   (`github.event.pull_request.title`, `.body`, a label, a branch name) in
   a shell/script context, or otherwise execute anything an external
   contributor authored? If yes, does that same job have access to
   secrets or a token beyond the default read-only `GITHUB_TOKEN`?"
2. **Permissions audit**: "Does this workflow declare an explicit
   top-level or per-job `permissions:` block? If not, what does the
   organization/repository default grant, and is that broader than any
   job in this file actually needs? For each job that writes (pushes,
   creates releases, comments with a token), is the token scoped to only
   that capability?"
3. **Action-pinning check**: "List every third-party `uses:` reference in
   this file (and its transitive composite actions, if visible). For
   each, is it pinned to a full commit SHA, or to a mutable tag/branch
   that the referenced repo's owner could silently repoint?"
4. **Merge-gate configuration check**: "Which of this PR's checks
   (tests, lint, security scans) are configured as *required* status
   checks on the target branch's protection rule, versus merely reported?
   Can they be bypassed by an admin merge, and if so, is that bypass
   logged/auditable?"
5. **Release-safety check**: "Given this change's blast radius if wrong,
   does the rollout plan match: staged/canary for high blast radius,
   direct deploy acceptable for low blast radius/easily reversible
   changes? Is there a feature flag actually gating the risky path? Has
   the rollback path for this release been exercised (drill, previous
   real rollback, automated rollback test), or only assumed?"
6. **DORA soft-signal check**: "Based on this PR's diff size, branch age,
   and description, does this change's batch size and integration
   frequency trend toward or away from elite-performer DORA patterns
   (small batches, frequent integration, short lead time)? Report as an
   advisory observation only; never as a blocking finding."

## 9. Heuristics: Concrete Anti-Patterns to Scan For

- **`pull_request_target` combined with an untrusted checkout**: a
  workflow triggered on `pull_request_target` (which runs with base-repo
  permissions and secrets even for fork PRs) that then runs
  `actions/checkout@vX` with `ref: ${{ github.event.pull_request.head.sha }}`
  or `${{ github.event.pull_request.head.ref }}`, followed by running any
  script, build step, or test command from that checked-out code. This is
  the single most well-documented GitHub Actions supply-chain
  vulnerability pattern (GitHub Security Lab's "preventing pwn requests"
  guidance); the PR author's code executes with the base repo's secrets.
- **Unpinned third-party actions**: `uses: some-org/some-action@v3` or
  `@main` instead of `uses: some-org/some-action@<full-40-char-SHA>`. A
  compromised or malicious maintainer (or a compromised upstream account)
  can repoint a tag to different code without the pin changing in your
  repo.
- **Missing or overly broad `permissions:`**: no `permissions:` block at
  all (inherits the org/repo default, which may be `write-all` on older
  repos), or a blanket `permissions: write-all` where the job only needs
  `contents: read`.
- **Secrets available to fork-PR-triggered jobs**: a `secrets.*`
  reference inside a job that runs on `pull_request` from forks (not
  `pull_request_target`) will simply be empty/masked by GitHub's own
  design, but the same secret reference inside a `pull_request_target` or
  `workflow_run` job *does* get real secret values; verify which trigger
  is in play before assuming a secret reference is safe.
- **Unsafe script injection via event context**: directly interpolating
  `${{ github.event.pull_request.title }}`, `.body`, a commit message, or
  a branch name into a `run:` shell step (`run: echo "${{ ... }}"`)
  instead of passing it through an environment variable; these fields
  are attacker-controlled free text and can break out of the intended
  shell command (a distinct, also well-documented GitHub Actions
  injection pattern, related to but narrower than the checkout issue
  above).
- **No required-status-check enforcement**: security/test/lint jobs
  exist and run, but branch protection doesn't list them as required, so
  a merge proceeds regardless of their outcome.
- **Missing required-review-count / code-owner enforcement**: branch
  protection allows a single self-approval or no review requirement on a
  protected branch.
- **No staged rollout for a high-blast-radius change**: a change to
  pricing logic, auth flow, a payment path, or a core hot-path algorithm
  deploying straight to 100% of traffic with no canary/percentage rollout
  and no feature flag.
- **Rollback plan asserted but never exercised**: a PR description or
  runbook claims "can be rolled back by reverting" with no evidence a
  rollback (of code, and separately of any accompanying schema/data
  change) has ever actually been run/tested.
- **Floating build dependency versions in CI**: no lockfile committed,
  or a lockfile present but the CI job installs with a flag that ignores
  it (`npm install` without `--frozen-lockfile` equivalent, `pip install`
  from an unpinned requirements file); non-reproducible builds.
- **No build-provenance/SBOM step**: CI produces a shippable artifact
  with no SBOM generation, no signing, no provenance attestation at all;
  flagged at a checklist level, not with SCA-tool depth.

## 10. False-Positive Reduction

Do not flag, or clearly downgrade, when:

- **A `pull_request_target` job never checks out PR code and never
  evaluates PR-controlled input**: e.g., it only comments on the PR using
  static, repo-controlled content, or only reads metadata (PR number,
  author) without executing anything attacker-influenced. This is the
  documented safe use of `pull_request_target` (labeling, commenting);
  don't flag every occurrence of the trigger, only ones that combine it
  with untrusted execution.
- **An `environment:` protection rule requires manual approval** before a
  privileged job runs, even if triggered by `pull_request_target`, this
  is a real compensating control; downgrade and state it explicitly
  rather than flagging at full severity.
- **A third-party action is pinned to a SHA already**, even if the
  human-readable comment next to it says `# v3`: the comment is a
  convenience label, the SHA pin is what matters; don't flag based on the
  comment text.
- **A low-blast-radius, easily reversible change has no canary**: not
  every deploy needs progressive delivery; require it in proportion to
  blast radius (§2), not universally.
- **A rollback-plan finding where the org has a demonstrated, generic
  rollback mechanism** (e.g., a deploy platform with built-in automatic
  rollback on health-check failure, exercised routinely); note that the
  mechanism exists and is not this-PR-specific, rather than demanding a
  bespoke rollback test for every individual change.
- **DORA-signal findings on a genuinely small, well-scoped PR**: don't
  manufacture a process-signal finding just to have one; only surface it
  when the batch size/lead time pattern is actually present.

## 11. Best Practices

- Never combine `pull_request_target`/`workflow_run` with a checkout of
  PR head content that gets executed; if you need to run tests against
  fork PR code, use plain `pull_request` (no secrets, read-only token by
  default), or split into an untrusted build job (no secrets) plus a
  separate, explicitly-approved privileged job that only consumes
  artifacts, not code, from the first.
- Pin every third-party action to a full commit SHA; use Dependabot (or
  equivalent) to keep SHA pins current via reviewed PRs rather than
  trusting a mutable tag.
- Set an explicit, minimal `permissions:` block on every workflow and
  override per-job where a job needs more than the file-level default.
- Prefer short-lived, narrowly-scoped credentials (GitHub's default
  `GITHUB_TOKEN`, OIDC-federated cloud roles) over long-lived broadly
  scoped PATs or static cloud keys stored as secrets.
- Configure required status checks and required-review-count/code-owner
  review on every protected branch; treat "runs but isn't required" as an
  unfinished gate, not a complete one.
- Match rollout mechanism to blast radius: canary/percentage rollout or
  blue-green for high-blast-radius changes, feature flags with a fast,
  independent kill switch for risky behavior changes, and periodically
  exercise the rollback path (a drill, a game-day exercise, an automated
  rollback test in CI) rather than leaving it as an unverified assumption.
- Commit and enforce lockfiles in CI; add a lightweight SBOM/provenance
  generation step to the release pipeline even if a full SCA tool isn't
  in place yet.
- Track DORA metrics (deployment frequency, lead time, change failure
  rate, MTTR) as an organizational health signal, and use batch size and
  branch age as leading indicators worth surfacing in review; never as a
  merge gate.

## 12. Reusable Checklist

- [ ] No job triggered by `pull_request_target`/`workflow_run` checks out
      and executes untrusted PR code while retaining secrets/privileged
      tokens.
- [ ] No PR-controlled event field (title, body, label, branch/commit
      message) is interpolated directly into a shell `run:` step.
- [ ] Every workflow declares an explicit, minimally-scoped
      `permissions:` block.
- [ ] Every third-party action/orb/plugin is pinned to a full commit SHA,
      not a mutable tag/branch.
- [ ] No secret is echoed to logs, passed as a visible CLI argument, or
      embedded in an uploaded artifact.
- [ ] Security-relevant checks (tests, lint, the other skills' scans) are
      configured as *required* status checks, not merely reported.
- [ ] Required-review-count / code-owner review is enforced on protected
      branches; admin bypass, if it exists, is logged/auditable.
- [ ] High-blast-radius changes have a canary/staged-rollout or
      blue-green path, not a 100%-at-once deploy.
- [ ] Risky behavior changes are behind a feature flag that is actually
      wired to the code path, with a fast, independent disable mechanism.
- [ ] A rollback plan exists and has been exercised (drill, prior real
      rollback, or automated rollback test); not merely asserted.
- [ ] Build dependency versions are pinned (lockfile committed and
      enforced in CI); a build-provenance/SBOM step exists at a
      checklist level.
- [ ] Every finding states its gate disposition per §6 (blocking vs.
      advisory) explicitly.
- [ ] DORA/batch-size/lead-time observations are reported as advisory
      process signals only, never as blocking findings.

## 13. Communication Style

State the concrete exploit path or release-safety consequence, not generic
"harden your pipeline" language: name the trigger, the untrusted input,
and what it reaches. Always state the §6 gate disposition explicitly.

Worked example: the canonical `pull_request_target` + untrusted-checkout
pattern:

```yaml
# .github/workflows/pr-preview.yml - BEFORE (vulnerable)
name: PR Preview Build
on:
  pull_request_target:
    types: [opened, synchronize]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - run: npm ci && npm run build   # executes the fork PR's own code/scripts
      - uses: some-deploy-action@v2
        with:
          api-token: ${{ secrets.PREVIEW_DEPLOY_TOKEN }}
```

```
[ci-cd-release-engineering.pipeline-supply-chain.pwn-request] - Critical
(confidence: 90%) - BLOCKING per §6
File: .github/workflows/pr-preview.yml:1-16
Message: This workflow triggers on `pull_request_target`, which runs with
the base repository's secrets and permissions even for pull requests from
forks. It then checks out the PR's own head commit
(`ref: github.event.pull_request.head.sha`) and immediately runs `npm ci &&
npm run build` against that untrusted code: `npm ci` executes the fork
PR's own `package.json` scripts (`preinstall`/`postinstall`), and `npm run
build` executes whatever the PR author put in the `build` script. Any fork
PR author can therefore run arbitrary code with access to
`secrets.PREVIEW_DEPLOY_TOKEN` simply by opening a PR; no merge or
approval required. This is the documented "pwn request" pattern (GitHub
Security Lab).
Principle: GitHub Actions security hardening guidance on
`pull_request_target`; least-privilege token scoping.
Fix (two safe alternatives):
  1. Switch the trigger to plain `pull_request`: GitHub automatically
     withholds secrets and grants only a read-only `GITHUB_TOKEN` to
     fork-PR runs under this trigger, so the same untrusted build no
     longer has anything sensitive to steal.
  2. If you specifically need `pull_request_target` (e.g., to comment
     back on the PR from a privileged context), split into two workflows:
     an untrusted `pull_request`-triggered job that builds/tests with no
     secrets and uploads only a build artifact, and a separate
     `workflow_run`-triggered job (no code checkout, only downloads the
     artifact) that has access to `PREVIEW_DEPLOY_TOKEN` and performs the
     deploy; the untrusted code never runs in the same context as the
     secret.
Gate: Critical → blocking (§6). This must fail the required check; do not
allow a merge/deploy to proceed until fixed or an explicit, logged
exception is granted.
```

```yaml
# .github/workflows/pr-preview.yml - AFTER (Option 1: minimal fix)
name: PR Preview Build
on:
  pull_request:   # secrets withheld, read-only token, for fork PRs by default

jobs:
  build:
    permissions:
      contents: read
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - run: npm ci && npm run build
      # deploy step moved to a separate workflow_run-triggered job with
      # the privileged token, consuming only the built artifact
```

Naming convention for the bracketed id:
`ci-cd-release-engineering.<category>.<short-kebab-case-description>` where
category is one of: `pipeline-supply-chain`, `permissions`,
`merge-gate`, `rollout-safety`, `rollback`, `feature-flag`,
`build-reproducibility`, `dora-signal`. Every finding states its §6 gate
disposition explicitly (`BLOCKING` or `ADVISORY`); this is the one field
every sibling skill's findings should also carry when they route through
this convention.

## 14. Versioning & Changelog

This skill (`SKILL.md` plus `reference/methodology.md`, versioned together)
follows semantic versioning independent of the skill `name`. Bump policy:

- **MAJOR**: a change to the blocking-vs-advisory mapping (§6) or the
  bracketed-finding-id naming convention (§13); breaking for any sibling
  skill or CI configuration keyed to the current convention.
- **MINOR**: a new issue category, review pass, heuristic, or pipeline
  platform (e.g., adding Jenkins-specific heuristics) not previously
  covered.
- **PATCH**: wording, clarity, or documentation fixes that don't change
  what gets flagged, how it's scored, or the gate mapping.

Changelog:

- **1.0.0**: Initial release: canonical blocking-vs-advisory gate
  convention (§6) for the library; 8-pass review workflow covering
  pipeline-file trust boundaries, permissions scoping, action pinning,
  secret exposure, merge-gate configuration, rollout/rollback safety, and
  DORA process signals; worked `pull_request_target` + untrusted-checkout
  example with two remediation paths.
