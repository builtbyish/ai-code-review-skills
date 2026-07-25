---
name: api-design
description: Reviews API design and contract quality synthesized from REST architectural principles, Microsoft/Google API design guidelines, the GraphQL specification, Protocol Buffers/gRPC compatibility rules, and industry versioning/deprecation practice: resource modeling, HTTP/GraphQL/gRPC semantics correctness, backward-compatibility and breaking-change detection (including protocol-specific rules for REST, GraphQL, and gRPC), versioning strategy, pagination/filtering conventions, and error-response consistency. REST/HTTP JSON is the primary, most-detailed target; GraphQL and gRPC/protobuf have dedicated breaking-change tables. Use when reviewing new or changed API endpoints/contracts (REST, GraphQL, RPC), as a complement to security/quality-focused review skills which do not cover this discipline.
---

# API Design & Contract Review

## 1. Purpose

This skill reviews the **design and contract quality** of an API surface: how
resources are modeled, whether HTTP (or RPC/GraphQL-equivalent) semantics are
used correctly, whether request/response shapes are internally consistent,
and whether changes to an existing contract are safe for the callers who
already depend on it. It answers one question per surface reviewed: *"If I
am a client who integrated against this API yesterday, does today's version
still work the way I expect, and if not, was that handled the way a
breaking change should be?"*

**Honesty about provenance**: unlike the product-reverse-engineered skills
in this library (context-graph-review, multi-pass-verification,
structural-pattern-analysis, semantic-security-analysis,
credential-exposure-analysis), there is
no single vendor being reproduced here. This skill is **synthesized from
established, publicly published API design standards and guidelines**:
Roy Fielding's REST dissertation (architectural constraints), the Microsoft
REST API Guidelines, the Google API Improvement Proposals (AIP, aip.dev),
the JSON:API specification, HTTP semantics as defined in RFC 9110 (and its
predecessor RFC 7231), and commonly cited industry patterns for API
versioning and deprecation (e.g., the way Stripe and GitHub publicly
document their own API versioning, described here generically as
widely-observed practice, not reverse-engineered proprietary research).
Where this skill states a rule, it is citing a public standard or guide, not
inferring undocumented vendor behavior; see `reference/methodology.md` for
direct source citations.

**Use this skill when**: reviewing a new or changed REST endpoint, a
GraphQL schema addition/modification, an RPC service definition (gRPC/proto,
JSON-RPC), an OpenAPI/Swagger spec diff, or any change to a request/response
contract that a separately-deployed or third-party consumer depends on
(mobile app talking to a backend, another team's service, a public/partner
API, a webhook payload shape).

**Out of scope**: purely internal function/method calls with no serialized
wire contract (nothing here applies to an in-process function signature
change reviewed by a type checker); pure implementation-detail refactors
that don't change the observable contract; performance of the underlying
implementation (a different discipline); authentication/authorization
*mechanism* security (covered by security-focused skills; this skill cares
whether auth requirements are consistently and correctly expressed in the
contract, not whether the auth implementation itself is exploitable).

**Protocol coverage: read before applying §3 step 2**: this skill's rules
are organized per-protocol, not as one universal rule set. REST/HTTP JSON is
the primary, most-detailed target (`reference/methodology.md` §1–§3).
GraphQL (§4) and gRPC/Protocol Buffers (§5) have their own breaking-change
tables in the reference doc, because their compatibility rules genuinely
differ from REST's (GraphQL validates queries against the live schema and
has no "ignore unknown field" leniency for removed fields; gRPC keys its
wire format on field number, not name, making field-number reuse a distinct
and more severe failure mode than anything in REST). **Identify the protocol
first, then use the matching section**: do not evaluate a GraphQL schema
against the HTTP status-code table, or a `.proto` diff against HTTP verb
idempotency rules; both are category errors that produce false findings.
**Abstain/defer** if the surface under review is none of REST/HTTP JSON,
GraphQL, or gRPC/protobuf (e.g., a raw TCP binary protocol, MQTT topic
schema, or a message-queue event contract with no schema at all), state
that explicitly rather than forcing REST heuristics onto a protocol they
weren't written for, and recommend the team define an explicit schema for
that surface as a prerequisite to any breaking-change review.

