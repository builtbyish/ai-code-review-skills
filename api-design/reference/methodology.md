# API Design Review: Reference Methodology

This reference supplies the detailed tables the SKILL.md workflow points to:
HTTP verb/status semantics, a breaking-vs-non-breaking change classification
table, and a versioning-strategy comparison. All of it is drawn from public
standards and widely published API design guides; see Sources at the end.

**Scope of §1–§3**: these three sections apply to REST/HTTP-style JSON APIs
(the primary target of this skill). GraphQL and gRPC/protobuf contracts use
different wire mechanics and **do not** get evaluated against HTTP verb
safety/idempotency or the HTTP status-code table; see §4 (GraphQL) and §5
(gRPC/Protocol Buffers) for their protocol-appropriate rules. Applying §1/§2
to a GraphQL or gRPC surface is itself a false positive (e.g., flagging a
GraphQL query error returned with a `200` HTTP status: that is spec-correct
GraphQL behavior, not a REST status-code violation). Determine the protocol
first, then use the matching section.

## 1. HTTP Verb Semantics: Safety, Idempotency, and Correct Use (REST/HTTP)

Per RFC 9110 §9 (HTTP Semantics; supersedes RFC 7231 §4), each method has a
defined **safety** (does it have server-side side effects the client didn't
explicitly request?) and **idempotency** (does making the same call N times
have the same effect as making it once?) property. Violating these breaks
assumptions made by caches, proxies, browsers, retry logic, and link
prefetchers, not just a style guideline.

| Method | Safe? | Idempotent? | Correct use | Common misuse |
|---|---|---|---|---|
| `GET` | Yes | Yes | Retrieve a representation of a resource/collection; must not have side effects the client didn't request (view counters via async logging are fine; mutating application state is not). Cacheable by default. | Used to trigger a state change (`GET /deleteOrder?id=1`, `GET /users/{id}/activate`). Any generic HTTP cache, CDN, browser prefetcher, or crawler may issue this request without the "intent" the API author assumed. |
| `HEAD` | Yes | Yes | Same as `GET` but headers only, no body: used for existence/metadata checks. | Rarely misused, but sometimes omitted where a cheap existence check would avoid a full `GET`. |
| `PUT` | No | Yes | Full replacement of a resource at a known URI; calling it twice with the same body leaves the resource in the same end state. Should create if absent (with `201`) or replace if present (with `200`/`204`). | Used for partial updates (only some fields sent, rest silently defaulted/nulled) or made non-idempotent by embedding server-side "increment"/"append" semantics. |
| `PATCH` | No | Not guaranteed, but often designed to be | Partial update to a resource. RFC 5789 does not require idempotency, but well-designed PATCH semantics (e.g., JSON Merge Patch, JSON Patch with absolute values) are idempotent in practice; document whether this API's PATCH is idempotent. | Treating PATCH as automatically idempotent without designing it that way (e.g., an "increment this counter by N" PATCH body is inherently non-idempotent) and failing to document that fact, so naive retry logic double-applies it. |
| `POST` | No | No (by default) | Create a new resource under a collection, or perform a non-idempotent action/RPC-style operation that doesn't map cleanly to the other verbs. Response should typically be `201 Created` with a `Location` header for resource creation. | Used as a catch-all for operations that are actually idempotent and should be `PUT`/`DELETE`; used for creation without idempotency-key support, so a client retry after a timeout creates a duplicate resource. |
| `DELETE` | No | Yes | Remove a resource; the *end state* (resource absent) is the same whether called once or N times. A well-designed `DELETE` returns `204`/`404` on a second call (already gone), not an error. | Second call returns `500`/`409`/an unhandled exception instead of treating "already deleted" as a normal idempotent outcome: this is the most common idempotency-in-name-only bug. |
| `OPTIONS` | Yes | Yes | Discover allowed methods/CORS preflight. | Rarely misused; occasionally omitted, breaking CORS for browser clients. |

**Why this matters beyond style**: safety and idempotency are load-bearing
assumptions for generic infrastructure. A safe method may be prefetched,
retried automatically by HTTP clients on connection failure, or cached by
intermediaries without asking the application. An idempotent method may be
retried by client libraries on `5xx`/timeout without the risk of a duplicate
effect. Misusing either creates bugs that show up only under retry, caching,
or prefetching conditions, often intermittent and hard to reproduce.

## 2. HTTP Status Code Reference: When Each Is Correct (REST/HTTP)

