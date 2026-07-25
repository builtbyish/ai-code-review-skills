# Threat-Modeling Methodology: Reference

Version: tracks `SKILL.md` §14 (Versioning & Changelog); this document and
`SKILL.md` are versioned as one unit; a change to either that alters what
gets flagged or how a pattern example is written bumps the version in
`SKILL.md` §14.

This document supports `../SKILL.md` with deeper background on the public,
citable methodologies this skill synthesizes. Like `production-readiness`'s
reference (Twelve-Factor/SRE), this is **not** reverse-engineered from a
single commercial product; threat modeling as a discipline predates and
sits outside any one vendor's tooling. The sources below are primary,
publicly documented methodology, cited directly.

## 1. STRIDE: origin and definition

Source: Loren Kohnfelder and Praerit Garg, Microsoft, 1999 ("The Threats to
Our Products" internal memo); popularized and formalized in Microsoft's
threat-modeling practice and Adam Shostack's *Threat Modeling: Designing for
Security* (Wiley, 2014). Microsoft's current public documentation:
https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
(Threat Modeling Tool threats reference) and the STRIDE overview at
https://learn.microsoft.com/en-us/previous-versions/commerce-server/ee823878(v=cs.20).

STRIDE is a mnemonic mapping six threat categories to the six security
properties they violate:

| Letter | Threat | Property violated | Canonical definition |
|---|---|---|---|
| S | Spoofing | Authentication | Pretending to be something or someone other than yourself. |
| T | Tampering | Integrity | Modifying data or code without authorization. |
| R | Repudiation | Non-repudiation | Claiming you didn't do something, or being unable to prove who did. |
| I | Information Disclosure | Confidentiality | Exposing information to someone not authorized to see it. |
| D | Denial of Service | Availability | Denying or degrading service to legitimate users. |
| E | Elevation of Privilege | Authorization | Gaining capabilities without proper authorization. |

Kohnfelder and Garg's original insight, preserved in Shostack's later
formalization, is that STRIDE is applied **per element of a data-flow
diagram** (process, data store, data flow, external entity) and, most
relevantly for trust-boundary review, **per trust boundary the data flow
crosses**, not as a single undifferentiated pass over the whole system.
This skill applies that same per-boundary discipline to a code diff instead
of a formal DFD: §3.2 of `SKILL.md` treats each newly identified boundary as
its own STRIDE unit of analysis, mirroring the original methodology's
per-element structure.

## 2. OWASP Threat Modeling guidance

Source: OWASP Threat Modeling Process,
https://owasp.org/www-community/Threat_Modeling_Process, and the OWASP
Threat Modeling Cheat Sheet,
https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html.

OWASP frames threat modeling as answering the same core structural
questions this skill uses (echoing Shostack's four-question frame, §3
below), and recommends it be performed:

- **Early in design**, before code is written, when boundary changes are
  cheapest to fix, but explicitly also **applicable retroactively to an
  existing system or an incremental change** (a PR/diff), which is the mode
  this skill operationalizes: threat-model the delta a diff introduces, not
  only a system at initial design time.
- With an explicit, drawn or written **data-flow diagram** identifying
  processes, data stores, data flows, and, critically, **trust boundary
  lines** separating zones of differing trust (e.g., internet vs. DMZ vs.
  internal network vs. database tier). The Cheat Sheet identifies trust
  boundary identification as one of the highest-value, most-often-skipped
  steps: reviewers frequently jump straight to "what could go wrong" without
  first establishing *where* trust changes hands, which is why `SKILL.md`
  §3.2 makes boundary identification its own explicit first step before any
  STRIDE reasoning begins.
- Using STRIDE (or an equivalent taxonomy) as the "what can go wrong"
  enumeration technique once boundaries and data flows are mapped.
- Iteratively, re-running the process as the system changes, directly
  supporting this skill's diff-triggered (rather than one-time,
  whole-system) invocation model (`SKILL.md` §3.1).

The Cheat Sheet also documents **attack trees** (below) and **DREAD** as
optional deepening techniques layered on top of STRIDE once threats are
enumerated, not replacements for it, consistent with `SKILL.md` §1's
explicit non-goal of mandatory DREAD/CVSS scoring: this skill treats
qualitative, blast-radius-tied severity (`SKILL.md` §6) as the default, and
formal DREAD/CVSS as an optional deepening a customer can request, exactly
as OWASP frames it.

## 3. Adam Shostack's four-question frame

Source: Adam Shostack, *Threat Modeling: Designing for Security* (Wiley,
2014), and Shostack's shorter public formulation reused widely across the
threat-modeling community (e.g., the OWASP Threat Modeling Cheat Sheet
cites the same frame):

