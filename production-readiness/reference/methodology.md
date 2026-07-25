# Production-Readiness Methodology: Reference

Version: tracks `SKILL.md` §15 (Versioning & Changelog); this document and
`SKILL.md` are versioned as one unit; a change to either that alters what
gets flagged or how a pattern example is written bumps the version in
`SKILL.md` §15.

This document supports `../SKILL.md` with deeper background on the
methodologies this skill synthesizes. Unlike the reference documents for
`structural-pattern-analysis`, `semantic-security-analysis`, and `credential-exposure-analysis`, which reverse-engineer a single
commercial product, this document summarizes **public, citable
methodology**: the Twelve-Factor App, the Google SRE book, and the
resilience-pattern literature. These are primary sources, not
reverse-engineered inferences, and are cited directly below without
"unverified" caveats.

## 1. The Twelve-Factor App: factor-by-factor review relevance

Source: https://12factor.net (Adam Wiggins, Heroku, 2011–present).

| # | Factor | Review relevance |
|---|---|---|
| I | **Codebase**: one codebase tracked in revision control, many deploys | Multiple divergent copies of the same service (forked/vendored rather than shared) are a readiness smell; deploys drift and fixes don't propagate. Review for shared code being duplicated instead of imported/packaged. |
| II | **Dependencies**: explicitly declare and isolate dependencies | Flag implicit reliance on system-level packages/tools not declared in the manifest/lockfile; flag missing lockfiles (non-reproducible builds are a deploy-safety risk). |
| III | **Config**: store config in the environment | The core check for the configuration/environment-parity pass: no environment-specific literal (URL, credential, region, feature toggle) should be hardcoded; config must be strictly separable from code with no rebuild required to change it. |
| IV | **Backing services**: treat backing services as attached resources | A database, cache, queue, or third-party API should be swappable via config alone (e.g., pointing to a different DB URL) with no code change. Review for hardcoded assumptions that a *specific* backing service instance is reachable (e.g., a hardcoded internal hostname instead of a config-driven endpoint). |
| V | **Build, release, run**: strictly separate build and run stages | Flag code that mutates its own configuration/build artifacts at runtime, or a release process that allows a running instance to diverge from what was actually built/tested. Relevant to rollback safety: a "release" must be a fixed, addressable artifact you can roll back to. |
| VI | **Processes**: execute the app as one or more stateless processes | Directly the scalability-assumption pass: any state that must persist across requests belongs in a backing store (DB, cache, session store), not in memory or on local disk. In-memory session data, local-disk-only file writes, and in-process "sticky" caches used as sources of truth all violate this factor. |
| VII | **Port binding**: export services via port binding, self-contained | Less code-review-relevant directly, but flag services that assume they are always run behind a specific injected web server/container rather than being self-contained; makes local repro and rollback harder. |
| VIII | **Concurrency**: scale out via the process model | The service should scale horizontally by adding stateless process instances. Anything that assumes a single process (in-process job scheduler, in-memory rate limiter, singleton background thread) undermines this and is a scalability-assumption finding. |
| IX | **Disposability**: maximize robustness with fast startup and graceful shutdown | Directly the graceful-shutdown heuristic: fast startup, and a clean shutdown that handles `SIGTERM`, stops accepting new work, and finishes or safely aborts in-flight work. Crash-only design (safe to kill at any time and recover) is the more robust end of this spectrum for background jobs. |
| X | **Dev/prod parity**: keep development, staging, and production as similar as possible | Different backing-service versions/types between dev and prod (e.g., SQLite locally, Postgres in prod) or "it works because staging is configured differently" are readiness smells; the same code path should run in all environments, differing only by factor III config. |
| XI | **Logs**: treat logs as event streams | A service should write logs as an unbuffered stream to stdout/stderr and let the execution environment aggregate them, not manage log files/rotation itself. Relevant to operational readiness: hardcoded log-file paths or in-process log rotation logic is a smell in a containerized/multi-instance deploy. |
| XII | **Admin processes**: run admin/management tasks as one-off processes | One-off tasks (migrations, console, data repair scripts) should run in an identical environment/codebase to the main app, using the same dependency/config mechanism, not a separately maintained ad hoc script that can drift from the deployed code. |

