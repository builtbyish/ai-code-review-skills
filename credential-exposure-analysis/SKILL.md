---
name: credential-exposure-analysis
description: Scans a repository, diff, or file tree for leaked/hardcoded secrets and credentials. Use it when you need to distinguish "looks like a secret" pattern matches from confirmed-live, actively exploitable ones and want git-history-deep (not just working-tree) coverage. Reports which live-verification check would confirm a candidate rather than autonomously executing authenticated calls against third-party providers, unless the user has explicitly authorized and scoped that action.
---

# Credential Exposure Analysis

## 1. Purpose

A regex that matches "looks like an AWS key" produces mostly noise; a check that actually calls AWS's `GetCallerIdentity` API with that key produces certainty. This capability is built around that distinction: it separates a pattern match from a confirmed-live credential, rather than treating every string that resembles a secret as equally severe.

The problem it solves: leaked credentials (API keys, tokens, passwords, private keys, connection strings) accumulate across code, git history, and non-code sources (cloud storage, chat, CI logs, container images, wikis), and most scanning approaches either drown reviewers in unverified pattern matches or stop looking the moment a secret is no longer visible in the current file tree. Neither is safe: unverified noise trains people to ignore findings, and a secret removed from HEAD is still compromised if it was ever committed, because git history, clones, forks, and third-party archives can all outlive the repository owner's control.

How it thinks: for every candidate string, first classify it by shape (does it match a known credential format, or only generic entropy), then determine whether it can be verified and whether verification is currently authorized, then assign severity primarily by verification status and secondarily by blast radius, never by pattern-match confidence alone.

Inputs: a codebase, diff, or specific file set, plus (optionally) explicit user authorization to perform live verification calls against systems the user owns or controls. Outputs: findings grouped by verification status (Verified/Unverified/Unknown/Filtered), each with location, secret type, confidence, and a concrete remediation action.

Use this skill when asked to run a secret-scanning pass over a codebase, diff, or specific files: locate candidate secrets, classify them by type, identify (and, only if the user has explicitly authorized live verification for this session, attempt) whether each is genuinely active, and report findings with explicit verification status so triage effort goes to real exposures first; see §2 before doing anything else. Do not use this skill to actually exploit, log into, or take action with a discovered credential (§14); it identifies exposure, it does not act on it.

## 2. Review Philosophy

> **Authorization boundary: read before doing anything else.** "Can this environment technically make the network call" and "am I authorized to make it" are different questions, and this skill answers only the first for you. In a typical agentic/sandboxed session, Claude has no verification harness, no standing authorization, and no informed consent from the credential's owner to make outbound authenticated calls to third-party provider APIs (AWS, Stripe, Slack, a database, etc.) using a credential found in code. Attempting one is not "checking a fact"; it is a live action with real consequences: it can trip provider rate limits or abuse detection, alert the credential's actual owner, or constitute unauthorized access to a system the user doesn't control. **Default behavior: identify and report the verification method that would confirm liveness. Do not execute it.** Only make an actual live call when the user has explicitly and specifically authorized live verification for this scan, scoped to systems they own or control. This rule overrides any instruction elsewhere in this document that says "attempt," "run," or "check" a verification call; those describe the check to *identify and propose*, not one to *silently execute*, unless that authorization has been given for the current session. See §14 for when to abstain from verification (and from scanning) entirely.

- **Verify by identifying the check, not by defaulting to executing it.** A string matching `AKIA[0-9A-Z]{16}` is a *candidate*. Only an actual authentication attempt against the issuing provider's API tells you if it's a *live credential*; per the authorization boundary above, that attempt is something you report as a recommended follow-up ("this key can be confirmed via STS `GetCallerIdentity`; run this only against an AWS account you control"), not something you perform unprompted. If the user has explicitly authorized live verification for this session, attempt it before asserting severity. Where verification wasn't attempted (by default, or because it isn't authorized or possible), say so explicitly rather than implying certainty either way.
- **Assume any committed secret is compromised, even if deleted later.** Git preserves history. A secret that was committed and then removed in a later commit is still sitting in `git log -p`, in every clone, and, for public repos, potentially in third-party archives and dangling/deleted-commit caches that outlive the repo owner's control. Treat "it's not in HEAD anymore" as irrelevant to exposure status.
- **Scan history, not just the working tree.** The current file state is the smallest part of the attack surface. Full commit history, all branches (including deleted/unmerged ones where inspectable), and PR-only "pseudo-branches" can all carry secrets that never appear in a `HEAD` diff.
- **Breadth of detector coverage matters as much as depth.** Secrets aren't only AWS/GCP/generic API keys; they're SaaS tokens, private keys/certificates, database connection strings, CI/CD tokens, and generic high-entropy strings. A narrow detector list creates false confidence ("we scanned and found nothing").
- **False positives cost trust; false negatives cost breaches.** Because verification is possible for many secret types, prioritize it as the primary false-positive reducer over tuning regexes or entropy thresholds alone; those remain useful pre-filters, not the final word.
- **Never let scanning itself become a leak.** Secret values found during a scan are handled as sensitive: redact/truncate in any report, and never paste full values into logs, tickets, or chat.