**Two more checkable categories, orthogonal to the three protocols above**:
a **webhook/callback contract** (provider calls consumer: a distinct
compatibility shape from request/response APIs; `reference/methodology.md`
§7) and **spec drift** (the published OpenAPI/GraphQL/proto contract
silently disagreeing with what the implementation actually does, independent
of whether the spec itself changed version-over-version;
`reference/methodology.md` §8). Apply both whenever relevant in addition to
the protocol-specific pass; they are not alternatives to picking a
protocol, they layer on top of it.

## 2. Review Philosophy

- **The contract is a promise to every caller you'll never meet.** Once an
  API is consumed by more than the code in front of you, you cannot see all
  its callers, their retry logic, their schema validators, or their error
  handling. Every design decision should be made as if a stranger's
  production system depends on the exact shape you ship today.
- **Breaking changes are a versioning failure, not just a code change.** A
  field rename, a type change, a newly-required field: none of these are
  "just refactors" once a contract is live. The question is never only "is
  this change correct" but "is this change on the correct side of a version
  boundary."
- **HTTP semantics exist: use them instead of reinventing them (REST/HTTP
  only).** Verbs, status codes, idempotency, and cacheability are
  standardized (RFC 9110) precisely so clients, proxies, caches, and retry
  logic can behave correctly without reading your documentation. Returning
  `200 OK` with an error body, or using `GET` for a state-changing
  operation, breaks that contract silently for every piece of generic HTTP
  infrastructure in the path, **for a REST/HTTP JSON surface.** GraphQL and
  gRPC have their own, different compatibility mechanics (a GraphQL `200`
  with an `errors` array is spec-correct, not a violation of this bullet);
  see `reference/methodology.md` §4–§5 before applying HTTP-verb/status
  reasoning to either.
- **Additive is usually safe; everything else needs scrutiny.** Adding a new
  optional field, a new endpoint, or a new enum value under a documented
  "open enum" contract is low-risk. Removing, renaming, retyping, or
  narrowing (making optional-to-required, loosening-to-strict validation)
  is a compatibility event by default until proven otherwise.
- **Consistency across endpoints is itself a usability feature.** An API
  where pagination, error shape, naming casing, and filtering syntax differ
  endpoint-to-endpoint imposes an integration tax on every consumer, even
  when no single endpoint is individually "wrong." Review the surface, not
  just the diff, whenever feasible.
- **Undocumented behavior is not a contract: it's a trap.** If a
  constraint (required field, valid enum values, rate limit, max page size)
  is only enforced in code and never expressed in the schema/spec/docs,
  clients will inevitably violate it in production and blame the API.

## 3. Review Workflow

Work through these passes in order for each endpoint/schema/service under
review. **Before pass 1**, identify the protocol (REST/HTTP JSON, GraphQL,
or gRPC/protobuf); this determines which reference table passes 2 and 4
use; see "Protocol coverage" in §1.

1. **Resource-modeling pass.** Identify the resource(s) exposed. Are URLs
   nouns representing resources/collections, not verbs describing actions
   (`/orders/{id}/cancel` as a sub-resource action is defensible;
   `/cancelOrder` is not)? Is collection/member nesting consistent
   (`/orders/{id}/items` not `/order-items?orderId=`)? Is pluralization and
   casing consistent with the rest of the surface?
2. **Protocol-semantics pass.**
   - **REST/HTTP JSON**: for each verb used, confirm it matches its defined
     semantics (`reference/methodology.md` §1): is `GET` side-effect-free
     and cacheable? Is `PUT` a full, idempotent replace? Is `PATCH` a
     partial update (idempotent or not, but documented either way)? Is
     `DELETE` idempotent (repeat calls converge to "resource absent," not a
     second error)? Is `POST` reserved for non-idempotent creation/action?
     Confirm the response status code matches the outcome per §2, not just
     "200 for success, 500 for anything else."
   - **GraphQL**: this pass does not apply in the REST sense: a `200`
     status with an `errors` array is spec-correct, not a defect. Instead
     confirm: does every error carry a stable `extensions.code` (or
     equivalent)? Does a non-null field's error correctly null-propagate to
     its nearest nullable ancestor without silently deleting unrelated
     sibling data the client needed? See `reference/methodology.md` §4.
   - **gRPC/protobuf**: confirm the service uses the gRPC status-code space
     correctly (`INVALID_ARGUMENT` vs `FAILED_PRECONDITION` vs
     `NOT_FOUND`, etc.), not a repurposed catch-all like `INTERNAL` for
     client-fault errors. See `reference/methodology.md` §5.