1. **What are we building?** Establish the system/feature/diff's shape:
   its components, data flows, and trust boundaries. Without this step,
   "what can go wrong" has no concrete surface to attach to.
2. **What can go wrong?** Enumerate threats systematically (STRIDE is
   Shostack's own recommended default technique for this step) rather than
   relying on ad hoc brainstorming, which reliably under-covers categories
   a reviewer doesn't habitually think about (per Shostack, Spoofing,
   Repudiation, and Denial of Service are the most commonly under-considered
   without a structured prompt).
3. **What are we going to do about it?** For each threat judged credible,
   name a concrete mitigation, an accepted risk (with rationale), or a
   transfer of the risk (e.g., to an infrastructure-layer control); a
   threat with no disposition is an incomplete threat model, not a
   completed one.
4. **Did we do a good job?** A validation step: were all boundaries
   actually covered, were mitigations actually verified present (not just
   assumed), and is the model worth retiring or updating as the system
   changes. Shostack treats this as a genuine step, not a rhetorical
   flourish; it is the basis for `SKILL.md` §3.2 step 7's explicit
   completeness check before finalizing findings.

`SKILL.md` §3.2 maps directly onto this frame: step 1 is "what are we
building," steps 2–5 are "what can go wrong" (STRIDE plus the
trust-boundary-crossing categories in `SKILL.md` §5.1), step 6 is "what are
we going to do about it," and step 7 is "did we do a good job."

## 4. Attack trees