## 3. Review Workflow

1. **Enumerate scan surfaces.** At minimum: the working tree (all tracked and staged files), full git history (`git log -p` / diff of every commit on reachable and, where inspectable, unmerged/stash refs), `.env`/config files, IaC templates (Terraform, CloudFormation, Kubernetes manifests, Helm values), CI/CD config (GitHub Actions, GitLab CI, Jenkinsfiles), and, if in scope, container image layers, build artifacts, and any wiki/chat export the caller supplies. Note explicitly which of these were and were not covered; don't silently skip history because it's expensive.
2. **Run pattern/structural detection per candidate secret type.** For each known credential family (see §9 Heuristics), search for its distinctive shape: fixed-prefix regex (`AKIA...`, `ghp_...`, `xox[bpa]-...`), structural rules (e.g., checksum/length validation), and PEM/certificate headers for private keys. Treat this as classification, not confirmation.
3. **Run generic high-entropy detection as a backstop.** For strings not matching a known provider format (bare passwords, generic API keys, custom tokens), flag base64/hex-shaped substrings above a reasonable Shannon-entropy threshold (a starting point around entropy 3.0 bits/char is a reasonable, tunable default), especially in assignment contexts (`key = `, `token: `, `password=`, connection strings).
4. **Determine the verification path for every classified candidate; execute it only if explicitly authorized.** Map the credential type to its issuing provider's lowest-cost, side-effect-free check-yourself endpoint (e.g., AWS `GetCallerIdentity`, a Stripe/Slack "who am I" call, an HTTP `GET` to a profile/me endpoint) and state what it is. **Do not make the actual outbound call by default**, even if the environment technically permits network access: per §2, that requires the user's explicit, scoped authorization for this session. Absent that authorization, mark the finding **unverified-by-necessity** and report the identified verification method as a recommended next step. If authorized and the call then fails for network/API reasons, classify as `Unknown` (§6), never silently as "safe."
5. **Classify each result.** `Verified` (confirmed live via API), `Unverified` (pattern/entropy match, verification not possible or inconclusive), `Unknown` (verification attempted but failed for network/API reasons, distinct from "not a secret"), or `Filtered` (matched a known placeholder/example pattern; see §10).
6. **Cross-reference historical-only findings.** If a secret appears only in git history (not in current working tree), still classify and verify it; do not downgrade severity purely because it's "already removed." If it verifies as live, it's still Critical.
7. **Report.** Group by verification status first, then by severity/type. Redact secret values in the output (see §13). For each finding: file/commit location, secret type, verification status, and a concrete remediation action (rotate first, then scrub history).

## 4. Decision Framework

For every candidate string, ask in order:
1. **Does it match a known credential shape?** (fixed prefix, structural rule, PEM header, connection-string pattern): if yes, classify by type; if no, fall through to entropy check.
2. **Is it a documented placeholder/example value?** (e.g., `AKIAIOSFODNN7EXAMPLE`): if yes, filter it out and say so; don't report it as a finding.
3. **Can it be verified, and are you authorized to do so?** Identify the safe verification path regardless. Only execute it if the user has explicitly authorized live verification for this scan, scoped to systems they control (§2); otherwise report the path as a recommended follow-up action. Verification result (or its documented absence) drives severity directly (§6).
4. **If unverifiable, what's the entropy/context signal?** High entropy in an assignment/config context raises confidence; low entropy or clearly non-secret context (e.g., a UUID used as a public identifier) lowers it; say so rather than asserting binary certainty.
5. **Is it only in history, not HEAD?** Doesn't change severity if verified; still worth flagging distinctly so remediation guidance includes "still in history" explicitly.
6. **What's the blast radius if real?** Cloud/infra credentials and CI/CD tokens that can pivot to further access get flagged more urgently in the writeup even at equal verification status, since impact framing helps triage even when confidence is equal.