3. **Request/response-contract pass.** For each field: is its type
   unambiguous (string vs. number vs. enum), is required-vs-optional
   explicit, is naming/casing consistent with sibling endpoints
   (`camelCase` vs `snake_case` used uniformly, not mixed), are
   date/time/currency/ID formats consistent with the rest of the surface?
4. **Breaking-change detection pass.** If a previous version of this
   contract exists (prior OpenAPI spec, prior GraphQL schema, prior `.proto`
   file, prior response samples/tests), diff old vs. new field-by-field and
   classify every change as additive or breaking using the matching table in
   `reference/methodology.md`: §3 for REST/HTTP JSON, §4 for GraphQL, §5 for
   gRPC/protobuf. Pay special attention to: removed fields, renamed fields
   (a remove+add pair, easy to miss), changed types, newly required
   fields/arguments, tightened validation (narrower enum, stricter regex,
   lower max length), changed error-response shape, and, for gRPC
   specifically, any reused field or enum number, which is always Critical
   regardless of what else the diff shows (see §5).
5. **Versioning-strategy pass.** Is there an explicit version boundary (URI
   segment, header, media type) for this API? If the change under review is
   breaking per step 4, is it landing on a *new* version rather than
   mutating the existing one in place? If there is no versioning mechanism
   at all, flag that as a structural gap before evaluating individual
   changes.
6. **Pagination / filtering / rate-limit convention pass.** Does any
   collection-returning endpoint risk unbounded response size (no
   pagination)? If paginated, does it match the pattern used elsewhere in
   the surface (cursor vs. offset, parameter names, response envelope
   shape)? Are filtering/sorting query parameters named and behaved
   consistently with sibling endpoints? Are rate-limit signals
   (`Retry-After`, `X-RateLimit-*` or equivalent) present and consistent on
   public-facing surfaces?
7. **Error-response consistency pass.** Does every error path (validation
   failure, not-found, conflict, auth failure, server error) return the
   same error envelope shape as the rest of the API? Does the error body
   carry enough machine-readable structure (a stable error code, not just a
   human string) for clients to branch on programmatically?
8. **Webhook/callback contract pass** (if the surface includes outbound
   provider-to-consumer callbacks). Review these against
   `reference/methodology.md` §7, not the request/response tables above: is
   the payload shape independently versioned so existing subscribers aren't
   force-upgraded on every provider-side change? Are delivery semantics
   (at-least-once, retry/backoff, dead-letter behavior), event ordering
   guarantees (or explicit lack thereof), an idempotency/event-ID field for
   dedup, and a signature/replay-protection scheme all documented?
