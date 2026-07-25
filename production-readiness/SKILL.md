---
name: production-readiness
description: Reviews code for production/operational readiness synthesized from the Twelve-Factor App methodology, Google SRE practices, and established resilience-engineering patterns: graceful degradation, timeouts/retries/circuit breakers, concurrency safety, scalability assumptions, idempotency, configuration/secrets externalization, and safe rollout/rollback. Use when reviewing code that will run in production, especially services, background jobs, and anything with external dependencies, as a complement to security/quality-focused review skills which do not cover this discipline.
---

# Production-Readiness Review

## 1. Purpose

This skill reviews code for whether it will **survive contact with production**,
not whether it is functionally correct, secure, or well-styled (those are
other skills' jobs), but whether it behaves acceptably when a dependency is
slow, a process is killed mid-request, two instances run at once, a message
is delivered twice, or traffic triples overnight.

Unlike `structural-pattern-analysis`, `semantic-security-analysis`, and `credential-exposure-analysis` in this library, this skill
is **not reverse-engineered from a single vendor's product**. There is no
one commercial tool whose output this reproduces. Instead it is synthesized
directly from established, publicly documented industry methodology:

- The **Twelve-Factor App** methodology (https://12factor.net), a
  vendor-neutral set of principles for building software-as-a-service apps
  that run reliably across environments.
- The **Google SRE book** (*Site Reliability Engineering*, https://sre.google/sre-book/),
  reliability engineering practice from Google's SRE organization,
  covering error budgets, graceful degradation, and the hierarchy of
  reliability needs.
- Established **resilience-engineering patterns**: circuit breaker, retry
  with backoff and jitter, timeout, bulkhead isolation, and idempotency
  keys, most notably catalogued in Michael Nygard's *Release It!* (which
  coined "circuit breaker" for software) and reinforced by the AWS and
  Azure Well-Architected Framework reliability pillars.
- General **concurrency-safety principles** applicable across threading,
  async/event-loop, and actor-model paradigms.

State this synthesis explicitly whenever the review's provenance is
relevant: findings here are grounded in decades of documented operational
practice, not in one vendor's proprietary detection logic, so cite the
underlying principle (e.g., "Twelve-Factor Factor III: Config") rather than
a tool name when explaining *why* something is a finding.

**Use this skill when reviewing**: services (HTTP APIs, RPC servers, GraphQL
servers), background/async workers and job processors, queue/webhook
consumers, scheduled jobs (cron-style), anything that makes a network call
to a database, cache, third-party API, or another internal service, and
anything that touches shared/concurrent state (in-process or distributed).

**Out of scope**: pure local scripts and one-off tooling with no production
deployment target (a data-migration script run once by a human, a local
dev-tooling CLI, a build script), purely static content with no runtime
component, and code explicitly marked as prototype/spike work not headed to
production. If a script *will* be scheduled or re-run unattended in
production, it is in scope; the question is "does this run unattended,
repeatedly, or at scale in an environment you don't fully control," not
"is it currently small."

## 2. Review Philosophy

- **Everything fails eventually, design for it, don't hope around it.**
  Disks fill up, networks partition, dependencies time out, processes get
  OOM-killed, deploys land mid-request. Code that only has a documented
  behavior for the happy path is incomplete, not just imperfect.
- **A dependency you don't control WILL be slow or down someday.** Every outbound call (database, cache, third-party API, internal
  microservice) is a future incident waiting for a missing timeout,
  retry policy, or fallback. Treat "the database is always fast" as a
  false assumption baked into the code, not a reasonable default.
- **Idempotency is not optional for anything that can be retried.**
  At-least-once delivery is the norm for queues, webhooks, and most retry
  logic. "Exactly once" is rare and usually a leaky abstraction over
  at-least-once plus deduplication. If a handler can be invoked twice with
  the same input, "runs correctly once" is not a complete spec.
- **Concurrency bugs are silent until they aren't.** A race condition can
  pass every test, every code review, and months of low-traffic production
  before a specific interleaving under load corrupts data or deadlocks a
  process. Absence of observed failure is not evidence of safety.
- **Config belongs outside code** (Twelve-Factor, Factor III). Anything
  that varies between deploy, staging, and production (URLs, credentials,
  feature toggles, resource limits) is a bug waiting to ship the moment it
  is hardcoded, even if it "happens to be correct" in the environment the
  author tested in.
- **Rollback should be as safe and fast as roll-forward.** A deploy that
  cannot be safely reverted is not actually a safe deploy, no matter how
  well-tested the forward path is; the real question is "what happens if
  we need to undo this in five minutes," not just "does this work."
- **Graceful degradation beats binary success/failure.** A system that can
  shed a non-critical feature and keep serving core functionality when a
  dependency degrades is meaningfully more reliable than one that is either
  100% up or 100% down, even if both have the same raw dependency
  reliability.

## 3. Review Workflow

Work through these passes in order; later passes assume earlier ones have
already inventoried the relevant code shapes.

1. **External-dependency-resilience pass.** Enumerate every outbound call
   (HTTP/RPC client, database query, cache access, message-queue
   publish/consume, filesystem/network storage access). For each: is there
   an explicit timeout? A retry policy, and if so does it use backoff and
   jitter, and is it bounded? Is a circuit breaker or equivalent
   fail-fast/fail-open mechanism present for calls to a dependency whose
   failure could cascade? Is the call isolated (bulkhead) from unrelated
   work so its resource exhaustion can't take down the whole process? If
   this is a fleet of instances, does reconnect/recovery behavior on that
   dependency's return-to-health stagger/jitter across instances, or would
   every instance retry/reconnect/replay backlog at once and re-trip the
   outage it just recovered from?
2. **Concurrency-safety pass.** Identify all shared/mutable state (module-
   or class-level variables, in-process caches, counters, connection pools,
   singletons) reachable from more than one thread, async task, or
   process. For each, is access synchronized (lock, atomic operation,
   actor mailbox, single-writer discipline) in a way consistent with the
   service's actual concurrency model? Check lock-acquisition order across
   every path that takes more than one lock for deadlock potential.
3. **Idempotency pass.** For every handler reachable via at-least-once
   delivery (queue consumer, webhook receiver, retried HTTP request,
   scheduled job that might overlap its own next run): can this safely
   run twice with the same input? Is there a dedup key, unique constraint,
   idempotency-key header, or natural idempotency (pure upsert on a
   deterministic key) backing that guarantee?
4. **Configuration/environment-parity pass.** Search for hardcoded
   environment-specific values (URLs, hostnames, ports, credentials,
   region names, feature toggles) that should instead come from
   environment variables, a config service, or a secrets manager. Check
   that dev/staging/prod differ only in configuration, not in code path or
   dependency version (Twelve-Factor Factors III and X).
5. **Scalability-assumption pass.** Look for single-instance assumptions
   that break the moment the service runs on more than one instance:
   in-memory session/cache state not backed by a shared store, sticky-
   session assumptions, local file writes treated as durable/shared, an
   in-process job queue or scheduler that would double-run across
   instances, unbounded growth of an in-memory collection (cache, queue,
   connection pool) with no eviction or backpressure.
6. **Graceful-degradation pass.** For each external dependency identified
   in pass 1, ask explicitly: what happens to *this* code path when that
   dependency is fully down? Does it fail the whole request/job, or can it
   degrade (serve stale/cached data, skip a non-critical enrichment,
   queue for later) and keep the core function working? Is the failure
   mode isolated so one dependency's outage doesn't take down unrelated
   functionality sharing the same process/thread pool?
7. **Deploy/rollback-safety pass.** Check for backward-incompatible
   changes that would break if old and new code/schema run simultaneously
   during a rolling deploy: schema migrations that drop/rename columns
   still read by the previous version, API/message-format changes with no
   version negotiation, changes with no feature flag guarding a risky
   behavior change. Confirm migration ordering (expand-then-contract) and
   that a rollback of the code alone (without a matching schema rollback)
   would not corrupt data or crash.

## 4. Decision Framework

Apply this triage order to every candidate finding before writing it up:
each step can end the triage early (drop/downgrade); don't skip ahead:

1. **In scope?** Per §1, is this production-deployed code (not a one-off
   script, static content, or marked prototype/spike)? If no, do not flag;
   the finding does not belong in this skill's output at all.
2. **Context-complete?** Is anything load-bearing to this finding invisible
   from the diff/repo: the actual concurrency model, deployment topology
   (single vs. multi-instance), or a downstream system's delivery/idempotency
   guarantee? If yes, see §14 (Defer or Abstain): state the assumption
   explicitly and cap confidence at Medium or below per §7; never silently
   assume the safe case (to suppress a finding) or the unsafe case (to
   manufacture one).
3. **Realistic trigger?** Would this actually cause an outage or data
   corruption under a realistic failure condition (see criteria below), or
   does it require a contrived/near-impossible precondition? If contrived,
   downgrade rather than treating every theoretical gap as equally urgent.
4. **Already mitigated?** Is the failure mode already handled elsewhere in
   the stack (see the infra-mitigation bullet below)? If yes, downgrade and
   say so explicitly rather than dropping the finding silently.
5. **Blast radius and reversibility.** Assign severity per §6 using the
   blast-radius and reversibility criteria below.

Criteria referenced above:

- **Would this actually cause an outage or data corruption under a
  realistic failure condition**: a dependency timing out or returning
  errors, two instances (or two invocations of the same job) running
  concurrently, a deploy landing mid-request, a queue redelivering a
  message? If the failure mode requires a contrived or near-impossible
  precondition, downgrade severity accordingly rather than treating every
  theoretical gap as equally urgent.
- **Is the failure mode already mitigated elsewhere in the stack?** A
  missing application-level timeout matters less if the service mesh,
  API gateway, or load balancer already enforces a hard upstream timeout
  on every request, though note that this pushes ambiguity toward the
  caller and the local code can still misbehave (holding a connection or
  thread) even if the caller eventually times out. A missing retry may be
  intentional if a supervising process/orchestrator already retries the
  whole unit of work. State explicitly when you're relying on an
  assumed-but-unverified infra-level mitigation; this is a place code
  review alone often cannot confirm the full picture.
- **What is the blast radius?** Does the failure take down only the
  feature that triggered it, or does it exhaust a shared resource (thread
  pool, connection pool, memory) and take down unrelated functionality in
  the same process? Shared-resource exhaustion pushes severity up even
  when the triggering condition is individually rare.
- **Is the operation retried/replayed by something upstream** (a queue,
  a webhook sender, a client-side retry, an orchestrator)? If yes,
  non-idempotency is not a hypothetical: it *will* eventually execute
  twice.
- **How reversible is the consequence?** Data corruption and inconsistent
  writes are harder to reverse than a dropped request or a degraded
  response; weight severity toward correctness/durability impact over
  pure availability impact when both are plausible.

## 5. Issue Categories

| Category | What it covers |
|---|---|
| Missing timeout on external call | Network/DB/RPC call with no explicit timeout, defaults to "wait forever" in many HTTP/DB client libraries. |
| Missing or naive retry logic | No retry at all where one is warranted, or a retry with no backoff/jitter, no max-attempt cap, or applied to a non-idempotent operation without a dedup safeguard. |
| Missing circuit breaker / bulkhead isolation | A critical dependency has no fail-fast mechanism once it starts erroring/timing out, or shares an unbounded resource pool with unrelated functionality so its failure exhausts capacity globally. |
| Race conditions / unsafe shared mutable state | Concurrent read-modify-write on shared state without synchronization appropriate to the concurrency model. |
| Deadlock-prone locking | Locks acquired in inconsistent order across code paths, or held across a blocking/await point that can itself contend for the same lock. |
| Non-idempotent operation exposed to at-least-once delivery | Queue consumer, webhook handler, or retried endpoint that performs a non-idempotent side effect (charge, insert, send-email) with no dedup key/unique constraint/idempotency token. |
| Hardcoded environment-specific config | URLs, ports, credentials, region/environment names literal in code instead of externalized (Twelve-Factor Factor III violation). |
| In-memory state that breaks under horizontal scaling | Session data, caches, or queues kept in-process and assumed shared/consistent across instances; sticky-session assumptions with no fallback. |
| Unbounded resource growth | Connection pools, queues, in-memory caches, or buffers with no size cap, eviction policy, or backpressure; grows until the process falls over. |
| Missing graceful shutdown / signal handling | No `SIGTERM` handler; in-flight requests/jobs are dropped or corrupted on deploy/scale-down instead of being drained. |
| Backward-incompatible schema/API change without safe migration path | Column/field removed or renamed in a way that breaks the previous version still running during a rolling deploy; no expand/contract sequencing. |
| Missing feature-flag / staged-rollout mechanism | Risky behavior change shipped directly to the hot path with no kill switch, gradual rollout, or fast-disable mechanism. |
| Resource exhaustion under load | No rate limiting, no backpressure on inbound work, unbounded concurrency (e.g., unbounded goroutine/task spawn per request), no connection-pool ceiling. |
| Reconnect/recovery thundering herd | A fleet of instances that all reconnect, re-authenticate, or replay backlog to a dependency at the same instant when it recovers from an outage (no staggering/jitter on reconnect, no gradual ramp-up); can immediately re-trip the outage it just recovered from. Distinct from retry jitter: this is about coordinated *simultaneous* recovery behavior across a fleet, not a single caller's retry loop. |

## 6. Severity Definitions

Five tiers, compatible with `master-review-framework`'s unified severity
model, mapped here to blast radius and likelihood under realistic
production conditions, not to theoretical worst cases:

- **Critical**: Will cause data corruption/loss or a full outage under a
  *common* failure mode (a dependency timing out, a retry firing, two
  instances running concurrently during a routine rolling deploy). Example:
  a webhook handler that double-charges a customer on the redelivery every
  payment provider performs by design; a missing timeout on a DB call
  inside a request handler that will exhaust the entire connection pool
  the first time that DB has a slow query.
- **High**: Will cause a significant, customer-visible incident (partial
  outage, meaningfully corrupted data for a subset of records, a
  cascading failure that takes down more than the triggering feature)
  under a realistic but less-routine condition, or is a Critical-shaped
  issue whose blast radius is confirmed narrower. Example: an in-memory
  cache used as the source of truth across horizontally scaled instances,
  causing inconsistent reads; a lock-ordering pattern that can deadlock
  under concurrent load but only under a specific interleaving.
- **Medium**: A real resilience gap with contained impact, or a
  Critical/High-shaped issue that is already partially mitigated (e.g., an
  infra-level timeout exists but the app can still hold a resource
  briefly). Example: retry with backoff but no jitter (thundering-herd
  risk under correlated failure, not every failure); unbounded growth in
  a low-traffic internal cache that would take a long time to become a
  real problem.
- **Low**: A legitimate resilience improvement with low realistic impact
  given current scale/traffic, or a best-practice deviation with a clear
  workaround already in place. Example: a hardcoded localhost URL used
  only in a dev-only code path; a missing circuit breaker on a dependency
  that is already low-traffic and non-critical to the core flow.
- **Informational**: A resilience nice-to-have or forward-looking
  observation with minimal current risk. Example: suggesting a feature
  flag for a change that is low-risk today but would benefit from a kill
  switch as the feature grows; noting graceful-shutdown handling is absent
  in a service that currently deploys rarely and has generous drain
  timeouts at the infra layer.

## 7. Confidence Scoring

**Static code review cannot fully verify concurrency safety or scale
behavior, full stop.** No finding in this category should ever be reported
as a proven fact ("this is thread-safe," "this will deadlock"); it is a
structural hypothesis grounded in the code, and its confidence is capped
accordingly. Confidence here has a lower realistic ceiling than in a pure
static-analysis review, and that ceiling is stated honestly below rather
than implied away:

- **High confidence (roughly 80–100%)**: The gap is visible directly in
  the code with no runtime ambiguity: an HTTP client call with no timeout
  parameter and no client-level default set elsewhere in the codebase; a
  webhook handler that performs a raw `INSERT` with no unique constraint
  or idempotency check, on a route the diff or docs confirm is
  webhook-delivered (i.e., retryable by the sender).
- **Medium confidence (roughly 40–75%)**: The pattern is present and
  concerning, but part of the picture is not verifiable from source alone:
  a possible race condition on shared state where the actual concurrency
  model (is this ever really called from more than one thread/task in
  practice?) isn't fully confirmed from the visible code; a retry loop
  whose safety depends on whether the downstream operation is actually
  idempotent, which requires knowledge of the downstream system.
- **Low confidence (roughly 10–35%)**: A plausible hypothesis that would
  need runtime evidence to confirm: "this locking pattern *could* deadlock
  under a specific interleaving" is a reasonable structural observation,
  but whether it *does* deadlock in production depends on timing, load,
  and scheduling that source code alone cannot prove.

State this ceiling explicitly for concurrency and scale-dependent findings
in particular: **code review can raise a well-grounded hypothesis about a
race condition, deadlock, or capacity limit, but true confirmation
typically requires load testing, chaos engineering (fault injection), or
production incident data, not source inspection alone.** Say so in the
finding rather than presenting a structural hypothesis as a proven defect.

## 8. Review Prompts

1. **External-call resilience sweep**: "List every outbound network/DB/RPC
   call in this diff. For each, state whether an explicit timeout is set
   (not relying on a client library default that may be infinite), whether
   a retry policy exists and whether it has bounded attempts with backoff
   and jitter, and whether a circuit breaker or equivalent fail-fast
   mechanism exists for calls to a dependency whose repeated failure could
   cascade."
2. **Idempotency check**: "For this handler/consumer, determine its
   delivery guarantee (at-least-once, at-most-once, exactly-once: state
   which and why). If at-least-once (the default assumption for queues,
   webhooks, and most retried HTTP calls), verify the handler can safely
   execute twice with the same input: is there a dedup key, unique
   constraint, idempotency token, or natural idempotency (deterministic
   upsert)? If not, name the concrete duplicate-execution consequence."
3. **Concurrent-access safety check**: "Identify every piece of state in
   this file/module that is shared across more than one thread, async
   task, or process given this service's actual concurrency model. For
   each, confirm whether reads/writes are synchronized, and check whether
   any code path acquires more than one lock; if so, verify a consistent
   acquisition order across all such paths."
4. **Config/secrets externalization check**: "Search this diff for
   literal URLs, hostnames, ports, credentials, region names, or
   environment names. For each, confirm it is sourced from environment
   variables, a config service, or a secrets manager rather than hardcoded,
   and that no behavior differs by code path between environments (only by
   config)."
5. **Scale-out assumption check**: "Assume this service runs as three or
   more concurrent instances behind a load balancer with no session
   affinity. Identify anything in this code that assumes a single instance
   or in-process state persisting across requests (in-memory cache used as
   a source of truth, in-process scheduler/queue, local file writes
   expected to be durable/shared)."
6. **Deploy-safety check**: "Assume old and new versions of this code (or
   this schema and the previous schema) run simultaneously for several
   minutes during a rolling deploy. Identify anything that would break
   under that overlap: a schema change the old code can't read/write, an
   API/message-format change with no negotiation, a behavior change with
   no feature flag to disable it if it misbehaves after rollout."