| Code | Name | Correct when | Common misuse |
|---|---|---|---|
| `200` | OK | Successful `GET`/`PUT`/`PATCH`/`POST` (non-creation) with a response body. | Used for errors (error payload in body, status still `200`): breaks generic HTTP error handling, monitoring, and caching heuristics that key off status class. |
| `201` | Created | Successful `POST` (or `PUT` to a new URI) that created a resource; should include a `Location` header pointing to the new resource. | `200` returned instead, forcing clients to guess whether creation occurred; `Location` header omitted. |
| `202` | Accepted | Request accepted for asynchronous processing; the operation's outcome isn't yet known/complete at response time. | Returned for synchronous operations that actually already completed (misleads clients about whether to poll). |
| `204` | No Content | Successful operation with intentionally empty body: canonical for `DELETE` and for `PUT`/`PATCH` that don't need to return the updated resource. | `200` with an empty body used instead, ambiguous whether the empty body is intentional or a bug. |
| `301` | Moved Permanently | The resource's canonical URI has permanently changed; clients/caches should update stored links to the new location. | Used for a temporary relocation (should be `302`/`307`), or used as an ad hoc substitute for a proper API-versioning/deprecation signal instead of the mechanisms in §6. |
| `302` | Found | The resource is temporarily available at a different URI; the original URI may become valid again and should not be updated permanently by the client. | Used where `301` (permanent) is actually meant, so clients/caches keep re-hitting a stale URI indefinitely; historically ambiguous about whether the method/body is preserved across the redirect: prefer `307`/`308` when method preservation matters. |
| `304` | Not Modified | Conditional `GET`/`HEAD` (`If-None-Match`/`If-Modified-Since`) where the resource is unchanged since the client's cached copy; body omitted. | Conditional-request/ETag support omitted entirely, forcing clients to re-fetch and re-parse a full unchanged payload on every poll: a missed efficiency contract, not just a style gap. |
| `400` | Bad Request | Malformed request the server cannot process regardless of authorization/existence (invalid JSON, missing required field, invalid parameter type). | Used for authorization failures or business-rule violations that have more specific codes (`401`/`403`/`409`/`422`). |
| `401` | Unauthorized | Missing or invalid authentication credentials. (Note: semantically about *authentication*, despite the name.) | Used interchangeably with `403`, blurring "who are you" vs. "you can't do that." |
| `403` | Forbidden | Authenticated, but not authorized for this action/resource. | Used where `404` would avoid leaking existence of a resource the requester has no rights to know about (a deliberate, security-conscious choice on some APIs; confirm intent rather than assuming `403` is always "more correct"). |
| `404` | Not Found | Resource does not exist (or, deliberately, to avoid confirming existence to an unauthorized caller). | Used for transient/server-side failures unrelated to resource existence. |
| `405` | Method Not Allowed | The HTTP method used isn't supported on this resource (e.g., `DELETE` on a collection that only supports `GET`/`POST`); response should include an `Allow` header listing the methods that are supported. | Collapsed into a generic `404`/`400` instead, losing the specific "right resource, wrong verb" signal; `Allow` header omitted, leaving the client to guess what would have worked. |
| `409` | Conflict | Request conflicts with the current state of the resource (concurrent edit conflict, duplicate unique key, state machine violation, e.g., cancelling an already-shipped order). | Used generically for any client-side error rather than reserving it for state conflicts; or a genuine conflict returns `400`/`422`, losing the distinct "retry after resolving the conflict" semantic. |
| `410` | Gone | Resource has been permanently removed and is known not to be coming back: distinct from `404`'s "not found," which asserts nothing about permanence. The canonical status for a deliberately retired/sunset endpoint or resource. | Retired endpoints returning `404` instead, giving the client no signal that the absence is intentional and permanent rather than a transient routing bug; pair with the versioning/deprecation pass (§9 in SKILL.md) when sunsetting an endpoint. |
| `422` | Unprocessable Entity | Syntactically valid request, semantically invalid (fails validation rules, e.g., end date before start date, invalid enum value). Not in RFC 9110 core but WebDAV-origin and de facto standard for validation errors, used this way by Microsoft and many REST guides. | Conflated with `400` (losing the syntax-vs-semantics distinction) or with `409`. |
| `429` | Too Many Requests | Rate limit exceeded; should include `Retry-After` and ideally `X-RateLimit-*`-style headers. | Missing rate-limit headers, leaving clients to guess backoff timing; or rate limiting signaled via `503`/`403` instead of the purpose-built code. |
| `500` | Internal Server Error | Unexpected server-side failure, not the client's fault. | Used for client input errors (should be `4xx`), collapsing the client-vs-server-fault distinction that determines whether a client should retry or fix its request. |
| `502` | Bad Gateway | A gateway/reverse-proxy received an invalid or malformed response from the upstream backend server it was proxying to. | Used interchangeably with `500`/`503`, losing the distinction between "this service itself failed" and "a dependency this service calls failed," which matters for on-call triage and client retry logic. |
| `503` | Service Unavailable | Server temporarily unable to handle the request (overload, maintenance); should include `Retry-After` where feasible. | Used interchangeably with `500`, losing the "transient, retry later" signal. |
| `504` | Gateway Timeout | A gateway/reverse-proxy timed out waiting for a response from the upstream backend server. | Used interchangeably with `503`/`500`, losing the "timed out, not overloaded/crashed" distinction that should inform a different backoff strategy. |