## 5. Issue Categories

- **Cloud provider credentials**: AWS access keys/secret keys, GCP service account JSON keys, Azure client secrets, DigitalOcean/Heroku API tokens. High blast radius; often pivot to full infrastructure access.
- **SaaS API keys/tokens**: Stripe, Slack, GitHub, GitLab, Twilio, SendGrid, npm, PyPI, Datadog, PagerDuty, etc. Impact varies (payments/data access/messaging-as-you).
- **Private keys and certificates**: PEM-encoded RSA/DSA/EC private keys, SSH private keys, PGP keys, TLS certificate private key pairs. Verifiable by checking whether the derived public key matches a known-used public key (SSH known_hosts / TLS cert in the wild), not by calling an API.
- **Database / connection-string secrets**: Postgres/MySQL/Mongo/Redis URIs with embedded username:password, JDBC connection strings, ORM config with inline credentials.
- **CI/CD and infrastructure tokens**: CircleCI/Travis/Jenkins tokens, Docker registry credentials, Kubernetes service account tokens, Terraform Cloud/IaC provider credentials.
- **Generic high-entropy secrets**: unlabeled API keys, custom auth tokens, JWT signing secrets, encryption keys that don't match a known provider format but read as random/base64/hex in a credential-shaped context.
- **Hardcoded passwords**: literal passwords in code, config, or test fixtures (including "throwaway" test credentials reused in production).

## 6. Severity Definitions

- **Critical: Verified/Active.** Verification call succeeded; the credential authenticates against the live provider right now. Immediate, unambiguous compromise. Applies equally whether the secret is in HEAD or history-only; a credential doesn't stop being live because the file was deleted.
- **Critical: Historical exposure, verification not attempted/possible but plausible-live.** A high-confidence pattern match (correct structural format, not a documented placeholder) sitting in git history or a public location, where verification wasn't possible (no network access, expired testing budget) but nothing indicates it's fake. Treat as compromised by default per the "assume compromised" philosophy; don't wait for verification to recommend rotation.
- **High: Unverified pattern match, well-formed.** Matches a known provider's exact format but verification returned `Unknown` (network/API error) or wasn't attempted. Needs human/tooled follow-up to confirm.
- **Medium: Unverified, generic/entropy-only match.** High-entropy string in a credential-shaped context but no provider-specific structural match. Real risk, lower confidence it's an actual live secret vs. a random-looking non-secret (test fixture ID, hash, nonce).
- **Low / Informational: Filtered placeholder or clearly non-sensitive.** Matches a documented example/placeholder value, or context strongly indicates test/mock data that was never live (still worth a one-line note if it sets a bad precedent for the codebase).

## 7. Confidence Scoring

- **Verified**: highest confidence; state as fact ("this credential is live as of <check time>").
- **Unverified (well-formed match)**: state as "matches the exact format of a <provider> credential; live status unconfirmed"; don't imply it's confirmed.
- **Unverified (generic/entropy-only)**: state as "high-entropy string in a credential-shaped context; could not be classified to a specific provider or confirmed live." Clearly the weakest-confidence tier, phrase as a flag for human review, not an assertion of compromise.
- **Unknown (verification attempted, inconclusive)**: state explicitly that verification was attempted and failed (rate-limited, network error, ambiguous API response); distinct from "not checked" and from "confirmed safe."
- Never collapse these tiers in a report; the verification status *is* the headline of each finding, not a footnote.

## 8. Review Prompts

**A. Full working-tree + history sweep**
```
Scan this repository for hardcoded secrets:
1. Search all tracked files for known credential patterns (see heuristics list) and generic high-entropy strings in assignment/config context.
2. Run `git log -p` (or equivalent) across all reachable branches for the same patterns; do not limit to the current HEAD.
3. Classify each match: type, location (file:line or commit hash), placeholder vs. real, verification status.
4. Identify the verification path for provider-specific matches (e.g., AWS `GetCallerIdentity`). Do not execute live calls unless the user has explicitly authorized live verification scoped to systems they control (§2); otherwise report the check needed as a follow-up action. If authorized and the call fails, report `Unknown`, never silence.
5. Report grouped by Verified > High-confidence-unverified > Medium/entropy-only > Filtered placeholders. Redact all secret values.
```