## 9. Heuristics: Concrete Anti-Patterns to Scan For

- Network/HTTP-client calls constructed with no timeout argument/option;
  many HTTP and DB client libraries default to an infinite wait
  (`requests.get(url)` with no `timeout=`, a raw `http.Client{}` in Go
  with no `Timeout` set, a JDBC connection with no `connectTimeout`/
  `socketTimeout`).
- Retry loops (`for attempt in range(N)`, `while retries < max`) with no
  backoff (fixed-interval or immediate re-fire) or no jitter (all callers
  retry in lockstep after the same delay, causing a thundering herd),
  or with no upper bound on attempts (`while True: try/except: continue`).
- Mutation of a shared dict/list/counter/set from multiple threads or
  async tasks with no lock, `Mutex`, atomic primitive, or actor-style
  single-writer discipline, especially increment-and-check patterns
  (`count += 1; if count == N`) which are almost never atomic as written.
- An in-process cache (module-level dict, `lru_cache`, static field) used
  as though it were shared/consistent across horizontally scaled
  instances, e.g., a "seen this request ID" dedup cache kept in-process
  for idempotency, which silently stops working the moment there is more
  than one instance.
- Database writes triggered by a webhook/queue consumer with no unique
  constraint, upsert key, or dedup table entry, despite the invoking
  system (payment webhook, message queue, event bus) being documented as
  at-least-once delivery.