## 3. Breaking vs. Non-Breaking Change Classification (REST/HTTP JSON)

Classify every contract change against this table. "Strict consumer" means
one validating against a schema (OpenAPI/JSON Schema/GraphQL type system) or
using a generated typed client; "lenient consumer" means one doing
duck-typed/best-effort parsing.

| Change | Classification | Why |
|---|---|---|
| New optional field added to a response | Non-breaking | Existing consumers ignore unknown fields by default in virtually all deserialization models. |
| New optional field added to a request | Non-breaking | Existing consumers who don't send it are unaffected; server must supply a sensible default. |
| New required field added to a request | Breaking | Existing consumers who don't send it will now fail validation they previously passed. |
| Field removed from a response | Breaking | Any consumer reading that field (directly or via strict schema requiring its presence) fails or silently loses data. |
| Field removed from a request (server stops accepting it) | Non-breaking if the server ignores rather than rejects it; breaking if the server now returns an error for its presence | Distinguish "field no longer has an effect" (usually tolerable) from "field presence now causes a validation error" (breaking). |
| Field renamed | Breaking | Equivalent to simultaneous remove + add; every existing consumer reading the old name breaks, even though a semantically identical field exists under a new name. |
| Field type changed (e.g., string to integer) | Breaking | Strict/typed consumers fail deserialization outright; even lenient consumers' downstream logic (string comparison, formatting) likely misbehaves. |
| Response field's presence guarantee weakened (previously always-present, now sometimes absent/nullable) | Breaking | Consumers that assumed the field was always present (strict schema, non-null typed deserializer, code that reads it unconditionally) now hit a missing/null value they never handled. This is the direction that actually matters for response fields: note that response fields becoming *newly guaranteed present* (optional-to-always-present) is the non-breaking direction and needs no flag. |
| Field made optional that was previously required (request) | Non-breaking | Strictly loosens a constraint; existing consumers who always sent it are unaffected. |
| Enum value added (response) | Usually breaking for strict consumers; non-breaking for lenient/open-enum consumers | A consumer with a closed `switch`/`enum` type that doesn't handle unknown values may throw, crash a deserializer, or silently drop the record depending on language/library. Non-breaking only if the contract explicitly documents the enum as open/extensible and consumers are told to handle unknown values gracefully (e.g., a documented default/"unknown" case). Treat as breaking by default unless open-enum semantics are explicitly documented. |
| Enum value removed (response) | Breaking | Any consumer whose logic depends on that value being possible (mapping tables, exhaustive switches) has a gap; upstream data that previously mapped to it now has undefined representation. |
| Enum value added (request, i.e., new valid input) | Non-breaking | Existing consumers who don't send the new value are unaffected. |
| Validation tightened (shorter max length, narrower regex, added format constraint) on a request field | Breaking | Existing consumers sending previously-valid values that now fail the new constraint will start seeing errors. |
| Validation loosened (longer max length, wider allowed values) on a request field | Non-breaking | Strictly a superset of previously accepted input. |
| Default value changed for an optional field | Breaking in effect, even though the schema/type is unchanged | Consumers who omit the field to get the old default now silently get different behavior; schema diffing alone won't catch this, requires semantic review. |
| Error response shape changed (e.g., `{error: string}` to `{errors: [...]}`) | Breaking | Any consumer parsing the error body programmatically (not just displaying it) breaks. |
| Pagination mechanism changed (offset to cursor, or response envelope changed) | Breaking | Consumers iterating pages using the old parameter/response shape stop paginating correctly (may silently under/over-fetch or loop). |
| Resource identifier format changed (numeric ID to UUID, or ID reuse pattern changed) | Breaking | Any consumer persisting or comparing IDs, or relying on numeric ordering/monotonicity, breaks. |
| New endpoint added | Non-breaking | Purely additive to the surface. |
| Endpoint removed | Breaking | Self-evident; requires a deprecation window unless explicitly pre-1.0/unstable. |
| Rate limit tightened | Breaking in effect (not a schema change, but a behavioral one) | Consumers operating near the previous limit now receive `429`s they didn't before; treat as a compatibility event requiring communication even though no field changed. |

