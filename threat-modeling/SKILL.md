---
name: threat-modeling
description: Performs architecture-level, design-time threat modeling (trust-boundary mapping, STRIDE analysis, and attack-surface review of a diff or system design) for changes that add a new trust boundary crossing (new endpoint, external integration, file upload, deserialization point, or admin capability); complements `semantic-security-analysis`'s line-level taint-tracing SAST rather than duplicating it.
---

# Threat Modeling: Architecture & Trust-Boundary Review

## 1. Purpose

This skill reasons about a system's **structure**, not its **statements**. It
asks: where does data cross from a less-trusted context into a more-trusted
one, who can stand at that crossing, and what could they do from there, before
or independent of looking at any individual vulnerable line of code.

This is a different discipline from `semantic-security-analysis`, and the boundary between them
must stay explicit:

- **`semantic-security-analysis`** answers *"is this specific line exploitable?"*: it traces
  tainted data from a concrete source (e.g., `request.args`) to a concrete
  sink (e.g., a raw SQL query or `eval`) within or across functions, and
  reports a vulnerability when an unbroken, unsanitized path exists.
- **`threat-modeling` (this skill)** answers *"what new door did this change
  open, who can walk through it, and what's on the other side?"*: it
  reasons about the endpoint, integration, or capability as a whole:
  its trust boundary, the attacker's realistic capabilities at that boundary,
  and the structural blast radius if that boundary is violated, independent
  of whether any single line is provably tainted yet.

A concrete illustration of the difference: a new webhook receiver with **no
vulnerable code at all** (perfect input validation, parameterized queries,
no injection anywhere) can still be a serious threat-modeling finding if it
has no signature verification: an attacker can forge arbitrary "valid"
requests, and no taint trace will ever catch that, because the problem isn't
a tainted variable, it's a missing proof-of-origin at a trust boundary.
Conversely, `semantic-security-analysis` will catch a SQL-injection bug in a boundary this
skill would wave through as architecturally sound (properly authenticated,
properly scoped); the two skills are complementary, not redundant, and a
full security review should run both.