9. **Spec-drift pass** (if a formal spec, OpenAPI, GraphQL schema, `.proto`,
   is published for this surface). Distinct from pass 4: pass 4 diffs the
   spec against its *own* prior version; this pass checks whether the
   *current* spec still matches the *current* implementation (undocumented
   fields/status codes, type or required/optional mismatches, enum values
   the code emits but the spec doesn't list). See
   `reference/methodology.md` §8. Flag the absence of any automated
   drift/contract-test check as a structural gap on any surface with a
   formal published spec.

## 4. Decision Framework

Weigh each finding against these questions to set severity:

- **Does this change break an existing consumer without a version bump?**
  This is the single highest-weight question. A breaking change correctly
  landed on a new version, with the old version still served, is a
  non-issue for compatibility (though still worth a design comment). The
  same change made in place on an existing version is a compatibility
  incident waiting to happen.
- **Does misuse of HTTP semantics cause a real client-side bug, not just a
  style deviation?** A `GET` with side effects will be silently retried by
  browsers, CDNs, link prefetchers, and HTTP client libraries: that's a
  correctness bug, not a nitpick. A non-idempotent `PATCH` that a generic
  retry-on-5xx client assumes is safe to retry can cause duplicate
  side-effects, also a correctness bug. Contrast with a merely
  unconventional-but-consistent verb choice, which is a style note.
  Distinguish "will cause a bug for a plausible class of clients" from
  "isn't how I'd have done it."
  See `reference/methodology.md` for the idempotency/safety reference used
  to make this call precisely.
- **Is the inconsistency severe enough to cause integration bugs, or is it
  cosmetic?** Two endpoints using `snake_case` vs `camelCase` inconsistently
  is a real (if minor) integration cost: client code generators and
  strict deserializers choke on it. Two endpoints using slightly different
  but both-reasonable pluralization is closer to cosmetic. Judge by whether
  a generic client (schema-driven codegen, strict typed deserializer) would
  actually fail or misbehave, not by aesthetic preference.
- **Is the surface public/versioned-and-promised, or internal/explicitly
  unstable?** The same defect is more severe on a public, documented,
  SLA-backed API than on an internal service explicitly marked pre-1.0 or
  "unstable, no compatibility guarantee." Confirm which regime applies
  before finalizing severity (see §10).

## 5. Issue Categories

| Category | What it covers |
|---|---|
| Resource/URL modeling | Verbs in URLs, inconsistent pluralization/nesting, resource hierarchy that doesn't reflect ownership, action endpoints that should be sub-resources or vice versa. |
| HTTP verb misuse | State-changing `GET`, non-idempotent `PUT`, using `POST` where `PUT`/`PATCH`/`DELETE` is the correct semantic fit, missing/incorrect use of `PATCH` for partial updates. |
| HTTP status code misuse | `200 OK` returned with an error payload, `404` used for authorization denial (or vice versa, leaking existence), `500` used for client input errors, missing `201`/`202`/`204` where warranted. |
| Breaking changes without version bump | Removed field, renamed field, changed field type, newly-required field, tightened enum/validation, changed error shape, landed on an existing version. |
| Missing/inconsistent pagination | Unbounded list endpoints; paginated endpoints using a different cursor/offset convention or response envelope than the rest of the surface. |
| Missing/inconsistent filtering-sorting conventions | Ad hoc query parameter naming per endpoint; sort/filter syntax that diverges from the rest of the surface. |
| Inconsistent error-response shape | Different error envelopes across endpoints (`{error: string}` vs `{errors: [...]}`), missing stable machine-readable error codes. |
| Missing input validation reflected in the contract | Constraints enforced only in code/business logic, undocumented in the schema/spec (no `maxLength`, no enum, no format), leaving clients to discover them via failed requests. |
| Idempotency-key support missing | Unsafe-but-retryable operations (payment/order creation, non-idempotent `POST`) with no `Idempotency-Key`-style mechanism, risking duplicate side effects on client retry. |
| Versioning-strategy gaps | No version identifier in path/header/media-type at all; a version scheme present but no deprecation window/sunset communication mechanism for retiring old versions. |
| Over-fetching/under-fetching design smells | Chatty APIs requiring many round-trips for one logical operation, N+1-inducing list-then-fetch-detail designs, no field-selection/sparse-fieldset mechanism on a heavy resource. |
| Inconsistent naming/casing | Mixed `camelCase`/`snake_case`, inconsistent ID field naming (`id` vs `orderId` vs `order_id`) across the same surface. |
| Missing/incorrect content negotiation | No/incorrect `Content-Type`/`Accept` handling, media-type versioning claimed but not actually implemented, inconsistent handling of unsupported media types. |
| Webhook/callback contract instability | Payload shape changed with no independent webhook-version signal forcing every subscriber to react at once; no idempotency/event-ID for retry dedup; no documented delivery/retry/ordering guarantees; signature/replay-protection scheme changed without a migration window. |
| Spec drift (implementation vs. published contract) | Response includes fields absent from the published OpenAPI/GraphQL/proto spec; implementation returns a status code, enum value, or nullability the spec doesn't document; documented examples no longer match real responses; present even when the spec's own version history shows no breaking change. |
| GraphQL breaking schema change | Field/argument removed, argument made required without a default, non-null field loosened to nullable, type/field renamed without `@deprecated` staging, type removed from a `union`/interface still targeted by existing fragments. |
| gRPC/protobuf wire-compatibility break | Reused field or enum number (always Critical), field number changed, wire-incompatible field type change, singular/repeated cardinality change, removed field left un-`reserved`. |

*The two rows immediately above (GraphQL, gRPC/protobuf) apply only within
their named protocol; see "Protocol coverage" in §1 before using them. The
webhook and spec-drift rows above those are cross-protocol and apply
whenever relevant, regardless of which protocol table is otherwise in use.*

## 6. Severity Definitions

Five tiers, compatible with the master-review-framework's unified severity
model, mapped to consumer impact rather than code-quality abstractness:

| Severity | Meaning | Example |
|---|---|---|
| **Critical** | A breaking change shipped on an existing, already-consumed version with no version bump; will silently break existing integrations the moment it deploys. Also Critical regardless of versioning: any change whose failure mode is silent data corruption rather than a clean error. | A response field's type changes from string to integer on `v1` in place; a required field is added to an existing endpoint's request body without a new version; a gRPC/protobuf field or enum number is reused after the original was removed (silently reinterprets old wire data under new semantics: flag this at Critical even on a brand-new, low-traffic service, because the mechanism is deterministic, not consumer-population-dependent). |
| **High** | A contract defect that will cause concrete client-side bugs for a plausible class of consumers, even if not an in-place breaking change: misused HTTP semantics with real behavioral consequences, or a versioning/deprecation gap that will strand existing consumers with no migration path. | Side-effecting `GET` endpoint that generic HTTP caches/prefetchers will replay; no versioning mechanism at all on a public API about to take its first breaking change; missing idempotency-key support on a payment-creation `POST`. |
| **Medium** | A real design defect with contained impact: inconsistency likely to cause integration friction or occasional bugs, not systemic breakage. | Inconsistent pagination convention between two endpoints; error-response shape differs across endpoints without a stable error code; unbounded list endpoint with no pagination on a low-traffic internal resource. |
| **Low** | A design smell worth fixing but unlikely to cause a functional bug: style/consistency issue a careful client would tolerate. | Mixed casing convention on a rarely-used field; slightly non-idiomatic but internally consistent URL nesting. |
| **Informational** | A stylistic or best-practice nitpick with no realistic functional consequence. | Pluralization inconsistency on an endpoint with a single, well-documented consumer; a naming preference with no ambiguity risk. |

## 7. Confidence Scoring

Report confidence (0–100%) alongside every finding, and be explicit about
the two things that limit it in this domain specifically:

- **Whether "breaking" actually depends on unknowable consumer behavior.**
  A field type change is unambiguously breaking for a consumer using strict
  JSON Schema/OpenAPI validation or a generated typed client, and may be a
  non-event for a consumer using loose, duck-typed parsing. Unless the
  actual consumer population and their validation strictness is known, state
  this uncertainty explicitly rather than asserting a single universal
  impact ("breaking for strict/typed consumers; may pass silently for loose
  ones, actual impact depends on consumer implementations not visible
  here").
- **Whether a documented contract exists.** A change against a formal,
  versioned OpenAPI spec or GraphQL schema can be diffed mechanically and
  classified with high confidence. A change against an implicit,
  undocumented contract (hand-written handler, no spec) requires inferring
  the "previous contract" from code/tests/samples, which is inherently
  lossier; lower confidence accordingly and say what would raise it (e.g.,
  "confidence would rise to High if a prior OpenAPI spec or contract test
  suite were available for diffing").
- **HIGH (80–100%)**: change diffed directly against a documented,
  versioned contract (OpenAPI/GraphQL schema/proto); classification is
  mechanical and unambiguous.
- **MEDIUM (50–79%)**: contract inferred from code/handler behavior and
  test fixtures rather than a formal spec; classification is reasoned but
  not diffed against ground truth.
- **LOW (<50%)**: impact depends materially on unknown consumer behavior
  (validation strictness, whether a field is actually used) or on
  documentation/spec that wasn't available to review.

## 8. Review Prompts

1. **Breaking-change diff**: "Diff this endpoint's/schema's request and
   response shape against its previous version (spec, schema, or inferred
   from prior code/tests). Classify every field-level change as additive or
   breaking using the classification table, and state which version this
   change is landing on."
2. **HTTP-semantics sweep**: "For every state-changing endpoint in this
   diff, check: does the HTTP verb match its defined semantics (safety,
   idempotency), and does every response path use the status code that
   correctly describes its outcome? Flag any verb/status mismatch and name
   the concrete client-side consequence."
3. **Surface-consistency check**: "Compare this new/changed endpoint against
   the rest of the API surface for naming/casing, pagination convention,
   filtering/sorting syntax, and error-response shape. Flag every point of
   divergence and say whether a generic schema-driven client would actually
   fail on it or just find it inconsistent."
4. **Versioning-boundary check**: "Determine whether this API has an
   explicit versioning mechanism (URI/header/media-type). If this change is
   breaking, confirm it is landing on a new version with the old version
   still served, and that a deprecation/sunset window is communicated for
   whichever version is being phased out."
5. **Idempotency/retry-safety check**: "For every unsafe (state-changing,
   non-idempotent-by-default) operation, especially payment/order/resource
   creation, check whether an idempotency-key mechanism exists. Identify any
   place a naive client retry (on timeout or 5xx) would cause a duplicate
   side effect."
6. **Contract-documentation check**: "For every field with an implicit
   constraint enforced in code (required-ness, enum values, length/format
   limits, rate limits), confirm it's expressed in the actual contract
   (OpenAPI schema, GraphQL type, documented headers), not just enforced
   silently at runtime."
7. **Webhook/callback contract check**: "For every outbound webhook/callback
   this surface sends, confirm: payload shape is versioned independently of
   the request/response API, every event carries a stable ID for
   consumer-side dedup, delivery-retry/ordering guarantees are documented,
   and the signature/replay-protection scheme is treated as a breaking-change
   surface in its own right."
8. **Spec-drift check**: "Compare the published OpenAPI/GraphQL/proto spec
   against the actual current implementation (not against its own prior
   version); flag any field, status code, or enum value the implementation
   produces that the spec doesn't document, and any required/optional or
   nullability claim the spec makes that the implementation doesn't honor."

## 9. Heuristics: Concrete Anti-Patterns to Scan For

- Verbs in URL paths: `/getUser`, `/deleteOrder`, `/createInvoice` instead
  of `GET /users/{id}`, `DELETE /orders/{id}`, `POST /invoices`.
- `GET` requests that create, mutate, or delete state (a "read" endpoint
  with a side effect hidden in its handler).
- `200 OK` returned with an error payload in the body instead of a 4xx/5xx
  status (breaks generic HTTP error handling, caching, and monitoring).
- `DELETE` that isn't actually idempotent: errors (`404`/`500`) on a
  second call instead of converging to "already gone" (`204`/`404` treated
  as success by the client contract).
- A field removed or renamed in a response without a corresponding new API
  version.
- A previously-optional request field becoming required in place, without a
  version bump.
- An enum value removed, or validation narrowed (shorter max length,
  tighter regex), in place on an existing version.
- Inconsistent date/time formatting across endpoints (ISO 8601 in one place,
  Unix epoch or locale-formatted strings in another).
- Missing `Idempotency-Key` (or equivalent) support on payment- or
  order-creation-style `POST` endpoints.
- Unbounded list endpoints with no pagination at all.
- Inconsistent error body shape across endpoints: `{error: string}` on one,
  `{errors: [...]}` on another, no shared/stable error code field.
- Missing rate-limit signaling headers (`Retry-After`, `X-RateLimit-*` or
  equivalent) on a public-facing API.
- Secrets, internal database IDs, or internal-only fields leaking into
  response payloads with no product reason for a client to see them.
- A resource identifier's type or format changing between versions
  (numeric ID to UUID) without a migration path for existing references.
- **GraphQL**: a field/type renamed in place instead of adding the new name
  and marking the old one `@deprecated(reason: "...")`; a non-null field
  demoted to nullable without a version/consumer-communication plan; a
  required argument added to an existing field with no default value.
- **gRPC/protobuf**: a field or enum number reused after removal (always
  flag at Critical); a field removed without adding its number to
  `reserved`; a field's wire type changed outside protobuf's documented
  compatible-type pairs; an RPC method's request/response message type
  changed without regenerating and redeploying every client stub in
  lockstep.
- **Webhooks/callbacks**: a payload shape changed with no independent
  webhook-version field/setting, forcing every subscriber to react
  simultaneously; no event-ID/idempotency key for retry deduplication; no
  documented delivery-retry, ordering, or signature/replay-protection
  contract.
- **Spec drift**: an implementation returning a field, status code, or enum
  value the published OpenAPI/GraphQL/proto spec doesn't document (or
  omitting one the spec claims is always present), a defect even when the
  spec file itself shows no version-over-version change, and invisible to a
  spec-vs-prior-spec diff.

## 10. False-Positive Reduction

Do **not** flag, or flag only as Informational:

- Changes to an API explicitly documented as unstable/pre-1.0/experimental
  with a stated no-compatibility-guarantee policy: the whole point of that
  designation is to allow breaking changes without a version bump; confirm
  the documentation actually says this before relying on it.
- A genuinely additive-only change: new optional field, new endpoint, new
  enum value under a contract that documents enums as open/extensible for
  its consumers.
- A documented and intentional breaking change that **is** correctly
  versioned (new version created, old version still served) and
  communicated with a deprecation window (sunset date published, old
  version still functional during the window); this is versioning working
  as intended, not a defect; note it as a well-handled change, not a
  finding.
- Internal, unversioned APIs between services owned and deployed together
  in lockstep (same deploy unit/monorepo release), where "breaking change"
  has no real meaning because producer and consumer always ship together;
  confirm this deployment coupling before applying the exemption.
- Stylistic differences that a strict typed client would tolerate without
  incident (e.g., a field ordering difference in a JSON object, which is
  semantically irrelevant).
- A GraphQL response returning HTTP `200` alongside a populated `errors`
  array: this is spec-correct GraphQL execution behavior, not a REST
  status-code violation; do not flag it using the §2/HTTP status-code
  table (see `reference/methodology.md` §4).
- A gRPC field removed *and* its number/name correctly added to `reserved`:
  this is the correct retirement procedure, not a defect; the finding would
  be a removal that *fails* to reserve the number (flag that instead).
- A GraphQL field/type marked `@deprecated` with a `reason` pointing to its
  replacement, while still functional; this is the intended deprecation
  mechanism working as designed, analogous to a REST `Deprecation` header;
  note it as well-handled, not a finding.
- A consumer's own assumption that webhook events arrive in order, when the
  provider's documented contract explicitly states no ordering guarantee:
  this is a consumer-side bug, not a provider contract defect; confirm what
  the contract actually promises before flagging.
- A webhook payload change shipped under a new, opt-in webhook API version
  (subscribers must explicitly upgrade their configured version to receive
  the new shape); this is the correct webhook-equivalent of a versioned
  breaking change, not a defect.

## 11. Best Practices to Recommend to Teams

- Publish and version-control a formal contract (OpenAPI spec, GraphQL
  schema, `.proto` files) as the source of truth, and diff it in CI on
  every change: this is what turns breaking-change detection from manual
  review into an automated gate.
- Adopt one versioning strategy deliberately (URI, header, or media-type;
  see `reference/methodology.md` for tradeoffs) and apply it consistently
  rather than mixing schemes across the surface.
- Treat "additive-only" as the default target for changes on an existing
  version; anything else goes through a deliberate new-version process.
- Publish a deprecation policy with a concrete sunset timeline and
  machine-readable deprecation signaling (`Deprecation`/`Sunset` headers or
  equivalent) so consumers can detect and react to an impending removal
  programmatically, not just via a changelog.
- Standardize a single error-response envelope with a stable, documented
  machine-readable error code field, used by every endpoint without
  exception.
- Standardize pagination, filtering, and sorting conventions once, in a
  shared internal guideline, and apply them to every new endpoint rather
  than re-deciding per endpoint.
- Require idempotency-key support on any unsafe, retryable, side-effecting
  operation where a duplicate side effect would be costly (payments, order
  creation, provisioning).
- Run contract tests against real consumer expectations (consumer-driven
  contract testing) in addition to schema diffing, to catch breaking changes
  that are structurally additive but semantically breaking (e.g., a field's
  meaning changes even though its type doesn't).
- Run an automated spec-drift check (replay real/recorded request-response
  pairs against the published OpenAPI/GraphQL/proto spec in CI) as a
  complement to version-over-version spec diffing; the two catch different
  failure modes (see `reference/methodology.md` §8).
- Version webhook payloads independently of the request/response API
  (a per-endpoint-configurable webhook API version, or an `apiVersion` field
  in every event), and give every event a stable ID for consumer-side
  idempotent processing of retried deliveries (see
  `reference/methodology.md` §7).

## 12. Reusable Review Checklist

- [ ] Confirmed resource modeling uses nouns, not verbs, with consistent
      hierarchy/pluralization.
- [ ] Verified each HTTP verb used matches its defined safety/idempotency
      semantics.
- [ ] Verified each response uses the status code that correctly describes
      its outcome (not a blanket 200/500).
- [ ] Diffed request/response contract against the previous version (spec,
      schema, or inferred) and classified every change additive/breaking.
- [ ] Confirmed any breaking change lands on a new version, with the old
      version still served during a communicated deprecation window.
- [ ] Confirmed a versioning mechanism exists at all (path/header/media-type)
      before evaluating individual changes against it.
- [ ] Checked collection endpoints for pagination, and pagination convention
      consistency with the rest of the surface.
- [ ] Checked filtering/sorting parameter naming and behavior consistency
      across the surface.
- [ ] Checked error-response shape consistency and presence of a stable
      machine-readable error code across all endpoints touched.
- [ ] Confirmed implicit constraints (required-ness, enums, length/format,
      rate limits) are expressed in the actual contract, not just enforced
      in code.
- [ ] Checked unsafe/retryable state-changing operations for
      idempotency-key support.
- [ ] Checked naming/casing consistency (field names, ID conventions,
      date/time formats) across the surface.
- [ ] Checked content-negotiation correctness (`Content-Type`/`Accept`
      handling) where relevant.
- [ ] Applied the false-positive exemptions (§10) before finalizing findings.
- [ ] Assigned severity and confidence to every finding per §6–7.
- [ ] If the surface includes webhooks/callbacks: checked payload
      versioning independence, delivery/retry/ordering documentation, an
      idempotency/event-ID field, and the signature/replay-protection
      scheme (`reference/methodology.md` §7).
- [ ] If a formal spec is published: checked for drift between the spec and
      the actual implementation (undocumented fields/status
      codes/enum values, required-vs-optional mismatches), not just
      spec-vs-prior-spec diffs (`reference/methodology.md` §8).

## 13. Communication Style

State findings in terms of **which class of consumer breaks and how**:
never a generic "this might break clients." Name the concrete client
behavior that fails:

```
Finding: Breaking change without version bump
Endpoint: GET /v1/orders/{id}
Change: `status` field changed from string enum (`"pending"|"shipped"|...`)
to integer status code, in place on v1.
Impact: Any client strictly validating responses against the previous
OpenAPI schema will reject this response outright (type mismatch on
`status`). Any client using a generated typed SDK will fail to deserialize
the field. A loosely-typed client that only checks truthiness of `status`
may not notice immediately, but any downstream logic branching on the
string values will silently misbehave.
Severity: Critical (confidence: High, diffed directly against the
published v1 OpenAPI spec).
Fix: Introduce this as `v2` (or a new field, e.g. `statusCode`, alongside
the still-present `status` string) rather than changing `v1`'s `status`
type in place; publish a deprecation window for `v1` if the intent is to
retire the string form.
```

Lead every finding with the concrete breakage mechanism (schema validation
failure, codegen failure, silent misbehavior, cache/proxy misbehavior, retry
duplication) rather than an abstract severity label alone: the mechanism is
what makes the finding actionable to both the API author and the consumer
team.

## 14. Skill Versioning

This SKILL.md and its `reference/methodology.md` are versioned together.
Record every substantive change here (new/changed rules, scope changes,
corrected inaccuracies), not wording polish, so an integrating platform
can track what a given review pass was actually checked against.

| Version | Change |
|---|---|
| 1.2.0 | Added missing HTTP status codes to methodology §2 (`301`, `302`, `304`, `405`, `410`, `502`, `504`). Added webhook/callback contract stability as a distinct reviewable category (methodology §7: independent payload versioning, delivery/retry/ordering, idempotency/event-ID, signature contract) and OpenAPI/spec-drift detection as a distinct, concrete review step (methodology §8: implementation-vs-published-spec mismatch, orthogonal to version-over-version spec diffing). Added corresponding workflow passes (8, 9), Issue Categories rows, Heuristics bullets, False-Positive Reduction entries, Best Practices bullets, checklist items, and Review Prompts (7, 8). |
| 1.1.0 | Added dedicated GraphQL (methodology §4) and gRPC/protobuf (methodology §5) breaking-change tables, extending coverage beyond the original REST-only body to match the frontmatter's stated REST/GraphQL/RPC scope. Added a protocol-identification step to the review workflow; added GraphQL/gRPC rows to Issue Categories, Heuristics, and False-Positive Reduction; clarified the "field made required (response)" classification row; marked gRPC field/enum-number reuse as unconditionally Critical. |
| 1.0.0 | Initial REST/HTTP-focused release: resource modeling, HTTP verb/status semantics, breaking-change classification, versioning strategy comparison, pagination/error-consistency review passes. |