**The nuance on enum additions deliberately called out**: whether an added
enum value is breaking depends entirely on how strictly consumers validate
and handle the enum type: this is a property of the *consumer population*,
not something derivable purely from the schema diff. A GraphQL schema or
OpenAPI spec that documents an enum as closed makes any addition a breaking
change for spec-compliant strict clients by definition. A contract that
explicitly documents "treat unknown enum values as N/A, do not fail" shifts
this to non-breaking. Absent explicit documentation, assume closed/strict
and classify as breaking.

## 4. GraphQL-Specific Breaking-Change Rules

GraphQL has its own type system and its own breaking-change semantics,
distinct from REST's HTTP-verb/status-code model. Do not apply §1/§2 to a
GraphQL surface. Classify GraphQL schema changes against this table (this is
also, independently, exactly what tools like `graphql-inspector` /
Apollo's schema-diff check for; this table exists to let a human or agent
reviewer reach the same verdict without tooling):

| Change | Classification | Why |
|---|---|---|
| Field added to a type | Non-breaking | Existing queries don't select it; purely additive. |
| Argument added to a field, with a default value | Non-breaking | Existing queries that omit it get the default. |
| Argument added to a field, without a default (required) | Breaking | Existing queries omitting the argument now fail validation. |
| Field removed from a type | Breaking | Any existing query selecting that field fails at validation time (GraphQL validates the query against the live schema on every request; there is no "ignore unknown field" leniency in the other direction). |
| Argument removed from a field | Breaking | Existing queries passing that argument fail validation. |
| Field's return type changed to an unrelated type | Breaking | Response shape for that selection changes incompatibly; typed clients (codegen) fail to compile/deserialize. |
| Field nullability tightened: nullable to non-null | Non-breaking in practice | Existing clients already handle a possible null; a guaranteed value is a strict superset of that. (Note: this is the opposite direction from REST's "narrowing is breaking" default; GraphQL's null-to-non-null on **output** is a safe tightening because it removes a case the client already had to handle.) |
| Field nullability loosened: non-null to nullable | Breaking | Clients that assumed the field always resolves to a value (common in generated non-null typed bindings) now must handle null; non-null-assuming code paths break. |
| Argument nullability tightened: optional to required | Breaking | Same rule as REST's "new required field": existing queries omitting the argument now fail. |
| Argument nullability loosened: required to optional | Non-breaking | Strictly loosens a constraint. |
| Type renamed, or field renamed | Breaking | Equivalent to remove+add, same as REST. **Correct non-breaking path**: add the new name as an additional field/type and mark the old one `@deprecated(reason: "Use newField instead")` rather than renaming in place; remove the deprecated element only after a communicated sunset window. |
| Enum value added | Breaking for strict/exhaustive consumers (generated enums with exhaustive `switch`, or clients that reject unrecognized values); non-breaking for consumers that explicitly handle an "unknown" case | Same nuance as the REST enum-addition case in §3: this is a property of consumer strictness, not the schema alone. GraphQL's introspection makes the new value immediately visible to all clients, but visibility isn't the same as safe handling. |
| Enum value removed | Breaking | Any consumer whose logic depends on that value (mapping tables, exhaustive matches) has a gap. |
| Type removed from a `union` or interface no longer implemented by a type | Breaking | Fragments (`... on RemovedType`) targeting it fail validation. |
| New type added to a `union`, or new interface implementation added | Non-breaking at the protocol level, but a soft break for consumers with exhaustive fragment-per-type handling (a new type case they don't have a fragment for resolves with only the interface/union's common fields) | Flag as Medium, not Critical: nothing fails outright, but exhaustive client-side handling silently misses the new case until updated. |
| Field/argument marked `@deprecated` | Non-breaking: this is the correct, intended mechanism for signaling upcoming removal | This is the GraphQL-native equivalent of a REST `Deprecation`/`Sunset` header: keep the field functional, signal deprecation via the directive (with a `reason` pointing to the replacement), and remove only after a communicated window; never skip straight to removal. |
| A field that returns non-null starts throwing/erroring for previously-valid inputs | Breaking | Under GraphQL's null-propagation rules, an error on a non-null field nulls out the nearest nullable parent, silently deleting sibling data from the response the client didn't expect to lose. |