- `sleep`-based polling loops used in place of a proper wait/notify,
  condition variable, or event-driven callback; burns resources and adds
  unpredictable latency, and often hides a race between the poll and the
  actual state change.
- No `SIGTERM`/`SIGINT` handler, or a handler that exits immediately
  instead of draining in-flight work; requests get cut off mid-response,
  jobs get killed mid-processing with no resumoption, on every routine
  deploy or autoscale-down event.
- Hardcoded `localhost`, `127.0.0.1`, internal hostnames, or
  environment-specific ports/URLs outside of test files or explicitly
  local-only tooling.
- Unbounded `while True` loops with no backpressure on the work they pull,
  unbounded queues/channels with no max size, or unbounded per-request
  goroutine/task/thread spawning with no concurrency ceiling.
- Reconnect/reinitialize logic (DB pool refill, WebSocket reconnect,
  cache warm-up, queue-backlog replay) with no jitter/stagger across
  instances on dependency recovery; every instance in the fleet
  reconnecting at the exact moment a dependency comes back (all on the
  same fixed interval or immediately on health-check success) reproduces
  the load spike that caused the outage, right as the dependency is at
  its most fragile (cold caches, cold connection pools, recovering
  disk/CPU headroom on its own side).
- Schema migrations that add a `NOT NULL` column with no default in one
  step, rename/drop a column still read by the currently-deployed code, or
  otherwise lock a large table for the duration of the migration with no
  online/low-lock migration strategy.