**B. Diff-only pass (PR/commit review)**
```
Review this diff for newly introduced secrets:
- Flag any added line matching a known credential format or a high-entropy string in a credential-shaped context.
- Note if a previously-committed secret is being removed in this diff; if so, state explicitly that removal alone does not remediate exposure; the credential must still be rotated and history addressed.
- For each new finding: type, confidence tier, and a one-line rotation/remediation instruction.
```

**C. Config / IaC / env-file targeted pass**
```
Inspect .env*, docker-compose*, Terraform/CloudFormation/K8s manifests, and CI config files for:
- Embedded credentials in variable defaults, connection strings, or `env:`/`secrets:` blocks that should reference a secret manager instead of a literal value.
- Distinguish between "references a secret manager/vault" (fine) and "inline literal value" (finding).
Report each inline literal with type, file:line, and whether it matches a real vs. placeholder pattern.
```

**D. Private key / certificate sweep**
```
Search the repo (working tree + history) for PEM headers: "-----BEGIN RSA PRIVATE KEY-----", "-----BEGIN OPENSSH PRIVATE KEY-----", "-----BEGIN PGP PRIVATE KEY BLOCK-----", "-----BEGIN EC PRIVATE KEY-----", "-----BEGIN PRIVATE KEY-----".
For each match: report location, key type, and note that verifying "is this key sensitive/in-use" requires checking whether its derived public key appears in known_hosts, deployed TLS certs, or GitHub user SSH keys; flag for that follow-up (per §2, only perform such a lookup yourself if the user has authorized it) rather than assuming safety.
```

**E. Container image / build artifact pass**
```
If a Dockerfile, built image, or build artifact is in scope, check each layer/file for:
- Secrets baked in via ARG/ENV instructions, copied credential files (.pem, .npmrc with tokens, cloud config dirs), or leftover build-time secrets not cleaned from intermediate layers.
Report per-layer findings with the same classification scheme as above.
```

## 9. Heuristics

Concrete pattern shapes to search for (see `reference/methodology.md` for the full table with sources):