**On HTTP status codes for GraphQL**: a GraphQL server conventionally
returns `200 OK` even when the response contains an `errors` array (partial
or total failure): this is expected GraphQL-over-HTTP behavior per the
GraphQL spec's execution model, not a REST status-code violation. Do not
flag it using the §2 status-code table. What *is* still worth checking:
whether the `errors` array entries carry a stable, machine-readable
`extensions.code` (or equivalent) for programmatic branching: the GraphQL
analogue of REST's "stable machine-readable error code" requirement in §7.

## 5. gRPC / Protocol Buffers-Specific Breaking-Change Rules

Protobuf's wire format is keyed by **field number**, not field name; this
inverts several intuitions from REST/JSON. Do not apply §1/§2 (HTTP
verb/status semantics) to gRPC application-level outcomes; gRPC uses its own
status-code space (`OK`, `CANCELLED`, `INVALID_ARGUMENT`, `NOT_FOUND`,
`ALREADY_EXISTS`, `PERMISSION_DENIED`, `UNAUTHENTICATED`,
`FAILED_PRECONDITION`, `ABORTED`, `RESOURCE_EXHAUSTED`, `UNIMPLEMENTED`,
`INTERNAL`, `UNAVAILABLE`, `DEADLINE_EXCEEDED`, etc.) which maps onto HTTP/2
status only incidentally, not 1:1 with REST's `4xx`/`5xx` semantics. (An
exception: if the service is exposed *through* a REST/JSON transcoding layer
such as grpc-gateway, that generated REST facade is reviewed against §1–§3
like any other REST surface; the proto service definition itself is
reviewed against this section.)

