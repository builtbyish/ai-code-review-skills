# Credential Exposure Analysis: Methodology Reference

This document supports `../SKILL.md` with deeper background on how secret detection, live verification, and remediation are approached, including citations to genuine public platform documentation where a claim rests on a specific vendor's own published format or behavior (AWS, GitHub, Slack). Claims about general engineering practice are stated as such; where a specific mechanism could not be pinned to a single authoritative source, that uncertainty is noted rather than stated as fact.

## 1. The problem this addresses

Leaked credentials (API keys, passwords, tokens, private keys) accumulate across the software development lifecycle and can trigger security breaches, legal exposure, and reputational damage. The core engineering insight that separates a useful scanner from a noisy one is **live verification**: rather than only pattern-matching a string that looks like a credential, a mature scanning approach attempts to actually authenticate with the issuing provider to confirm the credential is active right now, and reports that distinction explicitly instead of treating every pattern hit as equally severe.

## 2. How detection works: regex/structural detectors + entropy + verification

A layered approach performs best in practice:

1. **Preflight string comparison**: cheap literal/keyword substring checks run before the more expensive regex matching, purely for performance at scale on large codebases and histories.
2. **Regex/structural detectors per credential type**: one detector per supported secret type (see §3), each with its own regex and, where applicable, structural validation (e.g., checksum or fixed-length rules for the type).
3. **Entropy-based detection as a backstop**: Shannon-entropy filtering for generic/unverified findings, used to reduce noise on generic high-entropy string matches that don't map to a specific provider format. A starting threshold around entropy 3.0 bits/char is a reasonable, tunable default.
4. **Live verification**: for supported types, an actual authenticated (or auth-attempt) API call against the credential's issuing provider. Canonical example: for an AWS key, calling the `GetCallerIdentity` STS API; for a Stripe key, making a request the API can only reject on invalid credentials, not a state-changing call.

The verification-first philosophy, prioritizing "is this specific credential live" over "how many distinct patterns can be detected," is what separates high-confidence findings from string-matching noise, and it's why §2 of SKILL.md treats verification status as the headline of a finding rather than a footnote.

## 3. Detector breadth matters as much as depth

A narrow detector list creates false confidence ("we scanned and found nothing"). Detector coverage should span:

- Cloud providers: AWS, GCP, Azure, and smaller cloud/infra vendors.
- SaaS/dev-tool APIs: Stripe, Slack, GitHub, GitLab, Twilio, SendGrid, npm, PyPI, Datadog, PagerDuty, Cloudflare, Hugging Face, and many more.
- Private keys/certificates: RSA/DSA/EC/OpenSSH/PGP PEM-format keys, SSL private keys.
- Database credentials and connection strings.
- Generic/custom detectors: user-definable via a keyword + regex + (optionally) a verification callback mechanism (see §7).

The exact number of distinct credential-type detectors in any given implementation is a moving target as new provider formats appear; treat any specific count as approximate and dated, not a fixed spec.

## 4. Scan sources: beyond git, and beyond the working tree

Credential exposure isn't limited to a single git checkout. A thorough scan surface includes:

- **Version control**: git (any repo via URL or local path), hosted git platforms (including org-wide scans).
- **Cloud storage**: object storage buckets (e.g., S3-compatible storage, Google Cloud Storage), with appropriate IAM/role support.
- **Containers**: image layers, including intermediate build layers that may retain build-time secrets even if the final layer doesn't.
- **Filesystem**: arbitrary local paths, piped/stdin input.
- **CI/CD and dev tools**: CI providers (CircleCI, Travis CI, Jenkins, GitHub Actions, GitLab CI), API testing tools, log aggregation/search systems.
- **Collaboration/enterprise sources**: chat exports, wikis, ticketing systems, anywhere a credential might get pasted for "just a second."

Critically, git scanning should be **history-deep by default**, not limited to the current `HEAD`:

- The entire commit history of each branch should be scanned, diffing each commit and running detectors (regex + entropy) against every diff, not just the latest snapshot.
- Secrets can live in **dangling or deleted-branch commits**: hosted git platforms commonly preserve commits reachable from closed/merged pull requests or from forks even after the source branch is deleted or a PR is squash-merged, via server-side references that don't appear in the normal branch list. A thorough historical scan should attempt to enumerate these reachable-but-not-visibly-branched commits, not just the branches currently listed. This is the technical goal behind what this reference generically calls a **dangling-commit / deleted-branch history scan**, regardless of what any specific tool calls the feature.
- Separately, public event archives and mirrors of hosted git platforms can preserve commits even after a developer force-pushes or deletes them, meaning secrets pushed even briefly to a public repo can remain discoverable indefinitely outside the repo owner's control. This is a key reason to treat any public commit (even a quickly-reverted one) as a permanent exposure (see SKILL.md §2, "assume any committed secret is compromised, even if deleted later").

## 5. Verification mechanics and result classification

Every finding is classified into one of four states (see SKILL.md §6–§7 for how these drive severity):

