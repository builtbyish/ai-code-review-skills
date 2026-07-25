# Observability Review: Supporting Methodology

This reference expands on `SKILL.md` with the underlying standards this
skill is synthesized from. Unlike the vendor-reverse-engineering docs
elsewhere in this library, the material below is drawn directly from public
standards and a widely cited book, so it is cited as primary source without
"unverified/reverse-engineered" caveats.

## 1. OpenTelemetry Semantic Conventions

OpenTelemetry (OTel) defines vendor-neutral naming and attribute
conventions for spans, metrics, and log records so that instrumentation is
portable across backends (Jaeger, Prometheus, Datadog, Honeycomb, etc.).
(https://opentelemetry.io/docs/specs/semconv/)

### HTTP conventions (client and server spans)

Client and server spans do **not** share an identical attribute set;
treat them separately:

- Span name: `{method} {route}` (e.g. `GET /users/{id}`), using the route
  template, not the raw path with interpolated IDs. This keeps span names
  low-cardinality and groupable.
- **Client spans** (outbound HTTP calls): stable, required attributes:
  `http.request.method`, `server.address`, `server.port`, and **`url.full`**
  (the complete URL, not just the path). Conditionally required:
  `http.response.status_code` (if a response was received), `error.type`
  (if the request failed; see the cross-cutting `error.type` note below).
- **Server spans**: stable, required attributes: `http.request.method`,
  `url.path` (the path component only; the client's `url.full` is
  intentionally split into `url.path`/`url.scheme` on the server side, and
  the two are not interchangeable), `url.scheme`. Conditionally required:
  `http.response.status_code`, `error.type`, and `http.route` (the matched
  route template) whenever the framework exposes one. Recommended:
  `user_agent.original`, `client.address`.
- Server spans should capture `http.route` (the matched route template)
  separately from `url.path` (the literal requested path), precisely so
  metrics/traces can be grouped by route without an explosion of unique
  path values.
- **Cross-cutting `error.type` attribute**: stable across HTTP, database,
  messaging, and RPC spans alike. Set span status to `Error` and populate
  `error.type` with a low-cardinality error classification (e.g. `timeout`,
  an exception's canonical class name, or an HTTP status like `500`)
  whenever an operation fails. This is a distinct, general-purpose
  attribute, not folded into `http.response.status_code`/`db.response.status_code`;
  treat its absence on a failed span as its own (Low/Medium) finding,
  independent of whatever domain-specific status attribute is also present.
- Attribute names above are current as of semconv v1.43.0; confidence is
  high for that version. OTel semconv continues to move, so reconfirm
  against whatever version your SDK pins before citing this as
  authoritative in a dispute.

### Database conventions

- Span name convention: `{db.operation.name} {target}` (e.g. `SELECT
  users`), where `target` is the collection/table name, emitted as its own
  attribute, `db.collection.name` (stable; conditionally required, and
  distinct from the span-name string itself; look for this attribute
  directly in code, not just in the span-naming convention).
- **Current stable attributes** (semconv package at v1.43.0; confidence
  high for the names below at that version, though the exact release where
  DB conventions first stabilized is unconfirmed; verify against your
  SDK's changelog if it matters for a dispute): `db.system.name` (e.g.
  `postgresql`, `mysql`, `mongodb`), `db.namespace` (database/schema name),
  `db.collection.name` (table/container name), `db.operation.name` (e.g.
  `SELECT`, `INSERT`), `db.query.text` (the query text; **flagged for
  redaction of literal parameter values**, since raw query text can itself
  carry PII or secrets if parameters are inlined rather than bound),
  `db.query.summary` (a low-cardinality summary, capped at 255 chars,
  suitable for span naming when full text is redacted),
  `db.response.status_code`, and the cross-cutting `error.type` attribute
  (see the HTTP section above; it applies identically here on a failed DB
  operation).
- **Still in development, not yet stable**: don't cite these as settled:
  `db.query.parameter.<key>` (per-parameter key/value capture) and
  `db.response.returned_rows`.
- **Legacy/deprecated attribute names still seen in older instrumentation
  and dashboards**: `db.system`, `db.name`, `db.operation`, `db.statement`.
  Treat these as functionally equivalent to their current counterparts
  above when reviewing existing code; don't flag their mere presence as a
  bug, but recommend migrating to the current names in new/modified
  instrumentation, and flag a codebase mixing both naming generations as an
  observability-consistency issue (dashboards/queries built against one
  naming generation silently miss data tagged with the other).
- A DB call should be its own child span nested under the request span it
  serves, so that a slow request can be attributed to a specific query
  rather than "somewhere in the handler."
- OTel semantic conventions are versioned and do change; if the codebase's
  installed OTel SDK/instrumentation version postdates this reference,
  prefer that version's actual attribute names over this table; see
  "When to Abstain or Defer" in `SKILL.md` §4.

### Messaging conventions

Unlike HTTP and database conventions above, the messaging
semantic-conventions specification as a whole is still marked
**Development status, not Stable**. Treat everything below as the current
best-known names, not settled conventions, and expect further churn before
GA:

- Attributes: `messaging.system` (e.g. `kafka`, `rabbitmq`, `sqs`),
  `messaging.destination.name` (queue/topic name), and, for the
  operation being performed, `messaging.operation.name` (a
  system-specific verb, e.g. `send`) paired with `messaging.operation.type`
  (a normalized category: `publish`, `create`, `receive`, `process`,
  `settle`). Older instrumentation uses a single `messaging.operation`
  attribute with values like `publish`/`receive`/`process` directly;
  treat that as the legacy equivalent, not a bug, but recommend the
  current two-attribute form for new instrumentation, with the caveat
  above that "current" here still means "development-status," not stable.
  `error.type` (the same cross-cutting stable attribute noted under HTTP)
  applies here too on a failed publish/consume/process operation.
- OTel instrumentation libraries expose an `OTEL_SEMCONV_STABILITY_OPT_IN`
  environment variable (and a `messaging/dup` dual-emission mode) precisely
  because this area is still in flux; a codebase found still emitting the
  legacy single `messaging.operation` attribute may simply not have opted
  in yet, which is a legitimate, unremarkable state, not a bug to flag.
- Because messaging introduces an async boundary, OTel's context
  propagation guidance is specifically relevant here: the trace context
  (trace ID, span ID) must be serialized into the message (commonly as
  message headers/attributes) at publish time and deserialized at consume
  time, or the trace breaks at the queue boundary and the consumer's
  processing span becomes a disconnected, un-correlatable trace.

### RPC conventions (gRPC and similar)

`SKILL.md` names outbound gRPC calls as an in-scope cross-boundary call
type in multiple places (§3 workflow, review prompts), so this reference
covers it. Confidence: medium-high.

- `rpc.system.name` (Release Candidate status, not yet Stable) identifies
  the RPC system (e.g. `grpc`); `rpc.method` and `rpc.response.status_code`
  are also Release Candidate. Only `error.type` and the `server.address`/
  `server.port` pair are Stable in this family today.
- gRPC itself, and Apache Dubbo, are at Release Candidate maturity; Connect
  RPC and JSON-RPC conventions are still Development status. Do not assert
  these names as final; flag them as "current best-known, pre-stable" if
  cited in a finding, same treatment as the messaging attributes above.
- The same async/cross-process propagation principle applies: an RPC call
  should carry trace context via the transport's metadata/headers
  (gRPC metadata), and should be its own child span closed on every exit
  path, same as HTTP/DB spans.

### Sampling strategy: head-based vs. tail-based

Distributed tracing's cost (storage, ingestion, backend query load) scales
with trace volume, so a review that only checks "is there a span" without
ever asking "at what sample rate" is incomplete at any real scale:

- **Head-based sampling**: the decision to keep or drop a trace is made at
  the start (e.g. a probabilistic 1-in-N or a fixed percentage), before the
  trace's outcome (error, high latency) is known. Cheap and simple to
  reason about, but structurally likely to under-sample the rare, expensive
  traces (errors, tail-latency outliers) an incident investigation actually
  needs, unless the rate is set high enough to be costly everywhere.
- **Tail-based sampling**: the decision is deferred until the full trace
  has been assembled (buffered at a collector), so it can keep 100% of
  error traces and slow traces while still dropping most uninteresting
  fast/successful ones. More expensive to run (requires buffering and
  cross-span coordination at the collector) but far better trace quality
  for exactly the cases worth debugging.
- **What to check for in a diff**: if new spans are being added to a
  high-volume path (a hot request handler, a per-message queue consumer),
  ask whether a sampling policy is mentioned or configured anywhere nearby,
  not to demand a specific strategy, but because "trace everything at
  100%, unsampled, forever" on a high-QPS path is itself a cost finding,
  same category as an unbounded-cardinality metric label. As with alert
  wiring, actual sampling configuration usually lives in collector/infra
  config outside the diff; say so explicitly rather than asserting a rate
  exists or doesn't (see "When to Abstain or Defer," `SKILL.md` §4).

### General propagation principle

OTel's context propagation API is the standard mechanism for carrying trace
context across in-process async boundaries (callbacks, thread pools) and
cross-process boundaries (HTTP headers via `traceparent`/`tracestate`,
message headers). Any code that manually threads a request/correlation ID
through function arguments instead of via propagated context is not wrong,
but should be checked for consistency; a mix of both approaches in the
same codebase is a common source of dropped correlation.

## 2. OWASP Logging Cheat Sheet: Key Points

(https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

### What must never be logged

OWASP's guidance explicitly calls out data categories that should never
appear in logs, or must be masked/truncated/hashed if logging them is
unavoidable for a specific, justified operational reason:

- Passwords, cryptographic keys, and session identifiers/tokens in full.
- Access tokens, API keys, and other bearer credentials.
- Personally identifiable information (PII): full names combined with
  identifiers, government ID numbers, financial account/card numbers,
  health information, and (under GDPR/CCPA specifically) raw client IP
  addresses, where local privacy law applies.
- Sensitive request/response data such as full `Authorization`/`Cookie`
  headers, and payloads containing the above.
- Database connection strings and other infrastructure credentials.

This list is the same canonical sensitive-data list `SKILL.md` §2 defines
mechanically for review purposes; this section is the source-standard
citation for it, not a separate/competing list.

Where partial logging is operationally necessary (e.g., to identify which
account a payment failure affected), OWASP recommends masking (e.g. last 4
digits only) or one-way hashing rather than logging the raw value.

### Log injection prevention

Because logs are frequently rendered/parsed by downstream tools (log
viewers, SIEM ingestion, alerting rules), unsanitized user input written
into a log entry can:

- **Forge log entries**: a value containing an embedded newline can make
  attacker-controlled text appear as if it were a separate, legitimate log
  line (e.g. faking a subsequent "authentication successful" entry).
- **Break structured-log parsing**: an unescaped quote or control
  character inside a value can corrupt the surrounding JSON/structured
  format, causing log ingestion to silently drop or misparse the entry.
- **Inject into log-viewer rendering**: if a log-viewing UI renders log
  content unsafely (e.g. as HTML), a value containing script/markup can
  execute in the context of whoever views the logs (a stored-XSS-like risk
  scoped to the logging pipeline).

OWASP's recommended mitigation is to **encode or strip CR/LF and other
control characters from any value before it is written into a log line**,
and to prefer structured logging (values passed as distinct fields to a
logging API, not concatenated into the message string) since most
structured-logging libraries already perform this encoding for field
values automatically; one more reason structured logging is treated as a
default best practice throughout this skill, not just a style preference.

### Log level definitions (OWASP-aligned, consistent with common practice)

| Level | Meaning | Typical audience/use |
|---|---|---|
| `DEBUG`/`TRACE` | Fine-grained diagnostic detail, useful only during active development/troubleshooting. | Developers; normally disabled/filtered in production. |
| `INFO` | Routine, expected application events (request received, job started/completed, state transition). | Operators reviewing normal activity; used for audit trails of expected behavior. |
| `WARN` | An unexpected but recoverable/handled condition: something worth noticing but not yet an active failure. | On-call/operators scanning for early signs of trouble. |
| `ERROR` | A failure that affected the current operation (request failed, job failed) but did not bring down the whole system. | On-call engineers; often the primary signal for incident detection. |
| `FATAL`/`CRITICAL` | A failure severe enough to affect the whole process/system, often immediately preceding a crash or requiring immediate intervention. | Pages/alerts; highest urgency. |

**Disambiguating rule for the WARN/ERROR boundary**: the table above
still leaves the single most-argued case unresolved: an operation that
fails once but will be retried automatically. Without a concrete rule,
two engineers can genuinely disagree here, so apply this test: log at
`WARN` (or `INFO`) for each individual attempt while the operation *might
still succeed* (retries remain and the failure mode is known-transient,
e.g. a connection timeout with 2 of 3 retries left); log at `ERROR` only
once the operation has **definitively failed from the caller's
perspective**: retries exhausted, a non-retryable error, or a user-facing
result that will actually be returned as failed. A single retry attempt
logged at `ERROR` on every attempt (rather than only on final exhaustion)
is a level-discipline finding (alert-fatigue risk), not a style nit.

### Log volume and cost: a tradeoff this skill's own recommendations create

This skill (and this section in particular) recommends structured logging,
correlation IDs threaded through every hop, and per-request-level detail
as defaults. None of that is free at scale: structured fields add bytes
per line over a bare string, correlation IDs mean every log line in a
high-traffic path now carries additional cardinality-bearing content, and
"log every hop" on a fan-out request multiplies line count by the fan-out
factor. Ingestion and storage cost in most log backends scales with volume,
not just with whether logging exists. When recommending "add structured
logging/correlation IDs here," pair it with the same discipline already
applied to metrics cardinality (§ Metrics pass, `SKILL.md` §3.4): prefer
`WARN`/`ERROR`-and-above verbosity by default on hot paths, reserve
per-line full-context `DEBUG`/`INFO` detail for lower-volume or
sampled/gated paths, and treat "this recommendation, applied everywhere,
would meaningfully increase log-ingestion spend" as worth a one-line caveat
in the review rather than an unqualified "always add this."

### Additional OWASP logging requirements (ASVS-aligned)

- Log security-relevant events specifically: authentication
  success/failure, authorization failures, input validation failures,
  session lifecycle events (creation, expiration, invalidation), and
  administrative/privileged actions; these have both operational and
  security-audit value.
- Include enough context per log entry to support forensic reconstruction:
  timestamp (with timezone/UTC), source (service/host), event type,
  outcome, and identity of the actor where available (without over-logging
  PII beyond what's needed for that purpose).
- Protect log integrity and access: logs should be treated as a sensitive
  asset with restricted access, since they can carry sensitive operational
  detail even when scrubbed of PII/secrets.

## 3. Google SRE Book Concepts

(https://sre.google/sre-book/table-of-contents/)

### SLIs and SLOs

- **SLI (Service Level Indicator)**: a direct measurement of some aspect
  of the service's behavior, typically expressed as a ratio (good
  events / total events), e.g. the proportion of requests served under
  300ms, or the proportion of requests that returned a non-5xx status.
- **SLO (Service Level Objective)**: a target value or range for an SLI
  over a defined window, e.g. "99.9% of requests succeed over a rolling
  28-day window." SLOs are the basis for deciding when a system is healthy
  enough vs. when engineering effort should shift toward reliability.
- Instrumentation review should ask whether the metrics needed to compute
  a stated or implied SLI actually exist in the code (e.g. if a team's SLO
  is about request latency, is request duration actually measured and
  emitted as a histogram, not just logged as free text?).

### The Four Golden Signals

The SRE book's four golden signals are the recommended minimum set of
metrics for any user-facing system:

1. **Latency**: the time it takes to service a request. Crucially, the
   book emphasizes distinguishing the latency of *successful* requests from
   the latency of *failed* requests: a fast error response can otherwise
   mask a real latency regression in successful traffic.
2. **Traffic**: a measure of demand on the system (requests/sec, messages
   consumed/sec, concurrent sessions).
3. **Errors**: the rate of requests that fail, whether explicitly (5xx,
   exceptions) or implicitly (200 response with wrong content, policy
   violations).
4. **Saturation**: how "full" the service is relative to its resource
   constraints (CPU, memory, I/O, queue depth, connection pool
   utilization), often the leading indicator before latency/errors
   degrade.

When reviewing metrics instrumentation, check coverage against these four
categories specifically, not just "does *something* get measured."

### Symptom-based vs. cause-based alerting

The SRE book's alerting philosophy, paraphrased for this skill's use:

- **Alert on symptoms, not causes.** Page a human when users are actually
  affected (elevated user-facing error rate, SLO burn rate, latency
  breach), not on every internal event that *might* precede a problem
  (a single retry, one cache miss, one slow query). Cause-level signals
  are valuable for **diagnosis** once a symptom-based alert has fired, but
  are typically the wrong trigger for paging on their own; they produce
  alert fatigue and desensitize on-call responders.
- **Multi-window, multi-burn-rate alerting**: the book's guidance for
  detecting real SLO threats quickly without over-alerting on brief blips:
  combine a short window (fast detection of a fast, severe burn) with a
  longer window (catches slow, sustained burn that a short window would
  miss) before paging.
- **A concrete, checkable threshold, so "alerting-worthiness" isn't left to
  unaided judgment**: the SRE book's commonly cited reference
  implementation pages when a signal is burning error budget fast enough to
  exhaust a 30-day budget in a bounded number of hours, e.g. a 1-hour
  window catching a ~14.4x burn rate (would exhaust a 30-day budget in
  ~2 days) paired with a 6-hour window at a lower multiplier for slower
  burns. When reviewing whether a failure mode's signal is "alert-worthy,"
  use this shape of test rather than a vague feel: could this signal, at
  its current rate, burn a meaningful fraction of a 30-day error budget
  within hours-to-a-few-days if left unaddressed? If yes and there's no
  metric/log pattern that could feed such a check, that's the alerting
  gap, not "this seems important."
- This skill applies the philosophy at the code-review level by asking, for
  every new failure mode: "is the metric/log this failure produces
  something that could reasonably feed a symptom-based (user-facing)
  alert, or is it purely an internal cause-level detail that belongs in
  diagnostic tooling instead?" Both are legitimate, but a genuinely
  user-impacting failure mode with only cause-level signals (and no
  symptom-level metric) is a real alerting gap.

## 4. Anti-Pattern → Fix Table by Language/Framework

| Language/Framework | Anti-pattern | Fix (structured-logging idiom) |
|---|---|---|
| Node.js (generic) | `console.log("user " + id + " failed login")` | Use a structured logger (`pino`, `winston`): `logger.warn({ userId: id, event: "login_failed" }, "login failed")` |
| Node.js/Express | Logging `req.headers`/`req.body` wholesale in request-logging middleware | Use a request-logging middleware (e.g. `pino-http`) configured with an explicit redaction list for `authorization`, `cookie`, `set-cookie`, and known sensitive body fields |
| Python (stdlib `logging`) | `logging.error("payment failed: %s" % str(exc))` with no extra context | `logger.error("payment_failed", extra={"order_id": order.id, "provider": provider}, exc_info=True)`: use `extra`/structured adapters and pass `exc_info` to preserve the stack trace |
| Python/Flask/Django | Bare `except Exception: pass` in a view/handler | Catch specific exceptions, log with `logger.exception(...)` (captures traceback automatically), and re-raise or return a proper error response |
| Java (Log4j2/Logback via SLF4J) | `logger.info("User " + user.getEmail() + " logged in")` | Use SLF4J parameterized logging: `logger.info("User {} logged in", user.getId())`: avoids string concatenation cost and keeps values as structured parameters; avoid logging `getEmail()`/PII fields directly |
| Java (Spring) | No MDC (Mapped Diagnostic Context) correlation ID set per request | Populate MDC with a request/trace ID in a servlet filter/interceptor at request entry so every subsequent log line in that thread automatically includes it |
| Go (`log`/`fmt`) | `fmt.Printf("request failed: %v\n", err)` | Use a structured logger (`slog`, `zap`, `zerolog`): `slog.Error("request_failed", "error", err, "request_id", reqID)` |
| Go (context propagation) | Trace/request ID passed as a separate function parameter through many layers, inconsistently | Store the ID in `context.Context` (`context.WithValue`) at the entry point and retrieve it via context in logging/tracing calls throughout the call chain |
| Any language | Span created (`tracer.start_span(...)`) with no corresponding `end()`/`finish()` on an error/early-return path | Use the language's structured scoping construct to guarantee closure: `with tracer.start_as_current_span(...)` (Python), `try/finally` (Java/Go `defer span.End()`), `using` (C#) |
| Any language | Logging a full exception object/stack trace at `info` level for expected/handled conditions (e.g. validation failure) | Log expected/handled conditions at `warn` or `info` with a short structured message; reserve full stack-trace-at-`error` for genuinely unexpected failures |

## 5. Sources

- OpenTelemetry: Semantic Conventions (v1.43.0): https://opentelemetry.io/docs/specs/semconv/
- OpenTelemetry: HTTP spans: https://opentelemetry.io/docs/specs/semconv/http/http-spans/
- OpenTelemetry: Database client spans: https://opentelemetry.io/docs/specs/semconv/db/database-spans/
- OpenTelemetry: Messaging spans (Development status): https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/
- OpenTelemetry: RPC spans: https://opentelemetry.io/docs/specs/semconv/rpc/rpc-spans/
- OpenTelemetry: Recording errors (`error.type`): https://opentelemetry.io/docs/specs/semconv/general/recording-errors/
- OpenTelemetry: Context Propagation: https://opentelemetry.io/docs/concepts/context-propagation/
- OpenTelemetry: Sampling: https://opentelemetry.io/docs/concepts/sampling/
- OWASP Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
- OWASP Application Security Verification Standard (ASVS), Logging requirements section: https://owasp.org/www-project-application-security-verification-standard/
- Google: Site Reliability Engineering (the SRE Book), full text: https://sre.google/sre-book/table-of-contents/
  - Monitoring Distributed Systems (Four Golden Signals): https://sre.google/sre-book/monitoring-distributed-systems/
  - Service Level Objectives (SLIs/SLOs): https://sre.google/sre-book/service-level-objectives/
  - Practical Alerting (symptom vs. cause-based alerting): https://sre.google/sre-book/practical-alerting/