| Change | Classification | Why |
|---|---|---|
| Field number reused for a different field after the original was removed | **Critical: always, regardless of consumer population** | The wire format identifies fields by number only. A reused number causes old-serialized bytes to be silently deserialized under the *new* field's type/semantics: silent data corruption, not a clean failure. This is the one gRPC change that should never be downgraded on confidence grounds; the mechanism is deterministic, not consumer-dependent. |
| Field removed, with its number and name added to `reserved` | Non-breaking at the wire level (forward/backward compatible); may still break generated-code call sites that referenced the field | Proto3's wire format tolerates unknown/absent fields. Always add the retired number (and name, for proto reflection/JSON users) to a `reserved` block so it can never be reused per the row above. |
| Field removed WITHOUT reserving its number | Breaking (latent) | Nothing fails today, but this leaves the number free to be accidentally reused later, deferring the Critical case above rather than avoiding it. Flag this even though no consumer is broken yet. |
| New field added with a new, previously-unused field number | Non-breaking | Old clients/servers ignore unrecognized fields on the wire (proto3 forward compatibility by design). |
| Field number changed for an existing field (same name, new number) | Breaking | Wire format keys on the number; this is equivalent to removing the old field and adding an unrelated new one under the old name. |
| Field renamed, number unchanged | Non-breaking for wire/binary compatibility; breaking for generated source code (every language binding regenerates the accessor under the new name) and for JSON/reflection-based consumers keyed on field name | State explicitly which compatibility axis is being assessed: "wire-compatible" and "source-compatible" are different claims. |
| Field type changed to a wire-incompatible type (e.g., `int32` to `string`) | Breaking | Wire encoding differs by type category; old bytes misparse under the new type. |
| Field type changed to a wire-compatible type within the same encoding family (e.g., `int32` to `int64`, `int32` to `uint32` are wire-compatible per protobuf's documented compatible-type table) | Non-breaking at the wire level, but re-verify against the specific compatible-pairs list; not all same-category changes are safe | Protobuf documents a specific set of wire-compatible type substitutions; treat any pair not explicitly on that list as breaking by default. |
| Singular field changed to `repeated`, or vice versa | Breaking | Wire encoding and generated accessor shape both change incompatibly. |
| Required field removed (proto2) | Breaking | Old servers/clients still enforce presence; a message missing it fails validation on the old side. (Proto3 has no `required` keyword; this row is proto2-specific; proto3 API designers should treat all fields as optional-by-default from the start.) |
| Enum value added | Non-breaking for proto3 consumers following the spec (unrecognized enum values round-trip as their raw integer, not a parse failure); may still break older generated code in languages/runtimes that treat enums as closed at the type-system level | Verify the target language's generated-code behavior for unrecognized enum values before treating this as automatically safe. |
| Enum value number reused after removal | **Critical**, same mechanism and same severity floor as field-number reuse | Silent reinterpretation of old data under new semantics; always `reserved` retired enum numbers too. |
| RPC method's request or response message type changed to a different/incompatible message | Breaking | Equivalent to changing a function signature for every client stub; regenerate and redeploy required in lockstep. |
| New RPC method added to a service | Non-breaking | Purely additive to the service surface. |
| RPC method removed | Breaking | Existing stubs calling it fail at call time (`UNIMPLEMENTED` from a server that no longer serves it, or a compile-time break if regenerated). |

**The one rule to over-communicate to teams using protobuf**: never reuse a
field or enum number, ever, even long after the field appears unused;
always mark retired numbers `reserved`. This is the gRPC/protobuf analogue
of REST's "don't repurpose a URL for a different resource" and GraphQL's
"don't remove without deprecating": the specific failure mode is just
more severe (silent corruption instead of a clean 404/validation error)
because the wire format has no field-name safety net.

## 6. Versioning Strategy Comparison

| Strategy | Mechanism | Pros | Cons | Commonly cited examples |
|---|---|---|---|---|
| **URI versioning** | Version embedded in the path, e.g. `/v1/orders`, `/v2/orders`. | Highly visible and discoverable; trivial to route (reverse proxy/gateway can dispatch on path prefix alone); easy to test/curl/bookmark a specific version; no special client tooling required. | Technically conflates "the resource" with "the version of its representation" (a purist REST/HATEOAS objection: the same logical resource now has multiple URIs); tends to encourage whole-API version bumps even when only one endpoint changed; can lead to large amounts of duplicated routing/handler code across versions if not carefully layered. | Widely used pattern across public APIs generally (e.g., `/v1/`, `/v2/` path prefixes are the most common public convention observed across the industry). |
| **Header versioning** | A custom request header carries the version, e.g. `X-API-Version: 2026-07-01` or `Stripe-Version: 2024-06-20`, with the URI staying stable. | Keeps URIs stable/canonical per resource; allows very granular (even date-based) versioning without proliferating routes; plays well with an API that wants to version behavior changes independently of URI structure. | Less discoverable/visible (can't tell the version from the URL alone); requires every client to remember to set the header, and easy to forget in ad hoc testing (curl, browser); requires server-side logic to branch on header value per request. | Commonly cited industry pattern: Stripe's public API versioning uses a date-stamped version string sent via a header (or account default), letting the account pin a specific version snapshot indefinitely until it explicitly upgrades, described here as a widely-referenced public pattern, not reverse-engineered internals. |
| **Media-type (content-negotiation) versioning** | Version encoded in the `Accept`/`Content-Type` header's media type, e.g. `Accept: application/vnd.myapi.v2+json`. | Most "correct" per REST/HTTP content-negotiation theory: the version is a property of the representation format, which is exactly what `Accept` exists for; allows per-request negotiation and graceful fallback. | Least ergonomic for typical API consumers: awkward to test manually, poorly supported by simple HTTP tooling/browsers, and most real-world API consumers find it confusing compared to a path segment or simple header. | Referenced in REST architectural literature and some hypermedia-oriented APIs as the theoretically purest approach; less commonly adopted by mainstream public APIs than URI or header versioning in practice. |
| **No explicit versioning, additive-only contract** | No version identifier at all; the API commits to never making breaking changes, only additive ones, forever. | Simplest for consumers: nothing to track or negotiate. | Extremely constraining on the API's own evolution; any genuine breaking need (security fix requiring a field removal, correcting a modeling mistake) has no clean mechanism and forces awkward workarounds (new field alongside a "soft-deprecated" old one, forever). | Commonly cited pattern for GitHub's REST API's approach to backward compatibility on its default surface: treating "no breaking changes without a major version" as the default contract, while offering opt-in preview/versioned behavior for specific changes, described here as a widely-referenced public pattern, not proprietary detail. |

**Deprecation/sunset practice, regardless of versioning mechanism chosen**:
publish a concrete sunset date once a version/field is deprecated; signal
deprecation machine-readably (a `Deprecation` and/or `Sunset` response
header, or an equivalent documented field) so automated tooling, not just
humans reading a changelog, can detect and react to it; keep the deprecated
version fully functional through the communicated window rather than
degrading it early; and give consumers a clear migration path (a mapping
from old to new shape) rather than just an announcement that it's going
away.

**GraphQL and gRPC versioning norm differs from all four rows above**: both
ecosystems generally favor a **single continuously-evolving schema/`.proto`
package** over parallel versioned surfaces (no `/v1/`, `/v2/` equivalent by
convention). GraphQL evolves the schema additively and retires fields via
`@deprecated` rather than standing up a `v2` schema; gRPC/protobuf evolves
messages additively (new fields, new numbers) and versions at the *package*
level (e.g., `myapi.v1`, `myapi.v2` as distinct proto packages/services)
only when a genuinely incompatible redesign is needed, not for routine
field-level changes. If a GraphQL or gRPC surface under review has
introduced a parallel-version scheme, treat that as a deliberate,
heavier-weight decision worth a design comment, not the default expectation
these rows describe for REST.

## 7. Webhook / Callback Contract Stability

Webhooks invert the normal request/response direction: the *provider* calls
the *consumer's* endpoint, which changes which compatibility rules apply and
makes some REST/GraphQL/gRPC compatibility assumptions (§1–§6) not directly
applicable. Review a webhook contract as its own category, not as a regular
response payload:

| Concern | Why it's distinct from request/response APIs | What to check |
|---|---|---|
| Payload shape versioning | The consumer cannot "call an older version" the way a REST/GraphQL client can keep hitting `/v1/`; the provider pushes whatever shape it currently sends, to every registered endpoint, on every event. A breaking payload change instantly affects every subscriber that hasn't updated, with no opt-out. | Is the event payload shape versioned independently (an `apiVersion`/`schemaVersion` field in the payload, or a per-endpoint-configurable webhook API version, e.g. as Stripe's webhook versioning does) so existing subscribers keep receiving the shape they integrated against until they explicitly opt in to a new one? |
| Delivery guarantees | Unlike a synchronous response, a webhook call can fail, time out, or be retried by the provider itself; the consumer's endpoint must tolerate at-least-once (usually) delivery. | Does the contract document delivery semantics (at-least-once vs. exactly-once; most providers are at-least-once), retry backoff schedule, and a maximum retry window/dead-letter behavior? Does every event carry a stable idempotency identifier (event ID) so the consumer can de-duplicate retried deliveries? |
| Ordering guarantees | Retries and multi-worker delivery can reorder events relative to when they occurred. | Does the contract state whether event order is guaranteed at all (most providers explicitly do **not** guarantee order across events), and if the consumer's logic assumes order, is that a latent bug in the consumer, not a compatibility issue in the contract? |
| Signature/authentication contract | The consumer must verify the call actually originated from the provider (no ambient auth like a client-presented token; the provider is the caller). | Is there a documented signing scheme (HMAC signature header, timestamp to prevent replay) and is any change to the signing algorithm/header/secret-rotation process treated as a breaking change requiring a migration window, exactly like a request/response auth-contract change? |
| Endpoint-side response contract | The consumer's response to the webhook call (status code, timeout) determines whether the provider considers delivery successful and retries. | Does the contract specify which status codes the consumer must return to acknowledge receipt (typically `2xx`) versus what triggers a retry, and a maximum acceptable response time before the provider treats the call as failed? |

**Classify webhook payload changes using the same additive/breaking logic as
§3 (field removed/renamed/retyped is breaking, new optional field is not)**:
the wire shape rules don't change; what changes is the *delivery model*
around that shape (push vs. pull, no client-selectable version by default,
retry/dedup/ordering concerns with no REST/GraphQL/gRPC equivalent).

## 8. OpenAPI / JSON-Schema Spec-Drift Detection

Everything in §1–§7 assumes the *documented* contract (OpenAPI spec, GraphQL
schema, `.proto` file) is diffed old-version-vs-new-version. That catches
"did the contract change," but not a distinct and equally common failure:
**the published spec and the running implementation have silently diverged**
: the code does something the spec never described (or vice versa) even
though the spec itself was never "changed" in the diff sense, because it was
simply never updated to match a code change (or the code was changed without
regenerating/updating the spec).

Treat spec-drift detection as its own concrete, checkable review step,
distinct from breaking-change classification:

- **Undocumented fields**: does the actual response include fields absent
  from the published schema? (Harmless for lenient consumers, but a strict
  `additionalProperties: false` OpenAPI consumer, or a codegen tool run
  against the spec, will never see them, meaning any client relying on the
  spec as ground truth cannot use a field that demonstrably exists.)
- **Undocumented status codes**: does the implementation return a status
  code not listed in the spec's `responses` object for that operation (e.g.,
  the code returns `409` on a conflict but the spec only documents
  `200`/`400`/`404`)? A spec-generated client/mock server will not know how
  to handle it.