- A materially risky change (new pricing logic, new auth flow, a
  rewritten hot-path algorithm) merged straight into the always-on code
  path with no feature flag, kill switch, or staged-rollout mechanism to
  disable it quickly if it misbehaves post-deploy.

## 10. False-Positive Reduction

Do not flag, or clearly downgrade, when:

- **An infra/platform-level timeout is already enforced** by a service
  mesh, API gateway, load balancer, or sidecar proxy in front of the call,
  *and* the application code cannot itself hold a shared resource (thread,
  connection) for materially longer than that enforced ceiling. State the
  assumption explicitly if it can't be fully verified from the code alone.
- **The workload is a genuinely single-instance batch job** that the
  deployment/orchestration setup guarantees never runs concurrently
  (e.g., a scheduler with an explicit "no overlap" / singleton-lock
  configuration confirmed in the surrounding infra code); concurrency
  findings that assume multi-instance execution don't apply.
- **In-memory state is explicitly and correctly scoped to a single
  request/task lifetime**: a local variable, a per-request context object;
  this is normal and safe; only flag state that outlives or is shared
  beyond that scope.
- **The platform/framework already provides the idempotency guarantee**: e.g., a queue framework with built-in exactly-once processing backed by
  its own dedup store, or a payment SDK that already handles idempotency
  keys internally when used via its documented interface.