Source: Bruce Schneier, "Attack Trees," *Dr. Dobb's Journal*, December 1999
(https://www.schneier.com/academic/archives/1999/12/attack_trees.html), later
formalized in Schneier's *Secrets and Lies* (Wiley, 2000).

An attack tree represents a specific attacker goal as the root node, with
children representing the distinct ways that goal can be achieved, refined
recursively until leaves represent concrete, achievable actions. Nodes can
be marked AND (all children required) or OR (any child sufficient).

Relevance to code review: attack trees are most useful **after** a STRIDE
pass has identified a specific credible threat, to reason about the
multiple concrete paths an attacker could take to realize it, useful when
a single boundary has more than one plausible route to the same outcome and
the reviewer needs to confirm all routes (not just the most obvious one)
are mitigated. Example, informal tree for the webhook-receiver worked
example in `SKILL.md` §13:

```
Goal: Trigger a fraudulent warehouse dispatch (OR)
├── Forge a webhook payload directly (no sig check exists) [feasible now]
├── Compromise the legitimate partner's signing key (AND)
│   ├── Phish/breach partner's infrastructure
│   └── Extract or brute-force the shared HMAC secret
└── Replay a captured legitimate payload (OR, if no nonce/timestamp check)
    └── Intercept a prior legitimate webhook call
```

This skill does not require a formal attack-tree diagram for every finding,
that level of formality is the kind of deepening OWASP frames as
optional (§2 above), but the reasoning pattern (enumerate the distinct
*routes* to a credible attacker goal, not just the first one that comes to
mind) is used informally in `SKILL.md` §3.2 step 3 ("Attack-surface delta")
and is worth making explicit in a finding when a boundary has more than one
plausible attack path.

## 5. DREAD: optional risk-rating extension

Source: originally proposed within Microsoft's threat-modeling practice
(Kohnfelder/Garg era), documented publicly via the OWASP Threat Modeling
Cheat Sheet (§2 above) and Shostack's book (§3 above), which both note
Microsoft itself moved away from DREAD in later practice due to
subjectivity/inconsistency in scoring across reviewers.

DREAD scores a threat on five factors, each typically rated 1–3 or 1–10 and
summed/averaged:

| Factor | Question |
|---|---|
| **D**amage potential | How bad is the damage if exploited? |
| **R**eproducibility | How easy is it to reproduce the attack? |
| **E**xploitability | How much skill/effort is needed to exploit it? |
| **A**ffected users | How many users/how much of the system is affected? |
| **D**iscoverability | How easy is it for an attacker to find this threat? |

This skill's default severity model (`SKILL.md` §6) is **qualitative**
(tied to trust-boundary criticality and blast radius, mirroring the
`production-readiness` and `master-review-framework` severity conventions
in this library) rather than a numeric DREAD/CVSS score, for the same
reason Microsoft itself moved away from mandatory DREAD: numeric averaging
across five subjective 1–10 factors produces false precision and poor
inter-reviewer consistency. Use DREAD (or CVSS, for externally-facing
vulnerabilities that need a standardized score for a customer's compliance
process) only when the customer explicitly requests a formal numeric risk
score; state clearly that it's an optional deepening layered on top of the
STRIDE/trust-boundary findings, not a replacement for them.

## 6. Worked STRIDE-per-example table

A single reference table mapping each STRIDE category to multiple
concrete code-review-relevant shapes, beyond the one worked example in
`SKILL.md` §13:

| STRIDE | Vulnerable shape | Why it's this category | Typical mitigation |
|---|---|---|---|
| Spoofing | Webhook receiver with no HMAC/signature check | Anyone can claim to be the trusted sender | Verify signature over raw body using a shared/asymmetric secret before trusting payload |
| Spoofing | Service-to-service call trusted purely by network location/IP | "Internal" is not an identity proof on a flat or partially-compromised network | mTLS, signed service tokens, SPIFFE/workload identity |
| Spoofing | Password reset flow that emails a link without a bound, single-use, expiring token | An attacker can potentially request/guess a reusable reset path | Cryptographically random, single-use, time-bound token tied to the account |
| Tampering | Client-supplied price/quantity trusted without server-side re-validation | Attacker fully controls the value before it reaches the trust boundary | Recompute/validate against the authoritative source server-side |
| Tampering | Mass-assignment: PATCH endpoint binds the entire request body to a model | Attacker can set fields (e.g., `role`, `is_admin`) never intended to be user-settable | Explicit allowlist of bindable fields per endpoint |
| Tampering | Unsigned data in a URL/cookie used for a security decision | Value can be altered client-side with no detection | Sign or encrypt the value; verify server-side |
| Repudiation | Privileged action performed with no audit-log entry, or logs not tied to a verified actor identity | No accountable record of who did what | Structured audit log: actor, action, target, timestamp, written to an append-only/immutable store |
| Repudiation | Logs mutable/deletable by the same privilege tier being audited | Actor can erase evidence of their own action | Separate write-only logging path/permissions from the audited actor's own access |
| Information Disclosure | New endpoint returns the full internal object instead of a scoped response DTO | Fields never meant for this caller are exposed by default (over-fetching) | Explicit response schema/serializer scoped to caller's entitlement |
| Information Disclosure | Verbose error responses (stack traces, SQL, internal hostnames) returned to external callers | Internal implementation detail becomes a reconnaissance tool for the attacker | Generic external error messages; detailed errors only in internal logs |
| Information Disclosure | Third-party integration sent more PII than the integration functionally needs | Over-sharing increases blast radius if that third party is breached | Minimize payload to only fields functionally required (data minimization) |
| Denial of Service | Public endpoint with no rate limit performing an expensive operation per call | Attacker can trivially exhaust compute/DB/downstream capacity | Rate limiting, request quotas, expensive-operation queueing/backpressure |
| Denial of Service | Unbounded file-upload size accepted | Attacker uploads arbitrarily large files to exhaust storage/memory | Enforce a size cap before/while reading the upload |
| Elevation of Privilege | Admin action gated only in the client UI, not enforced server-side | Any caller who can craft the raw request bypasses the "gate" entirely | Server-side authorization check on every privileged route, independent of UI |
| Elevation of Privilege | Insecure deserialization of attacker-controlled data (native object deserializer) | Attacker-controlled data can construct/invoke arbitrary types, potentially achieving code execution, not just data corruption | Schema-validated data formats (JSON+schema); avoid native object deserializers on untrusted input entirely |
| Elevation of Privilege | IDOR: resource accessed by ID with no ownership/tenant check | Authenticated-but-wrong-tenant caller can access another party's resource by guessing/incrementing an ID | Authorization check verifying the authenticated caller owns/may access the specific resource ID requested |

## 7. Sources

- Loren Kohnfelder and Praerit Garg, "The Threats to Our Products" (Microsoft
  internal memo, 1999): origin of STRIDE.
- Adam Shostack, *Threat Modeling: Designing for Security* (Wiley, 2014):
  the four-question frame and modern STRIDE/DFD practice.
- Microsoft Learn, STRIDE / Threat Modeling Tool threats reference:
  https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
- OWASP Threat Modeling Process: https://owasp.org/www-community/Threat_Modeling_Process
- OWASP Threat Modeling Cheat Sheet:
  https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
- Bruce Schneier, "Attack Trees," *Dr. Dobb's Journal* (Dec. 1999):
  https://www.schneier.com/academic/archives/1999/12/attack_trees.html,
  and *Secrets and Lies* (Wiley, 2000).
- DREAD risk-rating model: documented via the OWASP Threat Modeling Cheat
  Sheet and Shostack (2014), including the documented rationale for why
  Microsoft's own later practice moved away from mandating it.