- **Type/nullability mismatch**: does the spec claim a field is
  `required`/non-nullable while the implementation actually omits or nulls it
  under some code path (or the reverse: spec says optional, code always
  sends it)? This is the single most common form of drift and defeats
  spec-driven contract testing silently, because the spec still "diffs
  clean" version-over-version even though it no longer describes reality.
- **Enum drift**: does the implementation emit an enum value not present in
  the spec's `enum` list (a value added in code without updating the spec),
  functionally identical in impact to the "enum value added" row in §3, but
  invisible to a spec-vs-spec diff because only one side (the code) actually
  changed.
- **Example/mock drift**: are the spec's documented examples/mock responses
  still shaped like what the implementation actually returns, or have they
  gone stale relative to real responses (a common source of integration bugs
  for consumers who build against examples rather than the schema)?

**How to check it concretely**: run (or ask whether CI runs) a contract-test
pass that replays real or recorded request/response pairs against the
published OpenAPI/JSON Schema and fails on any mismatch: this is different
from, and a necessary complement to, diffing the spec file against its own
prior version (§3's breaking-change table only catches changes *to* the
spec; it cannot catch the spec and the code disagreeing when neither was
formally "changed" in a way that shows up in a spec diff). Flag the absence
of any such drift check as a structural gap on any surface that publishes a
formal spec, the same way §1's "Protocol coverage" flags the absence of a
versioning mechanism.