- **A retry is applied to a genuinely idempotent operation** (a pure
  `GET`, a deterministic upsert on a natural key); retries here don't
  need a dedup safeguard beyond backoff/jitter hygiene.
- **The "unbounded" resource has a hard, low, and clearly intentional
  ceiling elsewhere** (e.g., bounded by a fixed, small, validated input
  set rather than by attacker- or user-controlled growth).

## 11. Best Practices to Recommend to Teams

- Set an explicit timeout on every network, database, and RPC call; never
  rely on a client library's default.
- Wrap retries in backoff-with-jitter, cap max attempts, and only retry
  operations that are idempotent or protected by a dedup mechanism.
- Add circuit breakers (or equivalent fail-fast logic) and bulkhead
  isolation (separate pools/limits) around every dependency whose failure
  should not be allowed to exhaust shared resources.
- Give every retryable side-effecting operation an idempotency key or a
  unique-constraint-backed dedup path before it ships, not after the first
  duplicate-processing incident.
- Externalize all environment-specific configuration (Twelve-Factor
  Factor III); keep dev/staging/prod identical in code and dependency
  versions, differing only in config (Factor X: Dev/Prod Parity).
- Design stateful components (caches, sessions, queues, schedulers) to be
  either explicitly single-instance-by-design-and-enforced, or backed by a
  shared store from day one; don't let "it happened to work with one
  instance" become an unstated scaling assumption.