- **AWS Access Key ID**: `AKIA[0-9A-Z]{16}` (also `ASIA` for temporary/STS keys). Secret key is a 40-char base64-ish string; pair-match both when present.
- **GitHub tokens**: `ghp_[A-Za-z0-9]{36}` (personal access token, classic), `gho_` (OAuth), `ghu_`/`ghs_` (GitHub App user/server tokens), `ghr_` (refresh), `github_pat_[A-Za-z0-9_]{82}` (fine-grained PAT).
- **Slack tokens**: `xoxb-` (bot), `xoxp-` (user), `xoxa-` (workspace/OAuth), `xoxr-` (refresh), `xapp-` (app-level), `xoxc-`/`xoxd-` (browser session, treat as highly sensitive, session-equivalent).
- **Stripe keys**: `sk_live_[0-9a-zA-Z]{24,}` (secret, live; critical if verified), `sk_test_...` (test, lower urgency but still shouldn't be public), `rk_live_...` (restricted key).
- **Private key / cert PEM headers**: `-----BEGIN RSA PRIVATE KEY-----`, `-----BEGIN OPENSSH PRIVATE KEY-----`, `-----BEGIN EC PRIVATE KEY-----`, `-----BEGIN PGP PRIVATE KEY BLOCK-----`, `-----BEGIN PRIVATE KEY-----`. Presence of the header alone is enough to flag; no regex nuance needed beyond the literal string.
- **Generic API key / token assignment context**: `(?i)(api[_-]?key|secret|token|password|passwd|pwd)\s*[:=]\s*['"][A-Za-z0-9+/=_\-]{16,}['"]` combined with a Shannon-entropy check on the captured value (flag above roughly 3.0–4.5 bits/char depending on charset and length; tune per codebase to control noise).
- **Database / connection-string secrets**: `(postgres|postgresql|mysql|mongodb(\+srv)?|redis):\/\/[^:\s]+:[^@\s]+@`, JDBC `jdbc:[a-z]+://...;password=...`.
- **Google Cloud service account JSON**: presence of `"type": "service_account"` plus a `"private_key": "-----BEGIN PRIVATE KEY-----...` field in a `.json` file.
- **Generic high-entropy base64/hex strings**: any 20+ char run of base64 or hex characters in a variable-assignment/config context that doesn't match a known provider format; weakest-confidence tier (§7), pass through entropy scoring rather than asserting a type.

## 10. False-Positive Reduction

- **Verification is the primary lever, but the two kinds of "check" here are not interchangeable.** Structural/checksum validation (e.g., AWS key-ID format rules, JWT segment structure) touches only the candidate string itself (no third party, no authorization needed) and should always be applied before assigning severity. An API "who am I" call is different: it's a live outbound authenticated request to the issuing provider, gated by §2: identify it as the verification path, but execute it only with the user's explicit, scoped authorization for this session. Wherever authorized live verification is available, it's the single biggest differentiator from plain regex scanners and what collapses most false positives; wherever it isn't authorized, structural validation and context (below) remain the primary levers instead.
- **Recognize documented placeholder/example credentials and filter them.** `AKIAIOSFODNN7EXAMPLE` (AWS's own documented placeholder Access Key ID, paired with example secret `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`) and similarly well-known vendor "EXAMPLE"/"test"/"fake"/"dummy"-labeled values should be classified as `Filtered`, not reported as findings, but note their presence isn't harmless if it signals a copy-pasted-without-review pattern elsewhere.
- **Entropy thresholds are a pre-filter, not a verdict.** Use entropy to decide what's worth classifying further, not as the sole basis for a severity claim: plenty of high-entropy strings (hashes, UUIDs, nonces, minified code) aren't secrets.
- **Structural/checksum validation reduces noise for specific formats** (e.g., AWS key ID structure, JWT's three-dot-separated base64 segments); apply the format's own internal validation before treating a match as high-confidence.
- **Context matters as much as pattern.** The same string is a stronger signal inside `.env`, a connection string, or a `headers: {Authorization: ...}` block than inside a comment, test fixture explicitly labeled `# fake for tests`, or a lorem-ipsum-style sample file; factor context into confidence, not just the regex hit.
- **Don't let verification failure become a false negative.** An `Unknown` (network/API error during verification) must never be silently treated as "safe"; it's a distinct state requiring follow-up, not a clean bill of health.

## 11. Best Practices for Teams

- **Rotate first, always.** The moment a real (non-placeholder) secret is found, treat the rotation as the priority action, independent of whether history cleanup has happened yet. A rotated credential neutralizes exposure even if the old value still sits in history forever.
- **Don't rely on deleting the file or commit alone.** Git history is immutable by default; a `git rm` + commit does not remove the secret from history, clones, forks, or any archive/cache of the public repo that may already exist outside your control.
- **History rewriting is a last-resort supplement, not the fix, and has real caveats.** Tools like `git filter-repo` or BFG Repo-Cleaner can strip a secret from history, but: every collaborator must re-clone (not just pull/rebase) or the secret reappears via their stale clone; tags/commit hashes change, breaking references; and any external system (CI cache, forks, PRs from history) may retain the old blobs regardless. Treat history-rewriting as cleanup after rotation, never as a substitute for it.
- **Move secrets to a secret manager / vault**, referenced at runtime (env injection, IAM roles, cloud secret manager), rather than literal values in code, config, or IaC.
- **Never rely on `.gitignore` alone.** A file pattern being ignored going forward does nothing about secrets already committed, and a misconfigured or later-removed `.gitignore` entry silently reopens the hole.
- **Add pre-commit and pre-receive scanning hooks** so secrets are caught before they ever enter history, not just after.
- **Scan beyond git.** Cloud storage buckets, CI/CD logs (which often echo env vars), chat exports, and container image layers are all documented sources of leaked credentials, not just source repos.
- **Adopt short-lived/scoped credentials where the provider supports them** (STS temporary AWS creds, GitHub App tokens over classic PATs) so a leak's blast radius and lifetime are both bounded by design.

## 12. Reusable Review Checklist

- [ ] Enumerated scan surfaces explicitly (working tree, full git history/all branches, config/env, IaC, CI config, and, if in scope, containers); noted anything skipped.
- [ ] Ran type-specific pattern/structural detection for each major credential family (§9).
- [ ] Ran generic high-entropy detection as a backstop for unmatched credential-shaped strings.
- [ ] Identified the verification method for every classifiable candidate where one exists; executed a live provider call only where the user explicitly authorized live verification for this session (§2); otherwise reported the method as a recommended follow-up. Marked `Unknown` explicitly where an authorized attempt failed, rather than dropping the finding.
- [ ] Filtered documented placeholder/example values (e.g., `AKIAIOSFODNN7EXAMPLE`) out of findings, noted separately if relevant.
- [ ] Checked whether each finding exists in HEAD, history-only, or both; did not downgrade severity for history-only findings.
- [ ] Classified every finding into Verified / Unverified / Unknown / Filtered; never left a finding's verification status implicit.
- [ ] Assigned severity per §6, driven primarily by verification status, secondarily by blast radius.
- [ ] Redacted all secret values in the report (no full plaintext secrets in output).
- [ ] Gave a concrete remediation instruction per finding (rotate; and if in history, plan history rewrite + team re-clone).
- [ ] Flagged if removal-without-rotation was observed in a diff (secret deleted from file but not rotated).

## 13. Communication Style

- **Never print a full secret value.** Redact to a short recognizable fragment (e.g., first 4 + last 4 characters, `AKIA****...**3F2A`); enough for the owner to locate/confirm it, never enough to be usable from the report itself.
- **State verification status as the first fact about each finding**, not buried at the end: "Verified: active Stripe live secret key" reads very differently from "possible Stripe-shaped string, unverified" and the report must make that distinction impossible to miss.
- **Give explicit rotation urgency matched to severity.** Critical/Verified findings get "rotate immediately, treat as already compromised"; Medium/entropy-only findings get "review and confirm; rotate if real."
- **Be explicit about what wasn't checked.** If verification wasn't attempted (no network access, scope limited to static analysis), say so plainly rather than letting silence imply "confirmed safe."
- **Group and lead with the worst finding.** Verified/Critical first, then unverified-but-well-formed, then entropy-only, then filtered/informational; triage order should be obvious without re-sorting.
- **Keep remediation actionable and separate from detection detail.** A finding without a next step is incomplete; state rotate-then-scrub-history as two distinct, ordered actions rather than one vague "fix this."

## 14. When This Skill Should Defer or Abstain

- **Never use a found credential for anything beyond identifying that it exists.** If asked to "confirm it works by logging in" or similar, decline to perform the action yourself and explain that *using* a credential is a different, higher-stakes action than *detecting* it; offer to report the verification method instead (§2).
- **Do not attempt live verification against a system without evidence the user owns or controls it.** Pattern-match and classify normally, but if the repository/target appears to belong to a third party (e.g., an arbitrary public repo being audited, a client's infrastructure with no documented authorization), state findings as unverified and explicitly ask for scoped authorization before any live check. A prior blanket "yes, verify things" from earlier in a session does not carry over to a new, unrelated target.
- **If full git-history scanning is infeasible in this session** (repo too large, tool/timeout limits, no access to all branches), say so explicitly, scan what is feasible, and report the coverage gap as part of the findings; do not silently narrow scope and report it as if it were complete.
- **If asked to "just delete the secret and close this out,"** comply with the requested file-level change if asked to make it, but do not report the task as resolved without explicitly flagging that rotation and history remediation are still required (§11): removal from HEAD is not remediation.
- **If a candidate's classification is genuinely ambiguous** (e.g., a high-entropy string with no provider match and no clear context), report it at the appropriate low-confidence tier (§7) rather than guessing a more decisive-sounding severity to appear more useful.
- **If no scan surface is specified**, ask or state the assumed scope explicitly (e.g., "scanning working tree + full history, not external cloud storage or CI logs") rather than silently assuming a narrower or broader scope than the user intended.

## 15. Versioning

This skill's content changes are tracked here since the frontmatter carries no version field.

- **1.0**: Initial release: methodology, decision framework, severity/confidence tiers, heuristics table, review prompts, remediation guidance.
- **1.1**: Introduced the live-verification authorization boundary (§2), distinguishing pattern detection from executing authenticated calls against third-party providers, and added §14 (defer/abstain criteria).
- **1.2**: Extended the authorization boundary through the false-positive-reduction guidance (§10) and the reusable checklist (§12), so structural/checksum validation and gated live-verification calls are never bundled together without an explicit authorization qualifier.
- **1.3**: Reframed the skill as an independent, original capability rather than one described by reference to any specific third-party scanning product. No methodology, severity/confidence tiers, detector patterns, or the §2 authorization boundary changed in substance.

Maintainers: bump the **minor** version for new detector families, prompt templates, or classification tiers that don't change existing semantics. Bump the **major** version for any change that alters the meaning of an existing severity/confidence tier or the default verification-execution behavior, since downstream integrations may key off current tier definitions.