- **Verified**: the detector successfully authenticated against the live provider API using the found credential. Treated as an active, exploitable threat.
- **Unverified**: the pattern/structural match fired, but verification did not confirm validity (could mean expired, revoked, fake, or simply that verification wasn't attempted for that type).
- **Unknown**: verification was *attempted* but could not be completed due to network error, provider API error, or similar; explicitly distinct from "unverified," since it says nothing about the credential's actual validity.
- **Filtered**: results excluded from findings because they matched a known placeholder/example value or an applied noise filter (e.g., an entropy threshold below the configured cutoff).

Verification is per-provider and often non-trivial:

- AWS: `GetCallerIdentity` STS call: read-only, no side effects, immediately confirms key validity and often account identity.
- Stripe: an authenticated request the API rejects only on invalid credentials, not a state-changing call.
- A well-designed check targets a side-effect-free "who am I" / profile-lookup endpoint wherever the provider offers one, specifically to avoid any state change from the act of verifying.
- Provider responses vary in shape: not every provider signals validity with HTTP 200: some return a rate-limit status (e.g., HTTP 429) for a credential that is nonetheless valid, and some signal validity in the response body rather than the status code, meaning verification logic is necessarily provider-specific, not a single generic check.
- Maintaining broad verification coverage at scale requires valid + invalid test-case pairs per detector, which is a continuous engineering burden, not a one-time build.

**Note on applying this to an assistant, not a purpose-built scanning binary:** everything above describes what a dedicated scanning tool (built with per-provider verification code and its own operator's standing authorization to run it) actually does. An LLM-based assistant following this methodology is not that kind of harness: it has no standing authorization to make outbound authenticated calls to arbitrary third-party provider APIs using a credential found in someone's code. SKILL.md §2 sets the actual operating rule: identify and report the verification method, execute it only with the user's explicit, scoped authorization. Do not treat this section as license to autonomously replicate these API calls.

## 6. Private key verification: public-key usage matching

Private keys can't be "verified" by calling an API with the key itself the way a bearer token can. The applicable technique instead: extract the *public* key component from a found private key, and check whether that derived public key appears in a large corpus of public keys known to be in active use (e.g., users' published SSH public keys, or TLS certificates observed in the wild). Because only the *derived public key* is transmitted or checked, never the private key material itself, the private key doesn't need to leave the environment where the scan runs.

This turns "is this a real private-key format" (a mostly-useless fact, since any generated key matches the format) into "is this specific private key actually in use somewhere reachable," a much stronger signal of real exposure. The same class of technique reportedly extends to basic password-cracking of encrypted private keys, to widen coverage to passphrase-protected keys. Whatever a specific implementation names this capability, the generic technical description here, **private-key usage verification via public-key fingerprint matching**, is what matters for applying the methodology.

## 7. Custom/organization-specific detectors

Teams commonly need to define custom regex-based detectors for internal/proprietary credential formats without waiting for a built-in detector to be shipped for them. A custom detector typically requires: a fixed literal keyword for fast preflighting, one or more regex patterns for the value shape, and (optionally) a callback/webhook endpoint that candidate matches get sent to, where a success response marks the candidate verified. Additional tunables commonly include entropy thresholds and excluded-word lists to suppress known-noisy matches.

## 8. Remediation guidance and git-history-rewrite caveats

- **Rotate immediately, and treat the credential as compromised the moment it's found**, regardless of whether it was found live in HEAD, buried in history, or looks like test data. Public repos are continuously scanned by automated bots; exposed credentials can be discovered and abused within minutes.
- **Deleting the file/commit does not remove exposure.** The secret remains in git's history (every clone has it) until history is actively rewritten, and even that has limits (see below).
- **History rewriting is a supplementary cleanup step, not a substitute for rotation**, typically done with a history-rewriting tool (e.g., `git filter-repo`, the modern recommended successor to `git filter-branch`, or an established third-party history-scrubbing tool). Known caveats repeatedly observed in practice:
  - Every collaborator must fully re-clone (not merely `pull`/`fetch`+`rebase`) or their stale local clone still contains the purged secret and can reintroduce it on a future push.
  - Rewriting history changes commit hashes, which breaks existing PR links, CI caches keyed on commit SHA, and any external reference to the old history.
  - Forks, cached CI artifacts, and any point where the pre-rewrite history was already cloned or archived (including third-party scanners/archives) may retain the secret regardless of what's done to the canonical repo.
- **This is why verified-live findings are Critical even when history-only**: rotation neutralizes the exposure going forward regardless of whether history cleanup ever fully succeeds; history rewriting alone, without rotation, does not.

## 9. Secret-type-to-pattern reference table

All example values below are well-known, publicly documented placeholder/example credentials (never real, never fabricated-to-look-real). Use these as pattern skeletons, not as literal values to search for verbatim (a real scan should match the *shape*, and separately special-case known placeholders to filter them out; see SKILL.md §10).

| Secret type | Pattern shape | Public example / placeholder | Notes |
|---|---|---|---|
| AWS Access Key ID | `AKIA[0-9A-Z]{16}` (long-term); `ASIA[0-9A-Z]{16}` (STS/temporary) | `AKIAIOSFODNN7EXAMPLE` | AWS's own documented placeholder, used throughout AWS docs. Verify via STS `GetCallerIdentity`. |
| AWS Secret Access Key | 40-char mixed-case base64-ish string, paired with an Access Key ID | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | Meaningless alone; verification requires the paired Access Key ID. |
| GitHub PAT (classic) | `ghp_[A-Za-z0-9]{36}` | - | 40 chars total (prefix + 36). |
| GitHub OAuth token | `gho_[A-Za-z0-9]{36}` | - | |
| GitHub App user-to-server token | `ghu_[A-Za-z0-9]{36}` | - | |
| GitHub App server-to-server token | `ghs_[A-Za-z0-9]{36}` | - | |
| GitHub App refresh token | `ghr_[A-Za-z0-9]{36}` | - | |
| GitHub fine-grained PAT | `github_pat_[A-Za-z0-9_]{82}` | - | 93 chars total. |
| Slack bot token | `xoxb-[0-9A-Za-z-]+` | - | |
| Slack user token | `xoxp-[0-9A-Za-z-]+` | - | |
| Slack workspace/OAuth token | `xoxa-[0-9A-Za-z-]+` | - | |
| Slack refresh token | `xoxr-[0-9A-Za-z-]+` | - | |
| Slack app-level token | `xapp-[0-9A-Za-z-]+` | - | |
| Slack browser session tokens | `xoxc-...`, `xoxd-...` | - | Session-equivalent; treat as highly sensitive. |
| Stripe secret key (live) | `sk_live_[0-9a-zA-Z]{24,}` | - | Live keys are highest urgency; `sk_test_...` exists for test mode. |
| Stripe restricted key | `rk_live_[0-9a-zA-Z]{24,}` | - | |
| Private key (generic PEM) | literal header `-----BEGIN PRIVATE KEY-----` | - | Header presence alone is a strong signal; confirm sensitivity via public-key fingerprint matching (§6), not regex alone. |
| Private key (RSA) | `-----BEGIN RSA PRIVATE KEY-----` | - | |
| Private key (OpenSSH) | `-----BEGIN OPENSSH PRIVATE KEY-----` | - | |
| Private key (EC) | `-----BEGIN EC PRIVATE KEY-----` | - | |
| PGP private key | `-----BEGIN PGP PRIVATE KEY BLOCK-----` | - | |
| GCP service account key | JSON with `"type": "service_account"` + `"private_key": "-----BEGIN PRIVATE KEY-----..."` field | - | Usually shipped as a `.json` credentials file. |
| Database connection string | `(postgres\|postgresql\|mysql\|mongodb(\+srv)?\|redis)://[^:\s]+:[^@\s]+@` | - | Embedded `user:password@host` pattern. |
| JDBC connection string | `jdbc:[a-z]+://[^;]+;.*password=[^;\s]+` | - | |
| Generic API key/token assignment | `(?i)(api[_-]?key\|secret\|token\|password)\s*[:=]\s*['"][A-Za-z0-9+/=_\-]{16,}['"]` | - | Pre-filter for entropy scoring; not provider-specific. |
| Generic high-entropy string | any 20+ char base64/hex run in credential-shaped context, Shannon entropy above ~3.0-4.5 bits/char depending on charset | - | Weakest-confidence tier; a starting entropy threshold around 3.0 is a reasonable default. |

Sources for this table: GitHub token prefix formats: [github.blog/changelog/2021-03-04-authentication-token-format-updates](https://github.blog/changelog/2021-03-04-authentication-token-format-updates/) and [github.blog engineering post on new token formats](https://github.blog/engineering/platform-security/behind-githubs-new-authentication-token-formats/) (also notes the new prefixed format was designed to cut false-positive scanning rates to ~0.5%, itself a data point on why structural/prefix-based detection outperforms bare entropy scanning). Slack token prefixes: [Slack API docs, token types](https://api.slack.com/authentication/token-types) and [docs.slack.dev/authentication/tokens](https://docs.slack.dev/authentication/tokens/). AWS example credential pair: AWS IAM/STS documentation, consistently reused across [docs.aws.amazon.com IAM access-keys guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) and the [STS GetAccessKeyInfo API reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetAccessKeyInfo.html).

## 10. Scope notes

- Detector-count claims for any specific implementation are a moving target and should be treated as approximate and dated, not a fixed spec.
- The exact Shannon-entropy default threshold and its tunability are described here as "starting around 3.0" bits/char as a reasonable general default; precise numeric defaults (e.g., separate thresholds for base64 vs. hex charsets) vary by implementation and should be tuned per codebase rather than treated as a universal constant.
- Git-history-rewrite remediation guidance (rotate-then-rewrite, re-clone requirements) is well-established general secrets-remediation practice, presented here as best-practice consensus rather than a single primary source's verbatim guidance.
- Enterprise/collaboration-source coverage (ticketing systems, wikis, chat platforms, document stores) is included here as a scope reminder; the operational detail of scanning any specific one of these is outside this reference's scope.