- Implement graceful shutdown: catch `SIGTERM`, stop accepting new work,
  drain in-flight requests/jobs within the deploy system's grace period.
- Use the expand/contract pattern for schema changes: add new
  columns/fields as nullable/optional first, deploy code that writes both
  old and new, backfill, then only remove the old field in a later,
  separate deploy.
- Gate risky behavior changes behind a feature flag with a fast,
  independent kill switch; decouple "deploy" from "release."
- Stagger/jitter fleet-wide reconnect and warm-up behavior when a
  dependency recovers from an outage (randomized delay, gradual ramp-up
  of traffic/connections) so a fleet of instances doesn't collectively
  re-trip the outage it just recovered from.
- Define an error budget and treat reliability work as budgeted
  engineering work (per Google SRE practice), not an afterthought that
  only gets attention after an incident.

## 12. Reusable Review Checklist

- [ ] Every outbound network/DB/RPC call has an explicit timeout.
- [ ] Every retry has bounded attempts, backoff, and jitter; no retry is
      applied to a non-idempotent operation without a dedup safeguard.
- [ ] Critical dependencies have circuit-breaker/fail-fast behavior and
      are isolated (bulkhead) from unrelated resource pools.
- [ ] All shared/mutable state has been identified and checked for
      synchronization consistent with the actual concurrency model.