## 2. Google SRE book: concepts used by this skill

Source: *Site Reliability Engineering* (Beyer, Jones, Petoff, Murphy, eds.),
Google, freely available at https://sre.google/sre-book/table-of-contents/.

- **Error budgets** (Ch. 3, "Embracing Risk"). Reliability is not "as high
  as possible"; it is targeted against an agreed SLO, and the gap between
  100% and the SLO is the error budget: an explicit allowance for risk that
  funds the velocity of shipping new features/changes. Review relevance:
  a change that meaningfully raises the risk of consuming the error budget
  (removing a safety mechanism, skipping a feature flag on a risky change)
  should be flagged even if it doesn't introduce an obvious "bug," because
  it changes the reliability risk posture of the service.
- **Eliminating toil and automating operational work** (Ch. 5). Manual,
  repetitive operational intervention required to keep a system running
  (manual restarts, manual cleanup jobs) is itself a readiness gap; review
  for code that requires an undocumented manual step to recover from a
  routine failure.
- **Graceful degradation over binary failure** (Ch. 21/22, "Handling
  Overload," "Addressing Cascading Failures"). A system under load or
  partial dependency failure should degrade a non-critical feature (serve
  cached/stale data, skip an enrichment call, shed low-priority load)
  rather than fail the entire request. The book's cascading-failure
  chapter specifically documents how a slow/failing dependency without
  isolation (no timeout, no bulkhead) can exhaust a shared resource pool
  and take down unrelated functionality; this is the direct basis for
  this skill's "blast radius" severity factor and the missing-
  timeout/missing-bulkhead issue categories. The same chapter's discussion
  of recovery also covers the inverse case: a fleet that all
  reconnect/reinitialize/replay backlog the instant a dependency comes
  back can re-trip the very outage it just recovered from; the basis for
  this skill's reconnect/recovery thundering-herd issue category.
- **The hierarchy of reliability** (Ch. 3, the "Dickerson hierarchy" figure).
  From foundational to advanced: Monitoring → Incident Response → Postmortem/
  Root-Cause Analysis → Testing & Release Procedures → Capacity Planning →
  Development → Product. The lower layers must be solid before the higher
  layers matter; a service with no monitoring or incident-response path
  cannot be made reliable purely by more careful development practice.
  Review relevance: when a change touches a service with weak foundational
  layers (no alerting on the failure mode being introduced, no rollback
  procedure), flag that gap alongside the code-level finding; a
  technically-correct resilience pattern is undermined if nobody would
  notice it firing or failing.
- **Testing for reliability / release engineering practices** (Ch. 17, 8).
  Canarying, staged rollouts, and automated rollback are treated as core
  reliability practices, not optional extras; directly underpins this
  skill's deploy/rollback-safety pass and feature-flag issue category.

## 3. Resilience-pattern reference table

| Pattern | When to use | Code-shape example |
|---|---|---|
| **Timeout** | On every call to a resource that can stall (network, DB, disk, lock acquisition). Prevents an unbounded wait from tying up a thread/connection/goroutine indefinitely. | ```python\nresp = requests.get(url, timeout=(3, 10))  # (connect, read)\n``` ```go\nctx, cancel := context.WithTimeout(ctx, 5*time.Second)\ndefer cancel()\nresp, err := client.Do(req.WithContext(ctx))\n``` |
| **Retry with backoff + jitter** | For calls to a dependency with transient, self-correcting failure modes (brief network blips, momentary overload) where the operation is idempotent or protected by a dedup mechanism. Never for non-idempotent operations without a safeguard. | ```python\nfor attempt in range(max_attempts):\n    try:\n        return call()\n    except Transient:\n        if attempt == max_attempts - 1:\n            raise\n        # "Full jitter" per AWS's exponential-backoff-and-jitter post: sleep\n        # a random amount between 0 and the capped exponential ceiling, not\n        # a fixed delay plus a small jitter fudge; that variant still lets\n        # a correlated wave of callers retry in a near-lockstep band.\n        ceiling = min(max_delay, base_delay * (2 ** attempt))\n        time.sleep(random.uniform(0, ceiling))\n``` |
| **Circuit Breaker** | In front of a dependency whose *sustained* failure should stop being retried and instead fail fast, to protect both the caller (stop wasting resources/latency on a known-down dependency) and the callee (stop hammering a struggling service with retries, which worsens the outage). Origin: Michael Nygard, *Release It!: Design and Deploy Production-Ready Software* (Pragmatic Bookshelf, 2007/2018), Ch. "Stability Patterns." | ```python\nimport threading\nimport time\n\nclass CircuitBreaker:\n    """CLOSED -> OPEN after `threshold` consecutive failures.\n    OPEN -> HALF_OPEN after `cooldown` seconds.\n    HALF_OPEN allows exactly ONE trial call; success -> CLOSED,\n    failure -> OPEN again. State is mutated only under `_lock`; a\n    circuit breaker that isn\'t itself concurrency-safe (or that lets\n    every caller pile into HALF_OPEN at once) reintroduces the exact\n    race/thundering-herd bug this pattern exists to prevent.\n    """\n    def __init__(self, threshold, cooldown):\n        self.threshold = threshold\n        self.cooldown = cooldown\n        self.failures = 0\n        self.state = "CLOSED"\n        self.open_until = 0.0\n        self._lock = threading.Lock()\n        self._half_open_trial_in_flight = False\n\n    def call(self, fn, *args):\n        with self._lock:\n            if self.state == "OPEN":\n                if time.monotonic() < self.open_until:\n                    raise CircuitOpenError()\n                self.state = "HALF_OPEN"\n                self._half_open_trial_in_flight = False\n            if self.state == "HALF_OPEN":\n                if self._half_open_trial_in_flight:\n                    raise CircuitOpenError()  # one trial at a time\n                self._half_open_trial_in_flight = True\n\n        try:\n            result = fn(*args)\n        except Exception:\n            with self._lock:\n                self.failures += 1\n                self._half_open_trial_in_flight = False\n                if self.state == "HALF_OPEN" or self.failures >= self.threshold:\n                    self.state = "OPEN"\n                    self.open_until = time.monotonic() + self.cooldown\n            raise\n        else:\n            with self._lock:\n                self.failures = 0\n                self.state = "CLOSED"\n                self._half_open_trial_in_flight = False\n            return result\n``` |
| **Bulkhead** | Whenever multiple features/callers share a resource pool (thread pool, connection pool, semaphore) and one dependency's failure/slowness should not be able to exhaust capacity needed by unrelated functionality. Named for ship-hull compartments that keep one breach from sinking the whole vessel (also from *Release It!*). | ```python\n# Separate, bounded pools per dependency instead of one shared pool\npayment_pool = ThreadPoolExecutor(max_workers=10)\nenrichment_pool = ThreadPoolExecutor(max_workers=5)\n# A stall in enrichment_pool cannot starve payment_pool\n``` |
| **Idempotency Key** | Any operation with a side effect (charge, order creation, email send, write) that can be invoked more than once for the same logical request: at-least-once queues/webhooks, client-side retries, dual-write recovery paths. | ```sql\nCREATE UNIQUE INDEX ux_charges_event_id ON charges (provider_event_id);\n```\n```python\ndef handle_webhook(event):\n    db.execute(\n        "INSERT INTO charges (provider_event_id, amount) VALUES (%s, %s) "\n        "ON CONFLICT (provider_event_id) DO NOTHING",\n        (event.id, event.amount),\n    )\n``` |

Sources: Timeout/Retry/Circuit Breaker/Bulkhead are documented as core
stability patterns in Michael Nygard, *Release It!: Design and Deploy
Production-Ready Software*, 2nd ed. (Pragmatic Bookshelf, 2018), the
originating reference for "circuit breaker" as a software pattern. The
same pattern set is reinforced in the AWS Well-Architected Framework,
Reliability Pillar (https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
and the Azure Well-Architected Framework, Reliability pillar
(https://learn.microsoft.com/en-us/azure/well-architected/reliability/).
Retry-with-jitter specifically is documented in AWS's own architecture
blog, "Exponential Backoff And Jitter" (https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).

## 4. Concurrency-anti-pattern → fix table, across paradigms

| Paradigm | Anti-pattern | Fix |
|---|---|---|
| **Thread-based (shared memory)** | Unsynchronized read-modify-write on shared state (`counter += 1` from multiple threads); not atomic, lost updates under interleaving. | Use a language-provided atomic type (`AtomicInteger`, `atomic.AddInt64`) or protect the critical section with a mutex/lock; keep the critical section as small as possible. |
| **Thread-based** | Locks acquired in inconsistent order across two or more code paths (thread A: lock X then Y; thread B: lock Y then X); classic deadlock. | Establish and enforce a single global lock-acquisition ordering (e.g., always by object ID or a fixed hierarchy); alternatively use a single coarser lock, or lock-free/try-lock-with-timeout-and-backoff patterns. |
| **Thread-based** | A lock held while making a blocking call to an external system (network, disk); holds up every other thread waiting on that lock for the duration of the stall. | Do the blocking I/O outside the critical section; hold the lock only around the in-memory state mutation. |
| **Async/event-loop (single-threaded concurrency)** | Awaiting inside a supposedly-atomic sequence of operations, allowing another task to interleave and observe/mutate shared state between the `await` points ("logical race" even without OS threads). | Treat every `await`/yield point as a potential interruption; guard the whole read-modify-write sequence with an async-aware lock (e.g., `asyncio.Lock`) if another task can run the same sequence concurrently. |
| **Async/event-loop** | A "fire-and-forget" task spawned without tracking, whose failure is silently swallowed and whose effect on shared state is never awaited/joined. | Track spawned tasks explicitly; await or supervise them; propagate/report exceptions instead of letting them vanish. |
| **Actor-model / message-passing** | Sharing mutable state directly between actors (passing a mutable object reference rather than an immutable message/copy), reintroducing races the actor model is meant to prevent. | Pass immutable messages/copies between actors; keep all mutable state private to a single actor and route all changes through that actor's mailbox (single-writer principle). |
| **Actor-model** | Unbounded mailbox growth when a slow actor can't keep up with its senders (a form of unbounded-queue anti-pattern applied to actors). | Bound the mailbox size and apply backpressure (block/reject/drop-oldest with a defined policy) once it fills, rather than letting it grow without limit. |
| **Cross-paradigm** | Double-checked/"optimistic" state checks with a gap between check and act (check-then-act race, a.k.a. TOCTOU); e.g., "if not exists, then create" without atomicity. | Use an atomic check-and-set primitive (DB unique constraint + `ON CONFLICT`, compare-and-swap, a single atomic API call) instead of separate check and act steps. |

## 5. Sources

- The Twelve-Factor App: https://12factor.net (Adam Wiggins / Heroku).
- *Site Reliability Engineering* (Google SRE Book): https://sre.google/sre-book/table-of-contents/, specifically Ch. 3 "Embracing Risk" (error budgets, hierarchy of reliability), Ch. 21 "Handling Overload," Ch. 22 "Addressing Cascading Failures," Ch. 17 "Testing for Reliability," and Ch. 8 "Release Engineering."
- Michael T. Nygard, *Release It!: Design and Deploy Production-Ready Software*, 2nd ed. (Pragmatic Bookshelf, 2018): origin of the Circuit Breaker and Bulkhead patterns as named software stability patterns.
- AWS Well-Architected Framework, Reliability Pillar: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html
- AWS Architecture Blog, "Exponential Backoff And Jitter": https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
- Microsoft Azure Well-Architected Framework, Reliability pillar: https://learn.microsoft.com/en-us/azure/well-architected/reliability/
