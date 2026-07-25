---
name: testing-strategy
description: Reviews test quality and testing strategy in a diff (coverage-vs-quality distinction, test-pyramid/testing-trophy shape, test-theater detection, mutation-testing-style reasoning applied manually, fuzzing/property-based-testing gaps on parsing and boundary code, flaky-test patterns, and missing regression tests for bug fixes). Use as a review lens on existing or newly-added tests, not to generate tests.
---

# Testing Strategy Review

**Skill Version:** 1.0.0. See §14 for the changelog.

## 1. Purpose

This skill reviews whether the tests in a diff actually verify what they claim to verify, not whether tests exist, and not writing new tests for the author. A codebase can carry 90%+ line coverage and still ship regressions because the tests that produce that number execute code without asserting anything meaningful about its behavior ("test theater"). This skill catches that gap.

**Relationship to multi-pass verification (`multi-pass-verification` skill, §3 "Tests check" and §5 "Test coverage gaps") and to dedicated test-generation tooling generally:** The multi-pass verification review pass asks a binary, presence-level question, "was a test added or updated for this behavioral change?", and a dedicated test-generation tool goes further and *writes* tests to close a coverage gap it identifies, iterating against the target code until the generated test passes and adds coverage. This skill starts one level downstream of both: assume the presence check already happened (or run it as a first-pass filter, §3 Step 0) and instead ask the harder question: given that a test exists and executes the changed code, does it actually pin down correct behavior, or would it keep passing under a broken implementation? This skill produces findings and recommended test shapes (what a good test would assert, what edge case it should cover); it does not author full test files, run a test runner, or optimize toward a coverage percentage target. If the user wants tests generated, redirect to a dedicated test-generation tool or normal implementation work; don't force this skill into an authoring role it isn't scoped for (see "Out of scope" immediately below, per the "does this diff's tests prove anything" framing this skill exists to answer).

**Use this skill when**: a diff adds or modifies tests, a diff adds behavior with no accompanying test change (flag the gap, then evaluate whatever tests do exist), a diff fixes a bug (check for a regression test), or a diff touches input-parsing/deserialization/protocol-handling code (check for fuzz/property-based coverage specifically).