## 9. Sources

- Fielding, R. *Architectural Styles and the Design of Network-based
  Software Architectures* (REST dissertation, Chapter 5):
  https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm
- Microsoft REST API Guidelines:
  https://github.com/microsoft/api-guidelines
- Google API Improvement Proposals (AIP): https://google.aip.dev/
- JSON:API specification: https://jsonapi.org/
- RFC 9110, *HTTP Semantics* (obsoletes RFC 7231):
  https://www.rfc-editor.org/rfc/rfc9110
- RFC 7231, *HTTP/1.1: Semantics and Content* (historical reference, largely
  superseded by RFC 9110): https://www.rfc-editor.org/rfc/rfc7231
- RFC 5789, *PATCH Method for HTTP*:
  https://www.rfc-editor.org/rfc/rfc5789
- Stripe API versioning documentation (commonly cited industry example of
  date-based header/account-pinned versioning): https://docs.stripe.com/api/versioning
- GitHub REST API versioning and breaking-changes policy (commonly cited
  industry example of an additive-by-default public API compatibility
  policy): https://docs.github.com/en/rest/overview/api-versions
- GraphQL specification, *Validation* and *Execution* sections (query
  validation against the live schema, null-propagation on non-null field
  errors, the `errors` array shape): https://spec.graphql.org/
- GraphQL `@deprecated` directive (schema-native deprecation mechanism):
  https://spec.graphql.org/draft/#sec--deprecated
- Apollo GraphQL, *Schema Checks / Breaking Change Detection* (commonly
  cited industry practice for diffing GraphQL schemas in CI):
  https://www.apollographql.com/docs/graphos/platform/schema-management/checks
- Protocol Buffers Language Guide, *Updating a Message Type* (field-number
  semantics, wire-compatible type substitutions, `reserved` fields/enum
  values): https://protobuf.dev/programming-guides/proto3/#updating
- gRPC status codes reference (the gRPC-native status-code space, distinct
  from HTTP status codes): https://grpc.io/docs/guides/status-codes/
- RFC 9110 §15, *Status Codes* (covers the `3xx`/`5xx` codes added in §2 of
  this document, including `301`/`302`/`304`/`405`/`410`/`502`/`504`):
  https://www.rfc-editor.org/rfc/rfc9110#section-15
- Stripe webhooks documentation (commonly cited industry example of
  independently versioned webhook payloads, signature verification, and
  at-least-once delivery with retries): https://docs.stripe.com/webhooks
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