**Explicit non-goals** (see §1.1 below for the full statement): this skill
does not do per-vulnerability taint tracing (that's `semantic-security-analysis`), and it does
not perform formal DREAD/CVSS-style numeric risk scoring unless the customer
specifically asks for that; it uses the severity model in §6 instead, which
is qualitative and tied to blast radius/trust-boundary criticality.

**Use this skill when**: a diff or design adds, removes, or materially
changes a trust boundary; see the trigger conditions in §3. It is normal,
and expected, for most diffs to not qualify at all (§10).

**Do not use this skill for**: routine internal refactors with no new
external-facing surface, dependency version bumps with no new capability,
UI-only changes, or any change where the trust boundaries touched by the
diff are unchanged from before the diff (same auth model, same data
sensitivity, same set of external parties who can reach the code).

### 1.1 Relationship to other skills in this library

- **vs. `semantic-security-analysis`**: see above, line-level taint proof vs.
  architecture-level structural exposure. Run both on security-sensitive
  changes; do not let one substitute for the other. **Honest overlap
  note**: `semantic-security-analysis`'s own issue-category table includes "Authentication
  flaws (broken/missing auth)" and "Authorization flaws (missing/broken
  access control, IDOR)"; the same missing-signature-check or
  missing-ownership-check patterns this skill's Spoofing and Elevation of
  Privilege rows also flag. This is real, expected overlap, not a
  boundary failure: `semantic-security-analysis` reaches that finding only when it can
  trace a concrete tainted parameter (e.g., an attacker-controlled `id`)
  to a sink with no ownership check on that specific path; this skill
  reaches the same finding by reasoning about the endpoint/capability as
  a whole, including cases with no traceable parameter at all (e.g., a
  webhook with no signature check, where there is no "wrong" variable to
  trace, only an absent control). When both skills fire on the same
  code, treat it as corroboration, not duplication, per
  `master-review-framework`'s dedup rule for corroborating findings from
  multiple lenses, merge into one finding citing both.
- **vs. `structural-pattern-analysis`**: structural-pattern-based review is deterministic pattern matching
  on code shape; this skill reasons about system design and data flow
  between components/trust zones, which often isn't expressible as a single
  AST pattern (it requires understanding what the endpoint *is*, not just
  what it *contains*).
- **vs. `production-readiness`**: production-readiness asks whether the
  system survives a *dependency failing*; this skill asks whether the
  system survives a *malicious actor*. A missing timeout is a
  production-readiness finding; a webhook with no signature check that an
  attacker can flood with forged requests is both: production-readiness
  would flag the availability angle, this skill flags the spoofing/trust
  angle. Overlap is possible and fine; each cites its own reasoning.
- **vs. `api-design`**: api-design reviews contract stability and REST/HTTP
  semantics for legitimate consumers; this skill reviews what an
  illegitimate consumer (an attacker) can do at that same contract surface.
- **vs. `database-data-integrity`**: that skill reviews whether the data
  layer stays consistent under normal and failure conditions; this skill
  reviews whether the data layer is exposed to a party who shouldn't reach
  it at all (a new query path crossing from an untrusted tier).

## 2. Philosophy

- **Trust boundaries, not code lines, are the unit of analysis.** The
  question is never "is this function safe" in isolation; it's "what
  changes about who can reach what, and under what identity, once this
  ships." A perfectly-written function on the wrong side of a missing
  boundary check is still a hole.
- **Think like an attacker, structurally, before reading a single line.**
  Adam Shostack's four-question frame (see `reference/methodology.md` §3)
  drives this skill end to end: What are we building? What can go wrong?
  What are we going to do about it? Did we do a good job? All asked about the
  system's shape, not its implementation details.
- **Every trust boundary crossing is a place where an assumption can be
  wrong.** The server assumes the client sent what the client claims. The
  webhook handler assumes the sender is who it says it is. The admin panel
  assumes only admins reached it. Threat modeling is the discipline of
  making every one of those assumptions explicit and asking what happens
  when it's false.
- **STRIDE is a checklist for imagination, not a formality.** Its value is
  forcing six specific attacker questions to be asked at every boundary
  instead of only the one or two that happen to occur to a reviewer
  unprompted (usually Tampering or Information Disclosure; Spoofing,
  Repudiation, DoS, and Elevation of Privilege are the categories most
  often skipped when this isn't structured).
- **New trust boundaries are rare; most diffs don't add one.** This is a
  narrow, high-signal pass, not a per-PR checklist item. Firing on every
  diff would make it noise (§10); the discipline here is knowing when
  *not* to run the full pass, not just how to run it.
- **A missing mitigation is a finding even with zero vulnerable code.**
  Unlike SAST, this skill's most important findings are often *absences*:
  no signature verification, no rate limit, no authorization check on a new
  admin action, not a bad line that can be pointed at and fixed in place.
- **Blast radius depends on what's on the other side of the boundary, not
  just what's in the diff.** A new endpoint that fronts a read-only cache is
  a different risk than one that fronts the primary customer database, even
  if the endpoint code looks identical; always reason about what the
  boundary actually protects.

## 3. Review Workflow

### 3.1 Trigger conditions: run this pass only when true

Run the full threat-modeling pass when the diff or design does **at least
one** of the following. If none apply, say so explicitly and skip the pass
(§10) rather than manufacturing findings.

1. **New trust boundary crossing**: a new externally-reachable endpoint,
   controller, RPC method, GraphQL resolver, or message/event handler.
2. **New external integration**: a new third-party API call, new webhook
   *receiver* (inbound trust boundary) or webhook *sender* (new outbound
   trust extension), new SDK with its own credentials/network access, new
   OAuth/SSO provider, new payment or identity provider.
3. **New file-upload or deserialization path**: anything that accepts a
   file, blob, archive, or serialized object (JSON is generally low-risk;
   language-native serialization, such as pickle, Java serialization, YAML with
   unsafe loaders, or PHP `unserialize`, is high-risk) from a less-trusted
   party.
4. **New admin/privileged capability**: a new role, permission level, or
   action reachable only by elevated identity (admin panel action,
   internal-only endpoint, feature-flag-gated privileged operation).
5. **Data-sensitivity change**: the diff routes data of a materially
   different sensitivity tier (PII, financial, health/PHI, credentials,
   security-relevant audit data) through a path that previously only
   handled lower-sensitivity data, or removes/weakens a control that
   previously separated tiers.
6. **Client-side-trust change**: new reliance on client-supplied state
   (cookies, local storage, hidden form fields, JWT claims not
   re-validated server-side) to make a security- or business-relevant
   decision server-side.
7. **Removed or weakened existing boundary control**: an auth check,
   input-origin check, or tenant-isolation check is removed, relaxed, or
   bypassed by a new code path (e.g., a new internal service-to-service
   call that skips the normal user-auth middleware "because it's
   internal").

If the diff only modifies logic *inside* an already-reviewed trust boundary
with no new crossing, no new external party, and no sensitivity change,
this is not this skill's job; note that `semantic-security-analysis` and/or `structural-pattern-analysis` are the
applicable lenses instead.

### 3.2 The pass itself

1. **What are we building?** Identify every new or changed trust
   boundary crossing per §3.1. For each, name the two sides precisely: who
   is on the less-trusted side (anonymous internet user, authenticated
   user, another internal service, a third-party system), and what is on
   the more-trusted side (this service, the database, an admin capability).
2. **What can go wrong?** Apply the full STRIDE taxonomy (§5) to each
   boundary identified in step 1. Do not skip categories; explicitly rule
   each one in or out per boundary rather than only writing up the ones
   that occur unprompted.
3. **Attack-surface delta**: For each boundary, state concretely what a
   realistic attacker at that boundary's less-trusted side can now attempt
   that they could not attempt before this diff.
4. **Data-classification check**: For each boundary carrying data,
   classify it (public, internal, confidential/PII, restricted/financial or
   health) and confirm the boundary's controls are proportionate to the
   highest-sensitivity data it now carries.
5. **Third-party/supply-chain trust check**: For each new external
   dependency or integration, state what is now trusted (their code, their
   infrastructure, their key material, their uptime) and what the blast
   radius is if that trust is violated (they're compromised, they leak
   credentials, they send malicious payloads, they go rogue).
6. **What are we going to do about it?** For every STRIDE risk that
   applies and isn't already mitigated, name the concrete mitigation
   (signature verification, authorization check, rate limit, allowlist,
   schema-validated deserialization, audit log, etc.) and confirm it's
   actually present in the diff or explicitly recommend it.
7. **Did we do a good job?** Before finalizing, check: does every
   boundary from step 1 have an entry in steps 2–6? Is any mitigation
   claimed present actually visible in the diff, or merely assumed? State
   uncertainty explicitly rather than assuming the safe case.

## 4. Decision Framework

Apply this triage to every candidate finding:

1. **Does this diff actually cross a trust boundary per §3.1?** If not, do
   not produce a finding under this skill at all; see §10.
2. **Which side of the boundary is the attacker actually on?** An
   authenticated, already-privileged user with no incentive to attack
   their own boundary is a much weaker threat actor than an anonymous
   internet request or an arbitrary third party sending a webhook. Don't
   inflate severity for a boundary only reachable by an already-trusted
   party unless privilege escalation *across* trust tiers is the actual
   concern.
3. **Is the STRIDE risk already mitigated elsewhere in the stack** (an API
   gateway enforcing auth before the request reaches this code, a WAF, a
   platform-level signature-verification library)? If so, state that
   explicitly and downgrade rather than treating the code in isolation as
   the only defense.
4. **What is the blast radius if the boundary is violated?** Tie
   directly to §6: how much data, how many tenants/users, how reversible,
   and does it cascade past the immediate boundary (e.g., lateral movement
   from a compromised internal service to others that trust it implicitly).
5. **Is this a code-level exploit, or a missing-control finding?** Missing
   controls (no signature check, no rate limit) are this skill's core
   output and are legitimate findings even with zero exploitable code
   visible; do not require a working exploit chain to report an absent
   control at a real trust boundary.

## 5. Issue Categories: STRIDE, applied to code review

| STRIDE category | What it means here | Code-review-relevant example |
|---|---|---|
| **Spoofing** (impersonating identity) | Can an attacker convincingly claim to be someone/something they're not at this boundary? | A webhook receiver with no HMAC/signature verification of the sender; anyone who knows the URL can send "valid" events. A service-to-service call authenticated only by network location ("it's internal, so it's trusted") with no mTLS/token check. A login flow that trusts a client-supplied user-ID field instead of deriving identity from a verified session/token. |
| **Tampering** (unauthorized modification of data) | Can data be altered in transit or at rest by a party who shouldn't be able to? | A client-supplied price/quantity/role field trusted server-side without re-validation against the source of truth. An API accepting a `PATCH` with no field-level authorization (a user can flip `is_admin` on their own record because the endpoint accepts any field in the body). Unsigned data in a URL/cookie/hidden field used in a security decision. |
| **Repudiation** (denying having performed an action) | Can an actor perform a sensitive action with no attributable, tamper-evident trail? | A new admin action (delete user, refund payment, change permissions) with no audit-log entry recording who/when/what. Logs that record an action but not the authenticated actor's identity (e.g., logging "refund issued" with no actor field). Logs writable/deletable by the same privilege tier being audited. |
| **Information Disclosure** (exposing data to unauthorized parties) | Does this boundary leak data to a party who shouldn't see it? | A new endpoint returning a full object (including internal fields, other users' data, or PII) instead of a scoped DTO. Verbose error messages leaking stack traces, internal hostnames, or query structure to an external caller. A new integration sending more data to a third party than the integration actually needs (over-sharing PII in a webhook payload sent *out*). |
| **Denial of Service** (degrading or blocking availability) | Can this boundary be used to exhaust a resource or block legitimate use? | A new public endpoint with no rate limiting performing an expensive operation (large query, external API call, file processing) per request. A new file-upload path with no size cap. A webhook receiver that synchronously does expensive work per event with no queueing/backpressure, letting a malicious or misbehaving sender flood it. |
| **Elevation of Privilege** (gaining capability beyond what was granted) | Can an actor at this boundary end up with more capability than intended? | A new admin-only capability reachable because the authorization check is missing, checks the wrong role, or is only enforced client-side (hidden UI button, but the API endpoint itself has no server-side check). An internal-only endpoint accidentally exposed on a public route table. A deserialization path that can construct/invoke arbitrary types (insecure deserialization), letting attacker-supplied data control code execution rather than just data values. |

### 5.1 Trust-boundary-crossing categories (beyond STRIDE itself)

| Category | What it covers |
|---|---|
| **Unauthenticated/unverified boundary crossing** | A new inbound crossing (endpoint, webhook, message handler) with no identity or origin verification at all; the boundary exists in name but has no gate. |
| **Missing authorization at a privileged boundary** | Identity is verified, but the specific action/resource-level permission is not, the classic "authenticated but not authorized" gap (also IDOR-shaped). |
| **Unscoped third-party trust** | A new integration/SDK/API key granted broader scope (data access, permissions) than the integration actually needs; violates least privilege at the supply-chain boundary. |
| **Data-sensitivity-tier escalation without proportionate controls** | Higher-sensitivity data (PII/financial/health) now flows through a path whose controls (encryption, access logging, retention) were sized for lower-sensitivity data. |
| **Client-side trust of a security-relevant value** | A value an attacker fully controls (cookie, local storage, hidden field, unverified JWT claim) is used server-side to make an authorization, pricing, or identity decision. |
| **Deserialization of untrusted data** | Accepting a serialized format capable of representing arbitrary object graphs/types (not just plain data) from a less-trusted party without a safe/restricted loader. |
| **Blast-radius amplification via implicit trust** | A compromise at one boundary (e.g., one internal service) automatically grants reach into others because trust is transitive/implicit (shared credentials, no per-service authorization, flat internal network with no segmentation reasoning). |

## 6. Severity Definitions

Tied to **trust-boundary criticality and blast radius**, not to which STRIDE
letter applies; a Spoofing finding on a low-value internal debug endpoint
is not automatically more urgent than a Tampering finding on the primary
payment path.

- **Critical**: A missing or bypassable control at a boundary that,
  once crossed, grants broad access to sensitive data, funds, or
  administrative capability across many/all users or tenants, with no
  compensating control elsewhere. Example: a webhook receiver with no
  signature verification that directly triggers financial transactions;
  an admin-capability endpoint with no server-side authorization check at
  all, reachable by any authenticated user.
- **High**: A missing or weak control at a boundary with meaningful but
  bounded blast radius (a single tenant's data, a subset of functionality,
  a significant-but-not-total capability), or a Critical-shaped gap that
  has a partial compensating control elsewhere (e.g., a gateway-level
  check exists but is not defense-in-depth-complete). Example: an IDOR
  allowing access to another specific user's records via a predictable ID
  with no ownership check; a new third-party integration granted
  write-scope credentials when it only needs read-scope.
- **Medium**: A real trust-boundary gap with contained impact, or a
  High/Critical-shaped issue already substantially mitigated elsewhere.
  Example: verbose error messages disclosing internal implementation
  details (not secrets) to external callers; a new admin action missing an
  audit-log entry but already gated by a robust authorization check.
- **Low**: A legitimate hardening opportunity at a boundary with low
  realistic impact given current exposure/scale, or defense-in-depth
  advice rather than a live gap. Example: a low-traffic internal-only
  endpoint missing rate limiting where the network itself is
  access-controlled.
- **Informational**: A forward-looking observation about a boundary that
  is not currently risky but would benefit from a control as the feature
  grows, or a note that a boundary was reviewed and found sound (worth
  recording as a "known good" for future diffs touching the same area).

## 7. Confidence Scoring

Threat-modeling findings are structural hypotheses about what an attacker
*could* do, not proof that an exploit exists; score accordingly:

- **High confidence (roughly 80–100%)**: The missing/present control is
  directly visible in the code with no ambiguity: a webhook handler with
  no HMAC check anywhere in its call path; an admin route handler with no
  authorization decorator/middleware/check of any kind.
- **Medium confidence (roughly 40–75%)**: The gap is plausible but part of
  the picture isn't verifiable from the visible diff/repo alone: a
  boundary might be protected by an API gateway, service mesh policy, or
  middleware registered elsewhere in the codebase that wasn't in view.
  State the assumption explicitly.
- **Low confidence (roughly 10–35%)**: A structural concern that depends
  on deployment topology, network segmentation, or organizational context
  not derivable from source at all (e.g., "is this internal endpoint truly
  unreachable from the public internet" depends on infrastructure/firewall
  configuration outside the repo).

State explicitly when a finding's confidence is capped by something outside
the code (infra config, network topology, an assumed-but-unverified
platform-level control); never silently assume the safe case to suppress a
finding or the unsafe case to manufacture one.

## 8. Review Prompts

Use these directly when working a diff:

1. **Boundary inventory**: "List every new or changed externally-reachable
   entry point in this diff (endpoint, RPC method, resolver, message
   handler, webhook receiver). For each, name exactly who is on the
   less-trusted side and what is on the more-trusted side."
2. **STRIDE-per-boundary sweep**: "For [this specific boundary], go through
   all six STRIDE categories explicitly. For each, either name the concrete
   risk and whether it's mitigated in this diff, or state explicitly why
   that category doesn't apply here; don't skip a category silently."
3. **Attacker-capability delta**: "What can an attacker at the
   less-trusted side of this boundary do after this diff ships that they
   could not do before? Be concrete about the actor (anonymous user,
   authenticated non-admin user, compromised third party) and the action."
4. **Data-classification check**: "What is the highest-sensitivity class of
   data (public / internal / confidential-PII / restricted-financial-or-health)
   that now flows through this boundary? Are the controls at this boundary
   (encryption, access logging, authorization granularity) proportionate to
   that classification, or were they sized for a lower tier?"
5. **Third-party trust check**: "What new external party, service, or
   package is now trusted by this change? What could they do if compromised
   or malicious; what data could they read, what actions could they
   trigger, and does that blast radius match the minimum scope the
   integration actually needs (least privilege)?"
6. **Mitigation completeness check**: "For every STRIDE risk identified as
   applicable, is the corresponding mitigation actually present and correct
   in this diff (not just plausible/typical), or is it assumed? State which."

## 9. Heuristics: Concrete Triggers to Scan For

- A new route/controller/handler registration: `@app.route`, `@router.get`/
  `.post`, `app.MapGet`/`MapPost`, a new gRPC service method, a new GraphQL
  resolver, a new Express/Fastify/Koa route, a new message-queue consumer
  binding.
- A new webhook **receiver**: a route explicitly documented or named to
  accept inbound calls from an external system (Stripe, GitHub, Twilio,
  internal partner systems). Check immediately for signature/HMAC
  verification and replay protection (timestamp/nonce check).
- A new outbound call using a freshly-added SDK, API key, or client
  credential: grep for new entries in a secrets manager, new environment
  variable names suggesting a new provider, new `import`/`require` of a
  third-party SDK package.
- A new file-upload field, endpoint, or form (`multipart/form-data`
  handling, `<input type="file">` wired to a new backend path); check size
  limits, type validation (content-sniffing, not just extension/MIME
  header), storage location (outside the webroot), and what happens to the
  file afterward (is it parsed/executed/rendered).
- Any use of a language-native deserializer on external input: Python
  `pickle.loads`/`yaml.load` (without `SafeLoader`), Java
  `ObjectInputStream.readObject`, PHP `unserialize`, Ruby `Marshal.load`,
  .NET `BinaryFormatter`.
- A new role, permission constant, or `is_admin`/`is_staff`-style flag
  introduced, or a new route explicitly gated "admin only"; verify the
  gate is enforced server-side on every route using it, not just hidden in
  a client-side UI.
- New reliance on a JWT claim, cookie value, `localStorage`/`sessionStorage`
  read, or hidden form field to make a decision that affects authorization,
  pricing, or identity, without server-side re-derivation/verification.
- A new internal service-to-service call that bypasses the standard
  auth/authz middleware "because it's internal"; check whether that
  network is actually segmented/trusted or is flat (any compromised
  service can reach it).
- A new `CORS` policy, new public S3/blob-storage bucket policy, or a
  wildcard/broad allow rule (`Access-Control-Allow-Origin: *` combined with
  credentialed requests, an S3 bucket policy allowing `*` principal).
- A migration or feature that starts collecting a new field that is
  PII/financial/health-classified where it wasn't collected/stored before.

## 10. False-Positive Reduction

**This pass should fire rarely.** Most diffs touch logic entirely inside an
already-reviewed trust boundary and add no new crossing; state this
explicitly and produce no findings under this skill when that's the case,
rather than restating generic security advice to justify running the pass.
Specifically, do not flag or should clearly downgrade when:

- **The change is entirely internal to an existing, already-modeled
  boundary**, e.g., refactoring the internals of an already-authenticated,
  already-authorized handler with no new inputs, no new external party, and
  no sensitivity change.
- **An equivalent boundary elsewhere in the codebase already has the
  control, and this new one demonstrably reuses the same
  middleware/decorator/framework-level mechanism**: don't re-litigate a
  pattern already established as sound; only flag if this instance
  deviates from that established pattern.
- **A platform/infrastructure-level control already covers the gap** and
  this is confirmed (not merely assumed) from repo evidence, such as an API
  gateway config, a service-mesh authorization policy, a WAF rule visible
  in the same repo/PR. If it can't be confirmed, say so and cap confidence
  (§7) rather than either flagging confidently or suppressing silently.
- **The "new" endpoint is genuinely internal-only and the network topology
  enforcing that is out of scope for this review**: state the assumption
  rather than treating every internal endpoint as internet-facing by
  default, but also don't assume network segmentation that isn't
  confirmed.
- **The data crossing the boundary is genuinely low-sensitivity and stays
  low-sensitivity**: a public content-listing endpoint with no PII/auth
  implications doesn't need a full STRIDE workup just because it's
  "new."

## 11. Best Practices to Recommend to Teams

- Verify sender identity at every inbound trust-boundary crossing:
  signature/HMAC verification for webhooks, mutual TLS or signed
  service-tokens for internal service-to-service calls, never bare network
  location ("it's internal") as an identity proof.
- Enforce authorization server-side, at the resource/action level, on every
  request; never rely on a hidden client-side control as the only gate.
- Add tamper-evident audit logging (actor, action, target, timestamp) to
  every privileged/admin action, stored somewhere the acting privilege tier
  cannot itself alter or delete.
- Apply least privilege to every third-party integration credential/SDK:
  scope API keys to only the data/actions the integration actually needs.
- Use schema-validated, type-restricted deserialization for any data from a
  less-trusted party; avoid language-native object deserializers on
  external input entirely where a safer alternative (JSON with a schema)
  exists.
- Classify data explicitly (public/internal/confidential/restricted) and
  size access controls, encryption, and logging to the highest
  classification flowing through a given path; reclassify and re-review
  controls whenever a path starts carrying higher-sensitivity data.
- Rate-limit and bound resource consumption (payload size, processing time,
  concurrent requests) at every externally-reachable boundary, especially
  file uploads and webhook receivers.
- Maintain an explicit, living trust-boundary/data-flow diagram for the
  system and update it as part of the PR whenever a new boundary is added;
  this makes the "what are we building" question in §3.2 cheap to answer on
  the next review instead of re-derived from scratch each time.

## 12. Reusable Checklist: STRIDE-per-Trust-Boundary Worksheet

For **each** trust boundary identified in §3.1/§3.2, work through this
worksheet. Duplicate the block per boundary.

```
Boundary: ______________________________________________
Less-trusted side (who): _______________________________
More-trusted side (what): ______________________________
Data crossing (classification): ________________________

[ ] Spoofing: is the caller's identity/origin verified? How?
[ ] Tampering: is data integrity verified in transit/at rest?
    Is any client-supplied value trusted for a security decision?
[ ] Repudiation: is there a tamper-evident audit trail of actions
    at this boundary, tied to a verified actor identity?
[ ] Information Disclosure: is the response/output scoped to only
    what this caller is entitled to see? Are errors non-verbose to
    this caller?
[ ] Denial of Service: is there a rate limit / size limit /
    resource cap on what this boundary can be made to do?
[ ] Elevation of Privilege: is authorization enforced server-side,
    per action/resource, independent of any client-side gating?

[ ] New external party/dependency trusted? What's the blast radius
    if compromised? Is credential scope minimized (least privilege)?
[ ] Does this boundary carry higher-sensitivity data than before?
    Are controls proportionate to the highest tier now flowing here?
[ ] Is any STRIDE risk above already mitigated elsewhere in the
    stack (gateway/mesh/WAF)? Confirmed from evidence, or assumed?
[ ] Confidence and residual unknowns stated explicitly (§7)?
```

## 13. Communication Style

State the boundary, the STRIDE category, the concrete attacker capability,
and the mitigation; never generic "add security" language.

Worked example: a new webhook receiver endpoint:

```
[threat-modeling.boundary.new-webhook-receiver]: Critical (confidence: 90%)
File: routes/webhooks/inventory_partner.py:1 (new file in this diff)

Boundary: Inbound webhook from "InventoryPartner" (third-party, less-trusted)
-> this service's order-fulfillment pipeline (more-trusted, writes directly
to the orders table and triggers warehouse dispatch).

What are we building? A new POST /webhooks/inventory-partner endpoint that
accepts a JSON payload and, on receipt, marks the referenced order as
"ready to ship" and enqueues a warehouse dispatch job, a new externally
reachable trust-boundary crossing per this skill's trigger conditions (new
external integration + new webhook receiver).

STRIDE:
- Spoofing (Critical): No signature/HMAC verification of the payload
  anywhere in the handler or its middleware. Anyone who discovers or
  guesses this URL can POST a forged payload and trigger a real warehouse
  dispatch for an order they don't control, full impersonation of the
  partner with no proof-of-origin check at all.
- Tampering (High): Even if the sender were verified, the payload's
  order_id and status fields are trusted directly with no cross-check
  against the order's actual state machine (e.g., dispatching an order
  that was never paid).
- Repudiation (Medium): The handler writes a dispatch record but does not
  log the raw inbound payload or a request ID, so a disputed/erroneous
  dispatch can't later be traced back to a specific inbound call.
- Information Disclosure: Not applicable; this is an inbound-only
  receiver with no response body beyond a 200 OK.
- Denial of Service (Medium): No rate limit on this route; a flood of
  POSTs would each trigger a DB write and a job enqueue.
- Elevation of Privilege: Not applicable beyond the spoofing finding above;
  there's no additional internal privilege being granted past
  triggering fulfillment actions already covered.

Attack-surface delta: before this diff, dispatch could only be triggered by
an authenticated internal operator through the admin panel (already
authorization-gated). After this diff, anyone who can reach this public URL
can trigger the same dispatch action with no authentication at all.

Fix: verify an HMAC-SHA256 signature (per InventoryPartner's documented
webhook-signing scheme) over the raw request body before processing,
reject on mismatch or missing header; validate order_id exists and is in
a state where "ready to ship" is a legal transition before writing;
log the request ID and raw payload hash alongside the dispatch record for
audit; add a per-source rate limit.

Non-overlap note: this finding is independent of whether the handler's
JSON parsing or DB write is itself injection-safe; that would be a
semantic-security-analysis-style taint-tracing question and is out of scope here.
```

Naming convention for the bracketed id:
`threat-modeling.<category>.<short-kebab-case-description>` where category
is one of: `boundary` (trust-boundary crossing findings, tagged with the
relevant STRIDE letter in the body as shown above), `data-classification`,
`third-party-trust`, or `blast-radius`. Always name the STRIDE category(ies)
explicitly in the body text even when the bracketed id uses `boundary` as
the category, so the taxonomy in §5 stays traceable per finding.

## 14. Versioning & Changelog

This skill (`SKILL.md` plus `reference/methodology.md`, versioned together)
follows semantic versioning independent of the skill `name`. Bump policy:

- **MAJOR**: a change to the severity model (§6), the STRIDE/trust-boundary
  category taxonomy (§5), or the bracketed-finding-id naming convention
  (§13); breaking for anything parsing or automating on prior output.
- **MINOR**: a new trigger condition, review pass, heuristic, or worked
  example; a materially expanded decision rule.
- **PATCH**: wording, clarity, or documentation fixes that don't change
  what gets flagged or how it's scored.

Changelog:

- **1.0.0**: Initial release: STRIDE taxonomy mapped to code-review-relevant
  examples, trust-boundary trigger conditions and worksheet, blast-radius-
  tied severity model, confidence scoring, explicit non-overlap boundary
  with `semantic-security-analysis` (and secondary boundaries with `structural-pattern-analysis`,
  `production-readiness`, `api-design`, `database-data-integrity`), worked
  webhook-receiver example.