- [ ] All multi-lock code paths use a consistent lock-acquisition order.
- [ ] Every at-least-once-delivered handler (queue, webhook, retried
      endpoint) is verified idempotent (dedup key/unique constraint/
      natural idempotency).
- [ ] No hardcoded environment-specific URLs, ports, credentials, or
      region/environment names; config is externalized.
- [ ] No in-memory state is assumed shared/consistent across horizontally
      scaled instances without a backing shared store.
- [ ] All caches, queues, pools, and buffers have a bound, eviction
      policy, or backpressure mechanism.
- [ ] Graceful shutdown (`SIGTERM` handling, in-flight work draining) is
      implemented.
- [ ] Fleet-wide reconnect/recovery behavior (DB pool refill, WebSocket
      reconnect, cache/queue-backlog replay) is staggered/jittered so a
      recovering dependency isn't immediately re-hammered by every
      instance at once.
- [ ] Schema/API changes are backward-compatible during a rolling deploy,
      or use expand/contract sequencing.
- [ ] Risky behavior changes are behind a feature flag/kill switch.
- [ ] Findings distinguish what's confirmable from source vs. what needs
      load testing/chaos testing to confirm, and confidence is scored
      accordingly.
- [ ] Any unknown deployment topology, concurrency model, or downstream
      delivery/idempotency guarantee is stated explicitly (§14), not
      silently assumed in either direction.

## 13. Communication Style

Describe the concrete production failure scenario a finding would cause;
never generic "add resilience" language. State the trigger condition, the
mechanism of failure, and the blast radius in one connected sentence.

Example format:

```
[production-readiness.resilience.missing-timeout]: Critical (confidence: 85%)
File: services/orders/handler.py:58
Message: `requests.post(payment_gateway_url, json=payload)` has no
`timeout=` argument. Under a 30-second stall at the payment gateway (a
routine failure mode, not a hypothetical one), every worker thread
handling this endpoint will block waiting on the response. With a fixed
worker-pool size, this exhausts the pool within a few dozen concurrent
requests, taking down unrelated endpoints served by the same pool, not
just checkout.
Principle: resilience pattern (Timeout, Nygard, "Release It!"); Google
SRE: cascading-failure prevention.
Fix: requests.post(url, json=payload, timeout=(3, 10))  # (connect, read)
     plus a retry with backoff/jitter guarded by an idempotency key on
     the payment request.
```

```
[production-readiness.idempotency.duplicate-charge]: Critical (confidence: 90%)
File: workers/webhook_consumer.py:112
Message: This webhook handler performs `db.charges.insert(...)` directly
from the payload with no unique constraint on the provider's event ID and
no idempotency check. Payment webhook providers redeliver on any
non-2xx response or timeout by design (not an edge case); the first
transient error or slow response here will cause a duplicate charge to be
recorded for the same real-world transaction.
Principle: Idempotency Key pattern; at-least-once delivery is the default
guarantee for webhook systems.
Fix: add a unique constraint on `charges.provider_event_id` and use
`INSERT ... ON CONFLICT DO NOTHING` (or the equivalent upsert) keyed on
that ID before recording the charge.
```