**Out of scope**: generating new test files or test bodies from scratch (that's a test-generation tool's job); running a real mutation-testing tool, real fuzzer, or coverage instrumentation (this skill reasons about what *would* happen under those tools without executing them; see §8's manual-mutation prompt); judging whether a feature is well-designed or secure (defer to `production-readiness`, `structural-pattern-analysis`, `semantic-security-analysis`, or the relevant domain skill for that).

## 2. Philosophy

- **Coverage is a proxy, not a target.** Line/branch coverage percentage measures whether code executed during a test run, not whether the test run would fail if the code were wrong. A codebase can be 100% covered and 0% verified. Treat coverage numbers as a starting point for "what wasn't touched at all" and nothing more.
- **A test's job is to fail when the code is wrong.** The only question that matters for any given test is: is there a plausible bug this test would catch? If the answer is "none that we can identify," the test is decoration, not verification, regardless of how confidently it's named or how green it renders in CI.
- **The pyramid/trophy shape is a risk signal, not dogma.** Classic test-pyramid guidance (many fast unit tests, fewer integration tests, few slow E2E tests) and the newer "testing trophy" (weight toward integration tests for glue-heavy, highly-mocked systems) disagree on the *ideal* ratio, but both agree on the underlying principle this skill enforces: match test speed/cost to the risk and layer being verified. Don't defend one canonical ratio; ask whether *this* change picked the cheapest layer that would actually catch the failure mode it's protecting against.
- **Mutation testing is a way of thinking, not just a tool.** Even without running Stryker/PIT/mutmut, a reviewer can apply the same discipline by hand: mentally flip a conditional, shift a boundary by one, or swap a comparison operator in the code under test, and ask whether the existing tests would go red. If the honest answer is "no, they'd stay green," the test suite has a real gap regardless of its coverage number.
- **Untested parsers and protocol handlers are a distinct, higher-risk category.** Hand-written example-based tests reliably miss the edge cases that break parsers: malformed input, boundary lengths, unexpected encodings, adversarial structure. This is precisely the class of code fuzzing and property-based testing were built for; its absence on this kind of code is a more pointed finding than "no fuzz test anywhere."
- **Every bug fix is an admission that the suite had a hole.** A diff that fixes a bug without adding a test that would have caught it on the old code leaves that exact hole open for the next person to fall into. This is the single highest-signal, easiest-to-verify finding this skill produces.
- **This is a review lens, not a test-generation tool.** State the gap and the shape of a good test; don't author full test suites as a substitute for the author closing the gap themselves, and don't treat "no tests were added" alone as sufficient analysis without judging what's already there.

## 3. Review Workflow

Work through these passes in order.

### Step 0: Presence check
Does the diff change behavior with no test delta at all? If so, flag it as a gap (per the multi-pass-verification presence-level check) and proceed to evaluate whatever tests *do* exist in the surrounding file; a missing-test finding doesn't excuse skipping quality review of adjacent/existing tests the diff touches or should have touched.

### Step 1: Test-theater sweep
For every test added or modified in the diff, ask: if the implementation under test were subtly wrong, would this test fail? Look specifically for (see §9 for the full smell list): assertions that only check "no exception was thrown," tautological assertions that compare a value to itself or to a mocked return value with no independent expectation, tests with no assertion at all, and tests that exercise a code path but assert only on an unrelated side effect (e.g., a log call) rather than the actual output.

### Step 2: Pyramid/trophy shape check
For the behavior this diff introduces or changes, identify the cheapest test layer that could actually catch the failure modes at risk. Is a new E2E/UI test covering something a unit test would verify in milliseconds with equal confidence? Is a unit test with every collaborator mocked standing in for coverage of a real integration boundary (e.g., an actual DB query, a real serialization round-trip) that nothing exercises unmocked? Flag mismatches in either direction; over-invested slow tests and under-invested integration boundaries are both findings.

### Step 3: Manual mutation pass
For the core logic changed in the diff (a conditional, a boundary comparison, an arithmetic operation, a loop bound), mentally apply 2-3 targeted mutations (see §8's prompt) and check whether an existing or added test would catch each one. Report any mutation that survives (i.e., no test would catch it) as a concrete coverage-quality gap, naming the exact mutation.

### Step 4: Fuzz/property-based test applicability check
If the diff touches input parsing, deserialization, protocol/wire-format handling, or any function whose contract is "accept structured external input and produce structured output," check whether the change relies solely on hand-picked example inputs. If so, flag the absence of a fuzz target or property-based test as a distinct finding; this is a higher bar than the general test-theater check, reserved for this specific code shape.

### Step 5: Flaky-test pattern scan
Scan added/modified tests for the concrete flakiness smells in §9 (time-dependence, order-dependence, unseeded randomness, live network/external calls, shared mutable fixtures). A test that is theoretically correct but non-deterministic is its own category of problem distinct from test theater; it erodes trust in the whole suite over time.

### Step 6: Regression-test discipline check
If the diff is (or contains) a bug fix, confirm a new or modified test exists that: (a) would fail against the pre-fix code, and (b) passes against the post-fix code. If no such test exists, this is the single most load-bearing finding this skill produces; flag it explicitly and describe the test that would close the hole (see §13's worked example).

## 4. Decision Framework

For every candidate finding, ask in order:
1. **Is this test new-to-the-diff, or pre-existing?** Don't relitigate a pre-existing test's quality unless the diff modifies it or the diff's new behavior now depends on it for coverage.
2. **Would a plausible, realistic bug survive this test?** Not a contrived adversarial bug, the kind of mistake a competent engineer plausibly makes on this exact code (off-by-one, negated condition, wrong default, swapped argument order). If yes, that's the finding; state the specific mutation.
3. **Is the missing layer actually cheaper and equally reliable?** Before flagging pyramid-shape mismatches, confirm the cheaper layer (unit vs. integration vs. E2E) would truly catch the same failure with equal confidence; some behaviors (real serialization, real auth middleware, real DB constraints) are best verified at the layer where they're real, not mocked away.
4. **Is this code actually parser/protocol-shaped?** Reserve the fuzz-gap finding for genuine external-input-boundary code, not for internal business logic that happens to branch a lot; don't inflate every branchy function into a "needs fuzzing" finding.
5. **Is the flakiness pattern actually nondeterministic, or does it just look suspicious?** A `sleep()` in a test isn't automatically flaky if it's bounded and generous relative to the operation; the finding is about genuine race/timing/order/randomness dependence, not every use of time-related code.
6. **What's the confidence?** (§7) A test-theater claim about a test you can read in full is high confidence; a pyramid-shape claim that depends on the team's actual CI runtime budget or flake rate is lower confidence; say so.
7. **Does the diff already contain the regression test?** For bug fixes, verify by reading the test, not by assuming a nearby test file change satisfies the requirement; a test can be added in the same diff and still not actually reproduce the original bug.

## 5. Issue Categories

- **Test theater**: a test executes code but does not meaningfully assert on its behavior: no assertions, tautological assertions, assertion only on "didn't throw," assertion only on an incidental side effect instead of the actual contract.
- **Coverage-quality gap (manual mutation survivor)**: a specific, plausible code mutation (boundary shift, negated conditional, off-by-one, swapped comparison) that no existing or added test would catch.
- **Pyramid/trophy shape mismatch**: disproportionately many slow/expensive tests (E2E, full-stack) covering something a unit test could verify as reliably and far faster; or, in the other direction, a real integration boundary (DB, network, serialization) covered only by tests that mock every collaborator, leaving the boundary itself unverified.
- **Missing fuzz/property-based coverage**: input-parsing, deserialization, or protocol-handling code changed or added with only hand-picked example-based tests and no fuzz target or property-based test, despite being exactly the code shape where hand-written examples systematically miss edge cases.
- **Flaky-test pattern**: time-dependent assertions without clock mocking/injection, order-dependent test state (tests that only pass in a specific run order or share mutable module/class state), unseeded randomness, live network/external-service calls inside a unit test, shared mutable fixtures reused across tests without reset/isolation.
- **Missing regression test**: a bug fix in the diff with no test that fails on the pre-fix code and passes on the post-fix code.
- **Missing test entirely**: a behavioral change with zero test delta (the Step 0 presence check; distinct from and prerequisite to all quality findings above).

## 6. Severity Definitions

- **Critical**: a bug-fix diff ships with no regression test for a defect that already reached (or was heading to) production impact, or a test-theater pattern masks a security- or data-integrity-relevant code path as "covered" when it verifies nothing. The absence actively misleads the team into believing risk was retired when it wasn't.
- **High**: a coverage-quality gap where a realistic, easy-to-make mutation would survive undetected in core business logic; or missing fuzz coverage on a genuinely external-facing parser/deserializer.
- **Medium**: a pyramid/trophy shape mismatch with real cost implications (slow, flaky-prone E2E tests standing in for unit-testable logic; or a real integration boundary fully mocked with no unmocked check anywhere in the suite); a flaky-test pattern with a plausible near-term failure mode.
- **Low**: a test-theater instance on low-risk/cosmetic code, or a flakiness pattern that is theoretically present but has a very low realistic trigger rate given current test scale.
- **Informational**: a forward-looking suggestion (e.g., "this would be a good candidate for a property-based test as this function grows more input variants") with no current defect.

## 7. Confidence Scoring

- **High confidence**: directly verifiable by reading the test body: "this test has no assertion," "this mutation is caught by no visible test," "this bug-fix diff has no new test." State as fact.
- **Medium confidence**: depends on context not fully visible in the diff (e.g., whether a mocked collaborator's behavior is verified elsewhere in the suite, whether a "flaky-looking" pattern has actually caused observed CI flakiness, whether the team's CI runtime budget makes an E2E-heavy shape actually a problem in practice). Hedge explicitly: "this looks like test theater unless `assertCalledSuccessfully` is doing more than it appears, worth confirming."
- **Low confidence**: a hunch about shape or intent without enough visibility (e.g., guessing whether a slow E2E test was deliberately chosen for a compliance/audit reason). Frame as a question, not an assertion, or omit.

Mirror the multi-pass-verification-style importance score (1-10, weighing realism, severity if real, and actionability of the fix) and suppress anything below a "would a competent reviewer actually raise this in person" bar. An empty finding list, "tests here genuinely verify behavior," is a valid, sometimes correct output.

## 8. Review Prompts

**A. Test-theater sweep**
```
For each test added or modified in this diff, answer: if the implementation
under test were subtly wrong, would this test fail? Flag any test with no
assertion, an assertion that only checks "no exception thrown," a
tautological assertion (comparing a value to itself or to what a mock was
told to return), or an assertion on an incidental side effect instead of
the function's actual contract.
```

**B. Manual mutation prompt (core heuristic)**
```
Take the core logic changed in this diff. Mentally apply each of these
mutations one at a time to the code under test, without changing the test
file:
  1. Shift a boundary condition by one (< becomes <=, or vice versa; a
     range endpoint off by one).
  2. Negate a conditional (if (x) becomes if (!x), or flip a comparison
     operator, e.g. > to <).
  3. Change a default/fallback value to a different plausible wrong value.
For each mutation, would any existing or newly added test in this diff go
red? If a mutation would survive undetected (all tests would still pass),
name the exact mutation and the specific test gap that lets it through.
```

**C. Pyramid/trophy shape check**
```
For the behavior this diff adds or changes, name the cheapest test layer
(unit / integration / E2E) that would catch its realistic failure modes
with equal confidence to what's actually been added. Flag if the diff adds
a slow/expensive test for something a unit test could verify as reliably,
or if it adds only fully-mocked unit tests for a real integration boundary
(DB query, network call, serialization round-trip) that nothing in the
suite exercises unmocked.
```

**D. Fuzz/property-based applicability check**
```
Does this diff add or modify code that parses, deserializes, or otherwise
processes structured external input (file formats, network protocols,
user-supplied structured data)? If so, does the diff rely solely on
hand-picked example inputs? If yes, flag the absence of a fuzz target or
property-based test, and describe the invariant or property such a test
would check (e.g., "round-trip encode/decode should be idempotent" or
"parser should never panic/crash on arbitrary byte input, only return an
error").
```

**E. Flaky-test pattern scan**
```
Scan added/modified tests for: assertions depending on wall-clock time
without mocking/injecting the clock; tests that only pass in a specific
execution order or that mutate shared module/class-level state; use of
unseeded randomness; live network or external-service calls inside what
is meant to be a unit test; fixtures shared across tests without reset
between runs. Name the specific pattern and the realistic failure
scenario (e.g., "this will fail once a month when it runs within 50ms of
midnight UTC").
```

**F. Regression-test discipline check**
```
If this diff fixes a bug, identify the new or modified test that would
have failed against the pre-fix code and now passes against the post-fix
code. If no such test exists, describe concretely what a regression test
for this bug would assert, and confirm explicitly that no such test is
present in the diff.
```

## 9. Heuristics: Concrete Smells to Scan For

**Test-theater smells:**
- A test function body with no `assert`/`expect`/`should` call at all; it only calls the code under test and lets the runner mark it "passed" by virtue of not throwing.
- `assertDoesNotThrow` / `expect(fn).not.toThrow()` used as the *only* check on a function whose contract is to compute or return a specific value, not merely "not crash."
- An assertion comparing a mock's configured return value back to itself (`mockRepo.save.mockResolvedValue(x); ...; expect(result).toBe(x)` where `x` never passed through any real logic).
- Assertions on `console.log`/logger calls, internal call counts, or other incidental side effects, standing in for an assertion on the actual documented output or externally observable behavior.
- Snapshot tests approved/updated in the same diff that introduced the behavior change being tested; the snapshot now encodes whatever the new code does, verifying nothing about whether that's *correct*.
- A test named for a specific edge case (`test_handles_empty_input`) whose body doesn't actually construct that edge case, or whose assertion would pass regardless of how the edge case was handled.

**Pyramid/trophy shape smells:**
- A new browser/E2E test added to verify pure computation, validation, or formatting logic with no UI or cross-service interaction involved.
- A "unit test" that mocks every single collaborator of a function whose entire job is to coordinate those collaborators (a thin orchestration layer), leaving nothing in the suite that verifies the collaborators actually work together.
- Zero tests anywhere in the suite that exercise a real (non-mocked) instance of a serialization/deserialization round-trip, a real DB query against a real schema (even a test DB), or a real HTTP call to an internal test double; everything is mocked, all the way down.

**Missing-fuzz-target smells:**
- A new or modified parser, deserializer, decoder, or protocol-message handler with tests covering only a handful of hand-picked "normal" and maybe one "invalid" input, with no generative/randomized input coverage.
- Input-validation code for a wire format, config file format, or API payload schema where the tests never attempt malformed length fields, truncated input, deeply nested/recursive structures, or unexpected type coercion.
- A round-trip function (encode/decode, serialize/deserialize) with no property test asserting `decode(encode(x)) == x` across a range of generated inputs.

**Flaky-test smells:**
- `new Date()` / `time.Now()` used directly inside test assertions instead of an injected/mocked clock.
- Tests that pass only when run in file/declaration order because they mutate shared module-level or class-level state and depend on a previous test's side effect.
- `Math.random()` / unseeded RNG calls feeding into assertions without a fixed seed.
- A unit test that makes a real HTTP call to a live third-party service or the public internet rather than a stub/mock.
- A shared fixture (DB row, temp file, in-memory singleton) reused across multiple tests with no `beforeEach`/`setUp` reset, so test order or partial suite runs change outcomes.
- Fixed short `sleep()`/timeout values racing against genuinely async work, rather than polling/waiting on the actual condition.

## 10. False-Positive Reduction

- **Don't flag mocking itself as theater.** Mocking a collaborator is normal and correct when the test's job is to verify *this* unit's logic in isolation; the finding is reserved for tests where the mock is configured to return the exact value the assertion then checks for, producing a tautology, or where *no* test anywhere in the suite exercises the real collaborator.
- **Don't demand a fuzz target for every branchy function.** Reserve fuzz/property-test findings for genuine external-input boundaries (parsers, deserializers, protocol handlers); applying it to ordinary internal business logic dilutes the signal and invites the same "suggestion fatigue" this library's other skills guard against.
- **Don't treat every E2E test as pyramid-shape waste.** Some behaviors (auth flows, critical checkout paths, cross-service contracts) are legitimately worth a slow, high-fidelity test even though a unit test is cheaper; the finding is about *disproportion*, not about E2E tests existing at all.
- **Don't flag flakiness patterns already neutralized elsewhere.** If a test's clock dependency is injected via a test harness/fixture visible elsewhere in the repo, or randomness is seeded at a suite-wide level, don't re-flag the same pattern locally.
- **Confidence-gate shape and flakiness claims specifically.** Pyramid-shape and "this looks flaky" findings often depend on information outside the diff (actual CI flake history, actual runtime budget); cap these at Medium confidence by default and say so, per §7.
- **A missing test is one finding, not several.** Don't also list every quality sub-finding (theater, mutation-survivor, flaky-pattern) against a test that doesn't exist; Step 0's presence gap is the finding; the quality passes (Steps 1-5) apply to tests that exist.

## 11. Best Practices

- Write the assertion first, in words, before writing the test body: "this test should fail if X happens." If that sentence can't be completed concretely, the test isn't ready to write yet.
- For any bug fix, write the regression test against the pre-fix code first and confirm it fails, then apply the fix and confirm it passes; this is the only reliable way to know the test actually covers the bug (mirrors the core idea behind TDD's red-green cycle, applied narrowly to bug fixes).
- Periodically run a real mutation-testing tool (Stryker for JS/TS, PIT for JVM languages, mutmut for Python) on critical modules rather than relying solely on manual mutation review; this skill's manual pass is a heuristic for reasoning in-the-moment during code review, not a substitute for tooled mutation testing on a schedule.
- For any parser/deserializer/protocol handler, add at least one property-based or fuzz test (Hypothesis/fast-check for property-based testing; AFL, libFuzzer, or go-fuzz for coverage-guided fuzzing) alongside hand-written examples, not instead of them.
- Inject clocks, RNGs, and external clients as dependencies rather than reaching for global time/random/network APIs directly inside code under test; this is what makes deterministic, non-flaky unit tests possible in the first place.
- Match test layer to the failure mode being protected against: pure logic and validation belong in fast unit tests; real cross-service/cross-process contracts belong in integration tests; only user-journey-critical, cross-cutting flows justify E2E cost.
- Treat a rising flaky-test quarantine list as a leading indicator, not background noise; an accumulating pile of "known flaky, ignore" tests is a signal the suite's reliability is degrading, not a stable steady state.

## 12. Reusable Checklist

- [ ] Every behavioral change in the diff has a corresponding test change (Step 0); if not, flagged explicitly.
- [ ] Every new/modified test has at least one assertion tied to the function's actual documented output or observable behavior, not just "didn't throw," not a tautological mock-echo, not an incidental side effect.
- [ ] For the core logic changed, at least 2-3 manual mutations (boundary shift, negation, default-value swap) were tried against the test suite; any survivor is named explicitly.
- [ ] Test layer (unit/integration/E2E) matches the risk/failure-mode being verified; no disproportionate slow-test investment in unit-testable logic, and no real integration boundary left fully mocked.
- [ ] Any parsing/deserialization/protocol-handling code in the diff has fuzz or property-based coverage, or the gap is flagged by name.
- [ ] No added/modified test depends on unmocked wall-clock time, unseeded randomness, execution order, live network calls, or unreset shared fixtures.
- [ ] Any bug fix in the diff has a regression test that would fail on the pre-fix code and pass on the post-fix code; if absent, flagged as the highest-priority finding.
- [ ] Findings are confidence-scored; shape/flakiness claims that depend on out-of-diff context (CI history, runtime budget) are capped at Medium and say so.
- [ ] No fuzz-target demand on non-parser/protocol business logic; no theater flag on legitimate, non-tautological mocking.
- [ ] Empty findings list stated plainly when the tests genuinely verify behavior, not manufactured to look thorough.

## 13. Communication Style

- Lead with the specific test and the specific behavior it fails to verify; never a generic "add more tests" comment.
- Name the exact mutation, flakiness mechanism, or missing-property, not a vague category label.
- Always pair a finding with a concrete description of what a good test would assert (this skill critiques and prescribes shape; it does not author the full test).
- State confidence and severity per §6-7 so a reviewer can triage at a glance.
- Silence is valid: when tests genuinely verify behavior, say so plainly rather than manufacturing a nitpick.

**Worked example: bug-fix diff missing a regression test:**

```diff
 def get_discount(cart_total, tier):
-    if cart_total > 100:
+    if cart_total >= 100:
         return 0.10 if tier == "gold" else 0.05
     return 0.0
```

No test file is touched in this diff. Commit message: "Fix: $100 carts weren't getting the discount."

**Finding:**
```
[testing-strategy.regression.missing-test]: Critical (confidence: high)
File: pricing/discount.py:2 (diff has no accompanying test change)
Message: This diff fixes an off-by-one boundary bug (`>` to `>=`) but adds
no test. The old code is now completely unguarded: if someone
reintroduces `>` here in a future refactor, nothing in the suite will
catch it, and this exact customer-facing bug ($100 carts silently
getting no discount) will recur silently.
What a regression test would look like:
    def test_discount_applies_at_exact_hundred_dollar_threshold():
        assert get_discount(100, "gold") == 0.10   # fails on old `>` code
        assert get_discount(99.99, "gold") == 0.0   # boundary just below
        assert get_discount(100.01, "gold") == 0.10 # boundary just above
This test fails against the pre-fix code (100 > 100 is False) and passes
against the post-fix code (100 >= 100 is True), which is exactly the
property a regression test for this bug needs to have.
Fix: add the test above (or equivalent) in the same diff as the fix.
```

This illustrates the required shape: cite the exact line, state the concrete failure scenario the missing test leaves open, and hand the author a test that would have actually caught the original bug, not a generic "please add tests" comment.

## 14. Versioning & Changelog

This skill (`SKILL.md` plus `reference/methodology.md`, versioned together) follows semantic versioning independent of the skill `name`. Bump policy: **MAJOR** for a change to the severity model (§6), issue-category taxonomy (§5), or finding-id naming convention; **MINOR** for a new review pass, heuristic, or category; **PATCH** for wording/clarity fixes that don't change what gets flagged.

- **1.0.0**: Initial release: test-theater detection, pyramid/trophy shape review, manual mutation-testing reasoning pass, fuzz/property-based-test applicability check for parsing/protocol code, flaky-test pattern scan, missing-regression-test discipline check for bug fixes. Explicit non-overlap boundary stated against multi-pass-verification and dedicated test-generation tooling; this skill reviews and prescribes test shape, it does not author tests.
