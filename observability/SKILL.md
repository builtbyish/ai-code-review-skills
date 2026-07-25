---
name: observability
description: Reviews code for observability quality synthesized from OpenTelemetry semantic conventions, OWASP secure-logging guidance, and SRE best practice: structured logging, log level discipline, secrets/PII leakage into logs, log-injection risk, metrics/tracing instrumentation, correlation IDs, and alerting-worthiness. Use when reviewing code changes for production debuggability and operational visibility, as a complement to security/quality-focused review skills which do not cover this discipline.
---

# Observability Review: Logging, Metrics, Tracing, Alerting

**Skill Version:** 1.2.0. See [§14](#14-skill-versioning--changelog) for the changelog. Bump the minor version for any change to decision-tree behavior, the sensitive-data list, severity/confidence definitions, or OpenTelemetry attribute-name guidance; bump the patch version for wording/clarity fixes that don't change output.

## 1. Purpose

This skill reviews code for **observability**: whether a system's internal
state, behavior, and failures can be understood from the outside once it's
running in production, through logs, metrics, and distributed traces (the
"three pillars of observability"), plus the alerting and error-reporting
hooks built on top of them.

Unlike the other skills in this library, this one does **not** reverse-engineer
a single vendor product. There is no dominant "observability reviewer" tool to
model. Instead, this skill is **synthesized directly from established,
publicly documented industry standards and practices**:

- **OWASP Logging Cheat Sheet** and **OWASP ASVS** (Application Security
  Verification Standard) logging requirements: what must never be logged,
  log-injection prevention, log level definitions.
  (https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- **OpenTelemetry semantic conventions**: the vendor-neutral standard for
  what a span/metric/log record should be named and tagged with for HTTP,
  database, and messaging operations.
  (https://opentelemetry.io/docs/specs/semconv/)
- **The "three pillars of observability"** framing (logs, metrics, traces):
  a widely adopted industry model, not a single vendor's terminology.
- **Google's Site Reliability Engineering book**: SLIs/SLOs, the four golden
  signals (latency, traffic, errors, saturation), and symptom-based vs.
  cause-based alerting. (https://sre.google/sre-book/table-of-contents/)
- **Structured-logging best practice** as documented across major logging
  libraries and the 12-factor app methodology's logging principles.

State this plainly whenever it's relevant: findings here are **best-practice
judgments grounded in these public standards**, not "this is what Product X
would flag." Treat that as a strength, not a caveat: these are durable,
citable sources, so there's no need for the "unverified, reverse-engineered"
hedging used in the vendor-modeled skills in this library.

**Use this skill when reviewing:**
- Any service/API code (HTTP handlers, RPC endpoints, GraphQL resolvers).
- Background jobs, queue consumers, scheduled tasks, and cron-triggered code.
- Any code that crosses a process or network boundary (outbound HTTP/gRPC
  calls, database queries, message-queue publish/consume, cache access,
  third-party API integration).
- Error-handling paths (catch/except blocks, error middleware, retry logic).
- Anything that could fail silently in a way an on-call engineer would need
  to diagnose without redeploying.

**Out of scope:**
- Pure UI/presentational code with no server interaction (a stateless
  React component that renders props, CSS/styling, static markup).
- Client-side-only state that never crosses a network boundary and has no
  operational impact if it misbehaves (though client-side error reporting,
  e.g. an uncaught exception boundary with no reporting hook, is in scope,
  since it does have operational impact).
- Business-logic correctness, security vulnerabilities, and code quality in
  the general sense; those belong to other skills in this library. This
  skill only asks "can this be operated and debugged in production," not
  "is this correct" or "is this secure" (except where security and
  observability intersect, i.e. secrets/PII leaking into logs).

## 2. Review Philosophy

- **If it's not observable, it's not production-ready.** Code that works in
  a demo but gives zero signal when it breaks in production is incomplete,
  regardless of how correct its happy path is.
- **Logs are for humans, metrics are for machines, traces are for causality
  across services.** Each pillar answers a different question: logs answer
  "what exactly happened, in this one instance, with this context"; metrics
  answer "how much/how often, in aggregate, over time"; traces answer "which
  hop in a multi-service call actually caused this latency/failure." Using
  the wrong pillar for the job (e.g. `console.log`-ing a counter instead of
  incrementing a metric) is itself a finding, not just a style nit.
- **Log level discipline prevents both blindness and alert fatigue.** Too
  little logging (or logging everything at `debug` so it's off by default in
  prod) leaves an on-call engineer with nothing to look at during an
  incident. Too much logging, or routine, expected events logged at `error`,
  trains humans and alerting systems to ignore the log stream entirely.
  Both failure modes are equally real findings.
- **Never let observability itself become a security/privacy liability.**
  A logging statement that captures a password, session token, credit card
  number, or other PII turns your debugging infrastructure into a secondary,
  often less-guarded copy of your most sensitive data, frequently retained
  longer and accessed by a wider audience (any engineer with log access)
  than the primary data store. This is treated as seriously as an
  application-level security finding, not as a lesser "quality" issue.
  (https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- **Correlation-ID propagation is a first-class concern in distributed
  systems, not an afterthought.** A single user-facing request that fans out
  across services, queues, and async callbacks is only debuggable end-to-end
  if a request/trace/correlation ID is generated once and threaded through
  every hop, every log line, and every span. A system with excellent
  per-service logging but no correlation ID is still effectively
  undebuggable for cross-service incidents.
- **Silence is the worst outcome.** A loud, wrong error is annoying. A
  swallowed exception with no log, no metric, and no alert is dangerous: it
  means the system is failing and nobody, human or machine, knows.

### Canonical sensitive-data list

Every other section of this skill that says "secrets/PII" refers back to this
mechanical list. Do not substitute a vague "sensitive data" judgment call for
it. Check the value/field against these concrete categories:

| Category | Concrete examples |
|---|---|
| Credentials/secrets | Passwords (plaintext or hashed), API keys, access/refresh/bearer tokens, private keys/certificates, database/service connection strings, session identifiers. |
| Auth-adjacent headers | Full `Authorization`, `Cookie`, `Set-Cookie` header values (not just the header name). |
| Direct identifiers | Email address, phone number, physical/mailing address, full name combined with any other identifier below. |
| Government/financial IDs | SSN or other national ID number, full payment card number (PAN), CVV, bank account/routing number. |
| Health data | Any protected health information (PHI): diagnosis, prescription, treatment detail tied to a person. |
| Biometric identifiers | Fingerprint/face/iris templates or hashes, voiceprints, gait/behavioral biometric data, treated as a *special category* (heightened sensitivity) under GDPR and specifically regulated in some jurisdictions (e.g. Illinois BIPA); never log raw or in a reversible form. |
| Precise geolocation | GPS coordinates, continuous/real-time location traces, or any location signal precise enough to infer where a specific person lives, works, or travels; distinct from and more sensitive than a static mailing address; mask/truncate/reduce precision or confirm a documented legal basis before logging. |
| Network/device identifiers | Raw client IP address (personal data under GDPR and similar regimes; jurisdiction-specific, not a universal rule; confirm which regimes apply before treating an IP as regulated PII in a given codebase), device fingerprint, MAC address: mask/truncate or confirm a documented legal basis before logging in full. |

Masking/hashing/truncation (e.g., last 4 digits of a card, a one-way hash of
an email) is an acceptable mitigation when the operational need is
justified; logging the raw value by default is not. Treat any of the above
reaching a log/span/metric label as a Secrets/PII finding (§5) regardless of
which specific pass in §3 surfaced it.

## 3. Review Workflow

Work through these passes in order for the code under review:

1. **Instrumentation-coverage pass.** For every meaningful unit of work
   (request handler, job, external call, state transition), ask: is there
   *any* logging, metric, or trace span marking that it happened, succeeded,
   or failed? Flag units of work with zero instrumentation, especially on
   their failure paths.
2. **Log-content pass.** For every log statement found:
   - Structured (key-value/JSON via a logging library) vs. unstructured
     (string concatenation/f-string/template literal building a free-text
     message)?
   - Does it contain, directly or via an interpolated object/field, full
     request/response bodies, or any value matching the canonical
     sensitive-data list in §2?
   - Does it interpolate unsanitized user/external input directly into the
     log line in a way that could forge log entries or break a downstream
     log parser/ingestion pipeline (log injection)?
3. **Log-level-discipline pass.** Is the chosen level (`debug`/`info`/
   `warn`/`error`/`fatal` or equivalent) appropriate to the actual severity
   of the event? Look specifically for: expected/routine events logged at
   `error` or `warn` (alert-fatigue risk), and genuine failures logged at
   `debug`/`info` (invisible-by-default in production, since `debug` is
   typically compiled/filtered out of prod log levels).
4. **Metrics pass.** Are the right things counted and timed? For each
   significant operation, is there a counter (how often did this happen:
   success/failure/by-type) and, where latency matters, a
   histogram/timer? Are metrics labeled/tagged usefully (without
   high-cardinality label explosion, e.g. never label a metric with a raw
   user ID or request ID)?
5. **Tracing/correlation pass.** For code that crosses an async boundary
   (callback, queue publish/consume, `setTimeout`/scheduled continuation) or
   a service/network boundary (outbound HTTP/gRPC, DB call), is a trace
   span created around the call, and is the correlation/trace/request ID
   propagated into it (via context propagation, not silently dropped)? Is a
   span properly closed/ended on **every** exit path, including early
   returns and thrown exceptions, not just the happy path? On a
   high-volume path, is there any sign of a sampling policy (head-based or
   tail-based; see reference methodology §1) rather than an implied
   "trace everything, unsampled, forever," which is itself a cost finding?
6. **Alerting-worthiness pass.** For every failure mode surfaced in the
   diff, ask concretely: if this fires in production at 3am, does anything
   page a human, or does it die silently in a log file nobody is tailing?
   Distinguish symptom-based signals (user-facing error rate, latency SLO
   burn) that should page, from cause-based internal signals (a single
   retry, a cache miss) that generally shouldn't.
7. **Error-handling/observability intersection pass.** For every
   `catch`/`except`/error-callback in the diff: is the caught error actually
   surfaced somewhere (logged with context, counted in a metric, reported to
   an error-tracking service), or is it swallowed: suppressed, logged at a
   level nobody watches, or re-thrown as a generic error that discards the
   original cause/stack?

## 4. Decision Framework: Real Finding vs. Noise

Report a finding only when at least one of these is true:

- **It would actually block or slow down an on-call engineer debugging a
  real incident.** Ask concretely: "given only what's instrumented here,
  could someone reconstruct what happened, to whom, and why, without adding
  logging and redeploying first?" If yes, the gap isn't a real finding, even
  if it deviates from an ideal you'd design from scratch.
- **Sensitive data is actually reaching a log sink.** The value must
  genuinely flow into a logging/tracing call; a variable named `password`
  that's never logged is not a finding; a full `req.headers` or `req.body`
  object passed to a logger, where `Authorization`/`Cookie`/PII fields are
  not excluded, is.
- **A failure mode is currently silent**: it would fail with literally zero
  operational signal (no log, no metric, no trace, no alert) anywhere a
  human or automated system could observe it.
- **A genuinely critical failure mode has no alerting path**, not merely
  "could have a nicer alert." A payment-processing failure with only a
  `debug`-level log is a finding; a non-critical background cleanup job
  logging its own retries at `info` without paging anyone usually is not.

Do **not** report as a finding:

- Stylistic preferences about log message wording with no operational
  impact (unless the wording is actively misleading; see Issue Categories,
  Error-message quality).
- Missing instrumentation on code that is not reachable from a real
  request/job path (dead code, clearly test-only helpers); note it in
  passing at most.
- A gap that's already covered by instrumentation one layer up (e.g. a
  helper function has no logging of its own, but its only caller logs the
  outcome with full context, and the helper cannot fail in an
  operationally distinct way).

### When to Abstain or Defer

Report no finding at all, not even at Informational severity, when:

- **The diff is pure UI/presentational code with no server interaction**,
  per the Out-of-scope list in §1 (a stateless component rendering props,
  CSS, static markup). Say so once in the summary and stop; do not force an
  observability finding onto code that has no operational surface.
- **The question is "is this correct/secure," not "is this debuggable."**
  If a bug or vulnerability is spotted while reviewing for observability
  (e.g. a logic error unrelated to logging), name it in one line as "outside
  this skill's scope, flagging for the security/quality review" rather than
  writing a full finding for it; do not silently drop it, and do not
  expand into a full review of it either.
- **A redaction/sanitization mechanism is present but its coverage can't be
  confirmed from the diff alone** (e.g. a logging middleware config file
  that isn't in the diff). State explicitly: "assuming the existing
  redaction list covers `<field>`; could not verify from this diff; treat
  as a finding if it does not." Do not silently assume safety, and do not
  flag it as a confirmed leak either: this is a defer-with-caveat, not a
  binary call.
- **The only available signal is infra/config that isn't in the diff**
  (alert-rule wiring, log-sink retention, sampling config). Say plainly that
  this cannot be confirmed from code alone (§7) rather than asserting or
  denying that an alert/sink exists.
- **The language/framework's OpenTelemetry (or equivalent) semantic
  conventions have moved since this skill's guidance was last updated**
  (§1 of the reference methodology only tracks conventions as of this
  skill's version). If an attribute name in the diff looks like it follows
  a *newer* convention than this skill documents, do not flag it as wrong;
  prefer the more current spec over this skill's cached knowledge, and note
  the discrepancy so the skill can be updated.

## 5. Issue Categories

| Category | What it covers |
|---|---|
| Missing/insufficient logging on failure paths | A function, handler, or job can fail (return an error, throw, time out) with no log statement anywhere on that path. |
| Excessive/noisy logging | Log spam that would drown a real signal: logging inside tight loops, verbose payloads logged at `info`/`error` by default, debug-level detail left enabled for production traffic. |
| Secrets/PII in logs | Any value matching the canonical sensitive-data list (§2): credentials, auth headers/cookies, direct identifiers, government/financial IDs, health data, or raw network/device identifiers, reaching a log sink in plaintext. |
| Log injection | Unsanitized user/external input interpolated directly into a log message, enabling log forging (fake log entries via embedded newlines/control characters) or injection into a downstream log-processing pipeline (e.g. breaking JSON structure, injecting shell/HTML/SQL into a log viewer that renders unsafely). |
| Unstructured logging | String-concatenated or template-literal log messages instead of structured key-value/JSON logging via a logging library; harder to query, filter, and correlate at scale. |
| Missing correlation/trace IDs | A request/trace/correlation ID exists at the entry point but is not propagated across an async boundary, queue hop, or outbound service call, breaking end-to-end traceability. |
| Missing or misleading metrics | A significant operation (request, job run, external call) has no counter/timer, or an existing metric's name/labels don't accurately reflect what it measures. |
| Missing distributed tracing spans | A cross-service call (outbound HTTP/gRPC, DB query, queue publish) has no span, or a span is created but not properly closed on early-return/exception paths. |
| Silent failure | A caught exception, rejected promise, or error callback with no log, no metric, and no re-throw; the failure simply disappears. |
| Alerting gaps | A failure mode with genuine production/business impact (payment failure, data-loss risk, auth bypass path) has no metric or log pattern that a paging/alerting system could realistically be wired to. |
| Error-message quality | Error text that's vague ("something went wrong"), discards the original cause/stack when wrapping, or gives no actionable detail (what failed, with what input, what to check next). |

## 6. Severity Definitions

Compatible with the master-review-framework's unified five-tier severity
model, mapped here to production-debugging impact:

- **Critical**: A security-relevant secret (password, API key, private
  token, full auth header) is being logged in plaintext and would land in a
  real log sink; or a critical failure path (payment, auth, data
  persistence) is completely silent: no log, no metric, no alert, anywhere.
- **High**: A common, realistic failure mode is effectively undebuggable
  without redeploying with more instrumentation first (e.g. an external API
  call's failure path has no logging of the response status/body, only a
  generic "request failed"); or PII (non-credential but still sensitive,
  e.g. email/physical address) is reaching logs in plaintext; or a
  cross-service call in a critical flow has no trace span and no
  correlation ID, breaking incident triage for that flow.
- **Medium**: A log-injection-shaped gap (unsanitized input interpolated
  into a log line, without confirmed exploitation path); noisy/misleveled
  logging that would meaningfully contribute to alert fatigue; a missing
  metric on an operation that matters for capacity/SLO tracking but isn't
  itself a critical path; a swallowed exception on a non-critical path that
  degrades gracefully but leaves no trace of degradation.
- **Low**: Unstructured logging (string concat instead of structured
  fields) on an otherwise-adequately-logged path; a vague-but-not-actively-
  misleading error message; a missing correlation ID on a low-traffic,
  non-critical internal path.
- **Informational**: Minor structured-logging style inconsistency (mixed
  key naming conventions across log statements), a debug-level log that
  could be more descriptive but isn't load-bearing for any real incident,
  a metric that could have a better name but isn't ambiguous in practice.

## 7. Confidence Scoring

Report confidence (0–100%) alongside every finding, and be explicit about
the ceiling a code-only review imposes:

- **80-100% (high)**: The gap is visible directly in the code with no
  external context needed: a `catch` block with an empty body, a log
  statement that plainly interpolates a `password` field, a span opened
  with no corresponding close on an exception path.
- **50–79% (medium)**: The finding is very likely real but its practical
  impact depends on something the diff doesn't fully show, e.g. whether a
  "logged at debug" statement is actually visible in this deployment's
  configured log level, or whether a metric name collides with an existing
  one.
- **20–49% (low)**: Plausible but genuinely uncertain without infra/config
  context, e.g. flagging that a metric "should" be alerted on, when
  whether it's actually wired into an alerting rule is invisible from the
  code alone.

**Be honest about the confidence ceiling of a code-only review.** Two
categories of claim can *never* be verified from source code alone, and
must always be phrased as a recommendation to confirm, not a confirmed
fact:
- "This log statement actually reaches a shipped log sink in production
  configuration" (log level filtering, sink routing, and sampling are
  usually set in infra/config, not the code under review).
- "This metric is actually scraped and has an alert wired to it" (metric
  emission in code says nothing about whether a scrape target, dashboard,
  or alerting rule exists downstream).

State this ceiling explicitly in the report rather than implying certainty
about production behavior you cannot observe from a diff.

## 8. Review Prompts

1. **Swallowed-error sweep**: "Scan every `catch`/`except`/error-callback/
   `.catch()` block in this diff. For each, determine: is the error logged
   with context (not just re-thrown silently or ignored)? Is it counted in
   a metric or reported to an error-tracking service? Flag any block that
   does none of these as a silent failure."
2. **Log-injection and content sweep**: "Scan every log statement (call to
   a logging function) in this diff. For each: (a) is it structured
   (key-value/JSON) or free-text string concatenation/interpolation; (b)
   does any interpolated value trace back to user/external input without
   sanitization of newlines/control characters; (c) does any interpolated
   value or object field match a secret/token/password/PII shape (see
   heuristics)."
3. **Level-discipline sweep**: "For every log statement, judge whether the
   chosen level matches the actual severity of the event it represents.
   Flag routine/expected events logged at `error`/`warn`, and flag genuine
   failures logged at `debug`/`info` where they would be filtered out of a
   typical production log level."
4. **Cross-boundary tracing sweep**: "List every outbound call in this diff
   that crosses a process or network boundary (HTTP/gRPC client call, DB
   query, cache call, queue publish/consume, async job dispatch). For each,
   check: is a trace span created around it, is a correlation/request ID
   propagated into it, and is the span/context properly closed on both
   success and error/early-return paths?"
5. **Metrics-coverage sweep**: "For each significant operation in this
   diff (request handler, job, external call), check whether a counter
   (success/failure, by outcome) and, if latency matters, a timer/histogram
   exists. Flag operations with no metric at all, and flag any metric
   whose labels include unbounded/high-cardinality values (raw user ID,
   raw request ID, raw email) that would blow up a metrics backend's
   cardinality."
6. **3am-debuggability gauge**: "For each failure mode introduced or
   touched by this diff, imagine it fires in production overnight with no
   one watching. State plainly what an on-call engineer WOULD and would NOT
   be able to determine from current instrumentation alone: would they know
   it happened, to which user/request, why, and what to do next?"

## 9. Heuristics: Concrete Anti-Patterns to Search For

- Bare `catch (e) {}` / `except: pass` / `.catch(() => {})` with no log,
  metric, or re-throw.
- `console.log`/`print`/`fmt.Println`-style ad hoc debugging output left in
  a production code path instead of a structured logging library call.
- Log messages built via string concatenation or f-strings/template
  literals with interpolated user/request input, instead of the logging
  library's structured-field API (e.g. `logger.info("user login", {user_id:
  id})` vs. `logger.info("user " + id + " logged in")`).
- Logging of full request or response bodies/headers, especially
  `Authorization`, `Cookie`, `Set-Cookie`, or any header/body field
  containing tokens.
- Logging of fields named or shaped like `password`, `token`, `secret`,
  `api_key`, `session_id`, `ssn`, `credit_card`/`card_number`, `email`,
  `phone`, `address`, or a raw client-IP field, or an entire user/profile
  object dumped wholesale (`logger.info(user)` where `user` includes any
  field from the canonical sensitive-data list, §2).
- Log level misuse: expected/handled conditions (cache miss, retry,
  validation rejection) logged at `error`; genuine unexpected failures
  logged at `debug`/`info`.
- A logged error with no request ID, user ID, trace ID, or stack trace:
  just a bare message with no context to correlate it to anything else.
- Synchronous/blocking logging calls on a hot path (e.g. synchronous file-
  write logging inside a tight loop or a latency-sensitive request path),
  a performance/observability tension worth flagging even though it's not
  a correctness bug.
- Metrics emitted with no unit in the name/help text (a `latency` metric
  with no indication of ms vs. s) or with unbounded-cardinality labels
  (raw user ID, raw UUID, raw URL with query string).
- Trace spans started but never explicitly ended/closed on an early-return
  or exception path, leaking or truncating the span, and losing the
  timing/error data for exactly the cases most worth debugging.
- Error-wrapping that discards the original error/cause (`throw new Error
  ("failed")` instead of `throw new Error("failed", {cause: err})`, or
  re-raising a generic exception type that loses the original stack).

## 10. False-Positive Reduction

Do **not** flag:

- Verbose debug-level logging that is correctly gated behind an explicit
  environment/config guard (e.g. `if (env.DEBUG)`) and would not fire in
  production by default.
- Test-only or dev-only logging clearly scoped to test fixtures, seed
  scripts, or local-dev tooling, not production request/job paths.
- Logging via a framework/library that is documented to already redact
  known-sensitive fields automatically (e.g. a logging middleware
  configured with an explicit redaction list covering the field in
  question); verify the redaction actually covers the specific field
  before treating this as safe, don't just assume.
- Logs/spans/metrics inside third-party library code outside the team's
  control; note the gap if it materially affects debuggability, but don't
  treat it as an actionable finding on this codebase.
- A missing correlation ID on a purely synchronous, single-process,
  non-networked code path where there is no cross-boundary hop to
  correlate in the first place.
- A "missing metric" on code that is not on any latency- or
  reliability-sensitive path and has adequate logging already; not every
  function needs a counter.

## 11. Best Practices to Recommend to Teams

- Adopt structured logging (JSON or equivalent key-value format) as the
  default across all services, via a shared logging library, not ad hoc
  per-team conventions.
- Generate a correlation/trace ID at the system's edge (API gateway, first
  service to receive the request) and propagate it through every log line,
  span, and outbound call for the life of that request, including across
  queues and async jobs.
- Adopt OpenTelemetry (or an equivalent vendor-neutral instrumentation
  standard) so logs, metrics, and traces share consistent naming/attribute
  conventions and aren't locked to one vendor's proprietary format.
- Define SLIs and SLOs for user-facing critical paths, and alert on
  symptom-based signals (SLO burn rate, user-facing error rate/latency)
  rather than every internal cause-level event.
- Maintain an explicit denylist of fields that must never be logged
  (passwords, tokens, full card numbers, SSNs) enforced via a logging
  library's automatic redaction/masking, not developer memory alone.
- Encode or reject newlines/control characters in any user-supplied value
  before it reaches a log line, to prevent log forging and injection into
  downstream log-processing/parsing pipelines.
- Review log volume and level distribution periodically: a level that was
  correct at launch can become noise as traffic grows, or vice versa.
- Treat "add an alert" as part of the definition of done for any new
  critical failure mode, not a follow-up ticket that may never get filed.
- Decide and document a sampling strategy (head-based for cheap/uniform
  coverage, tail-based for keeping all error/slow traces at higher backend
  cost) for any high-volume traced path; "trace everything at 100%"
  is rarely sustainable and rarely the right default at scale.
- Recognize that "log everything, structured, everywhere" is a cost
  decision, not a free best practice; apply the same cardinality/volume
  discipline to logs as to metrics, and gate verbose per-request detail
  behind sampling or level thresholds on genuinely high-QPS paths.

## 12. Reusable Review Checklist

- [ ] Every request handler/job/external call has at least minimal
      instrumentation on both success and failure paths.
- [ ] No secrets (passwords, tokens, API keys, session IDs, auth
      headers/cookies) appear in any log statement.
- [ ] No PII (email, phone, physical address, SSN/government ID, card
      number, health data, raw client IP) appears in any log statement
      without explicit justification/masking; see the canonical
      sensitive-data list, §2.
- [ ] No user/external input is interpolated into a log line without
      encoding/stripping newlines and control characters.
- [ ] Log levels match actual event severity (no routine events at
      `error`, no real failures at `debug`).
- [ ] Logging is structured (key-value/JSON) rather than string-
      concatenated free text, for any new/modified log statements.
- [ ] Correlation/trace/request IDs are generated once and propagated
      across every async and service/network boundary touched by the diff.
- [ ] Significant operations have counters and, where latency matters,
      timers/histograms, with bounded-cardinality labels.
- [ ] Cross-service calls have trace spans that are closed on every exit
      path, including exceptions and early returns.
- [ ] No caught exception/rejected promise/error callback is swallowed
      with zero log, metric, or re-throw.
- [ ] Every failure mode with real production/business impact has a
      plausible path to paging a human (metric/log pattern an alert could
      realistically be built on), not just a note in a log file.
- [ ] Error messages state what failed, with what input/context, and
      preserve the original cause when wrapped.
- [ ] Findings that depend on infra/config context (log sink routing,
      alert wiring) are explicitly flagged as unverifiable from code alone.

## 13. Communication Style

Cite the specific gap concretely: describe **what an on-call engineer
would NOT be able to determine at 3am from the current instrumentation**,
rather than issuing generic "add more logging" advice. Report each finding
with:

1. **Location**: file/line of the missing or problematic instrumentation.
2. **What's missing or wrong**: stated as a concrete debugging gap: "if
   this `catch` block fires, there is no log, metric, or trace indicating
   the payment provider call failed, which provider it was, or what the
   response status was", not "add error handling here."
3. **Severity and confidence**, per §6–7, including an explicit note when
   the finding's real-world impact can't be fully confirmed without
   infra/config context.
4. **Concrete fix**: the actual code change: which field to add to a
   structured log call, which sensitive field to strip/redact, where to
   open/close a span, what counter/label to add, not just "instrument
   this better."

Example:

```
Missing operational signal, HIGH (confidence: 80%)
File: services/payments/charge.py:142
Gap: The `except PaymentProviderError` block logs only
`logger.error("payment failed")`, no provider name, no HTTP status/error
code from the provider response, no order/user/request ID. An on-call
engineer paged for elevated payment failures would not be able to tell,
from this log alone, which provider is failing, why, or which orders are
affected; they would need to reproduce the failure locally first.
Fix:
  logger.error("payment_provider_charge_failed", extra={
      "provider": provider_name,
      "provider_status": e.status_code,
      "provider_error_code": e.error_code,
      "order_id": order.id,
      "request_id": ctx.request_id,
  })
Note: whether this reaches an alert is not verifiable from this diff;
confirm a metric/alert exists on provider-failure rate.
```

## 14. Skill Versioning & Changelog

This skill follows semantic-style versioning independent of any host
platform's own release cycle: **MAJOR** for changes that alter what gets
flagged or suppressed by default (would change review output for the same
input), **MINOR** for added capabilities that don't change existing
behavior (new sections, new edge-case handling, updated OTel attribute
names), **PATCH** for wording/clarity fixes with no behavioral effect.

| Version | Change |
|---|---|
| 1.0.0 | Initial release: purpose/scope, review philosophy, seven-pass workflow, decision framework, issue categories, severity tiers, confidence scoring, review prompts, heuristics, false-positive reduction, best practices, checklist, communication style. |
| 1.1.0 | Added the canonical sensitive-data list (§2) as the single reference point for every secrets/PII mention elsewhere in the skill, and the "When to Abstain or Defer" subsection (§4). Standardized the OpenTelemetry database and messaging semantic-convention attribute names used throughout the reference methodology (`db.system.name`, `db.namespace`, `db.operation.name`, `db.query.text`; `messaging.operation.name`/`messaging.operation.type`), with the older names documented as legacy aliases still seen in existing instrumentation. |
| 1.2.0 | Split HTTP client vs. server span attributes, since the two carry different required fields (client requires `url.full`, server uses `url.path`/`url.scheme`). Marked messaging semantic conventions as Development status rather than Stable, reflecting where that OpenTelemetry spec actually stands. Added the missing `db.collection.name` attribute and the cross-cutting `error.type` attribute (applies across HTTP, DB, messaging, and RPC spans) to the reference methodology, plus a new RPC/gRPC semantic-conventions subsection. Added biometric identifiers and precise geolocation to the canonical sensitive-data list (§2), and reframed raw client IP as PII on a jurisdiction-specific rather than universal basis. Added a disambiguating WARN/ERROR rule for retry-in-progress logging, a concrete error-budget-burn-rate threshold for alerting-worthiness (reference methodology, SRE section), sampling strategy (head-based vs. tail-based) as an explicit review consideration on high-volume traced paths, and a log-volume/ingestion-cost caveat alongside this skill's structured-logging/correlation-ID recommendations. |

When this file or `reference/methodology.md` changes, add a new row here in
the same PR/commit as the change, rather than editing history in place, so
downstream integrators can diff behavior across versions. If an
OpenTelemetry (or OWASP/SRE) source referenced in the reference methodology
publishes a breaking convention change, that's a MINOR bump here (guidance
changed) even though the underlying standard's own versioning is external
to this skill.