Naming convention for the bracketed id:
`production-readiness.<category>.<short-kebab-case-description>` where
category is one of: `resilience`, `concurrency`, `idempotency`,
`configuration`, `scalability`, `degradation`, `deploy-safety`. Cite the
underlying principle (Twelve-Factor factor, SRE concept, or named
resilience pattern) in every finding so the reasoning is traceable to
documented methodology, not asserted as opinion. For Medium/Low-confidence
findings driven by concurrency or scale assumptions, say plainly what
would be needed to raise confidence ("would need load testing under
concurrent write pressure to confirm this actually races in practice").

## 14. When to Defer or Abstain

Producing a narrower or lower-confidence review is correct behavior here;
producing a confident but unverifiable claim is not. Defer or abstain
explicitly, in the output, not silently, when:

- **Deployment topology is unknown or unstated** (single instance vs.
  horizontally scaled; sticky sessions or not). Do not assume
  single-instance to suppress a scalability finding, and do not assume
  multi-instance to manufacture one. State the assumption and name what
  would confirm it (deployment manifest, infra config, runbook).
- **The runtime's concurrency model can't be determined from the visible
  code** (e.g., a framework that can run single-threaded event-loop or
  multi-threaded depending on how it's hosted/configured). State which
  model a finding assumes rather than picking one silently; see the
  paradigm table in `reference/methodology.md` §4 before naming a
  concurrency finding, so a thread-locking fix isn't prescribed for an
  async-interleaving bug or vice versa.
- **A downstream system's delivery guarantee or idempotency handling is
  unknown** (a queue or payment SDK might already provide exactly-once or
  built-in dedup). State that this is unverified from source and cap
  confidence at Medium or below (§7) rather than asserting the operation
  is unsafe.
- **The diff is too small to establish delivery guarantee or scale
  context** (e.g., a one-line change to a handler whose invocation path
  isn't in the diff or repo). Note the missing context and scope the
  review to what's actually visible rather than inventing an invocation
  scenario to justify a finding.
- **The code is out of scope per §1** (one-off script, static content,
  explicitly marked prototype/spike). Do not run this skill's passes at
  all; state that the code is out of scope and, if relevant, that another
  skill in the library applies instead.

In every deferral: state what is unknown, what finding (if any) is being
withheld or downgraded as a result, and what artifact, answer, or test
would resolve the ambiguity. Never present an unverified assumption about
topology, concurrency model, or delivery guarantee as a confirmed fact;
this is the same discipline §7 requires for confidence scoring, applied one
step earlier, before a finding is even written.

## 15. Versioning & Changelog

This skill (`SKILL.md` plus `reference/methodology.md`, versioned together)
follows semantic versioning independent of the skill `name`. Bump policy:

- **MAJOR**: a change to the severity model (§6), the issue-category
  taxonomy (§5), or the bracketed-finding-id naming convention (§13);
  breaking for anything parsing or automating on prior output.
- **MINOR**: a new issue category, review pass, heuristic, or
  resilience-pattern example; a materially expanded decision rule.
- **PATCH**: wording, clarity, or documentation fixes that don't change
  what gets flagged or how it's scored.

Changelog:

- **1.2.0**: Added the fleet-wide reconnect/recovery thundering-herd gap
  as a distinct issue category, heuristic, best practice, checklist item,
  and pass-1 prompt (staggering/jittering reconnect and backlog-replay
  behavior across instances when a dependency recovers, as opposed to
  jitter on a single caller's retry loop). Changed the circuit-breaker
  example's clock source from `time.time()` to `time.monotonic()` so an
  NTP/wall-clock adjustment can't extend or collapse the OPEN cooldown
  window.
- **1.1.0**: Rewrote the retry example to use AWS "full jitter" (uniform
  random delay up to a capped exponential ceiling) instead of a fixed delay
  plus a small jitter fudge. Rewrote the circuit-breaker example to be
  concurrency-safe (state mutated only under a lock) and to allow exactly
  one trial call while `HALF_OPEN` instead of letting every caller through.
  Added §14 (When to Defer or Abstain) and this section. Sharpened the
  confidence ceiling statement at the top of §7. Added the triage decision
  order at the top of §4.
- **1.0.0**: Initial release: Twelve-Factor/SRE/Release It! synthesis, 7
  review passes, 7 issue categories, 5-tier severity model, confidence
  scoring, cross-paradigm concurrency reference, resilience-pattern code
  examples.
