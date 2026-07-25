# Testing Strategy: Reference & Methodology

This document expands on the citations and concepts summarized in `SKILL.md`, with honest flagging of where a specific claim is well-established public methodology versus where a precise citation is uncertain and should not be invented.

## 1. Test Pyramid

The "test pyramid" shape (many fast, cheap unit tests at the base; fewer, slower integration tests in the middle; a small number of end-to-end/UI tests at the top) is commonly attributed to Mike Cohn's *Succeed with Agile* (2009), which introduced a pyramid diagram contrasting unit, service, and UI test investment. It was popularized further and given wide industry visibility through Martin Fowler's writing (bliki entry "TestPyramid," martinfowler.com), which is the most commonly cited canonical reference in engineering-team practice today. The core claim is economic, not aesthetic: lower-level tests are faster, more deterministic, and cheaper to maintain, so the bulk of verification should happen at the cheapest layer capable of catching a given failure mode, reserving expensive, slow, flake-prone UI/E2E tests for the things only they can verify (real cross-system, real-browser behavior).

**Confidence note:** Cohn's origin attribution and Fowler's popularization are both well-documented and safe to cite by name. Exact publication details (page numbers, exact year of the bliki post) are not verified here; cite the concept and named sources, not a specific page/date.

## 2. Testing Trophy

The "testing trophy" is a reshaping of the pyramid proposed by Kent C. Dodds (creator of Testing Library), emphasizing integration tests as the largest layer rather than unit tests, on the reasoning that for many modern applications (especially UI-heavy, glue-heavy codebases with many small units wired together) integration-level tests give more confidence per test written, because unit tests that mock away every collaborator can pass while the actual wiring between units is broken. The trophy shape is: a small base of static analysis/linting, a larger layer of unit tests, an even larger layer of integration tests, and a small cap of E2E tests.

This skill does not take a side on pyramid-vs-trophy as globally "correct"; it treats both as documented, defensible shapes whose applicability depends on the system (a library with many pure, independently meaningful units suits a pyramid; an application dominated by wiring/orchestration and comparatively simple units suits a trophy). The review question this skill asks (§3 Step 2 in `SKILL.md`) is shape-agnostic: does the diff's test investment match the cheapest layer that would actually catch the failure modes at risk, given how this particular codebase is structured, not "does it match ratio X."

**Confidence note:** Attribution to Kent C. Dodds and the general trophy concept/shape is well-established and safe to cite by name; specific blog post title/date not verified here.

## 3. Mutation Testing

**Concept.** Mutation testing evaluates test-suite quality (not code coverage) by automatically generating many small syntactic variants ("mutants") of the code under test (flipping a comparison operator, changing a boundary condition, negating a conditional, altering a constant) and running the existing test suite against each mutant. A mutant that causes at least one test to fail is "killed" (the suite would have caught that bug); a mutant that causes no test to fail is a "survivor": direct evidence that the suite would not catch that specific class of real bug. The resulting "mutation score" (percentage of mutants killed) is a substantially stronger quality signal than line/branch coverage, because it directly measures whether tests would fail under a plausible fault, not merely whether a line executed.

**Established tools** (cited as concept illustrations, not endorsements of any one commercial product):
- **PIT (PITest)**: mutation testing for Java/JVM bytecode; one of the earliest and most widely adopted mutation-testing tools in the JVM ecosystem.
- **Stryker (StrykerJS / Stryker.NET)**: mutation testing for JavaScript/TypeScript and .NET, from the Stryker Mutator project.
- **mutmut**: a mutation-testing tool for Python.
- Other ecosystems have comparable tools (e.g., `cargo-mutants` for Rust); the concept generalizes across languages even where a specific named tool isn't listed here.

**Manual application (this skill's core technique).** A reviewer without access to a mutation-testing tool run in CI can still apply the same reasoning by hand during code review: pick a small, plausible mutation to the code under test (boundary shift, negated conditional, swapped operator, off-by-one, wrong default) and ask whether any visible test would fail against it. This is necessarily narrower than a real tool's exhaustive, automated mutant generation across an entire codebase; it covers only the mutations a reviewer thinks to try, on the specific lines a diff changed, but it is the same underlying question ("would the suite catch this specific wrong version of the code?") applied as a manual heuristic rather than a tooled, exhaustive pass. This skill recommends running an actual mutation-testing tool periodically on critical modules (§11 in `SKILL.md`) rather than treating manual review as a substitute for tooled mutation testing at scale.

## 4. Fuzzing and Property-Based Testing

**Fuzzing (coverage-guided/random input generation).** Fuzzing feeds a program large volumes of automatically generated (random, mutated, or coverage-guided) input to find crashes, hangs, memory-safety violations, or other unexpected behavior that hand-picked example inputs would not surface. It is especially effective against parsers, deserializers, and protocol/format handlers, code whose job is to accept untrusted or externally-structured input, because the space of malformed/edge-case input is combinatorially larger than any human would enumerate by hand.

**Established tools:**
- **AFL / AFL++ (American Fuzzy Lop)**: one of the most widely known coverage-guided fuzzers, using genetic-algorithm-style input mutation guided by code-coverage feedback.
- **libFuzzer**: an in-process, coverage-guided fuzzing engine distributed as part of LLVM, commonly linked directly into a target function for fast fuzzing loops.
- **go-fuzz** (and Go's built-in fuzzing support since Go 1.18, `testing.F`): coverage-guided fuzzing for Go.
- **OSS-Fuzz** (Google): a continuous fuzzing service that has found large numbers of bugs in open-source C/C++ and other projects over time, illustrating the empirical value of fuzzing at scale on parsing/protocol code specifically.

**Property-based testing.** A related but distinct technique: instead of writing example inputs, the developer specifies a property that should hold for *all* valid inputs (e.g., "decode(encode(x)) == x" for a round-trip function, "sorting is idempotent," "output list is always sorted"), and the tool generates many randomized inputs to try to falsify the property, shrinking any failing case to a minimal reproducer.

**Established tools:**
- **QuickCheck** (Haskell): the originating tool and paper (Claessen & Hughes, "QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs," ICFP 2000) that popularized property-based testing as a discipline.
- **Hypothesis** (Python): a widely used property-based testing library with sophisticated input shrinking.
- **fast-check** (JavaScript/TypeScript): a property-based testing library modeled on QuickCheck's approach.
- **jqwik** (Java/JUnit5), **PropEr** (Erlang): comparable tools in other ecosystems.

This skill's §3 Step 4 / §8 Prompt D applies these concepts as a review question, "is this the kind of code fuzz/property testing exists for, and is it missing here?", rather than requiring the reviewer to run an actual fuzzer or property-testing library as part of the review itself.

## 5. Flaky Test Taxonomy

A **flaky test** is one that can both pass and fail against the same, unchanged code, without any real regression: nondeterminism in the test (or the system under test) rather than a genuine defect. Flaky tests are costly beyond their individual failure: they erode trust in CI signal broadly, encourage reflexive re-running or ignoring of failures, and can mask real regressions once a team habituates to "that test is just flaky."

**Common documented root causes** (synthesized from widely repeated industry practice and postmortems, not from a single peer-reviewed source this skill can cite with full confidence):
- **Time dependence**: assertions tied to wall-clock time, date boundaries (midnight/month/year rollovers), or timeouts that assume a specific execution speed, without injecting or mocking the clock.
- **Order dependence**: tests that only pass in a specific execution order because they read or mutate shared module-level/global state that a prior test left in a particular condition.
- **Unseeded randomness**: randomized input or randomized test data with no fixed seed, so a rare unlucky draw occasionally triggers an edge case the test wasn't designed to handle.
- **Concurrency/async races**: tests that assume a specific interleaving or timing of asynchronous work without properly awaiting/synchronizing on the actual condition (often masked with a fixed `sleep()` that is usually, but not always, long enough).
- **External/network dependency**: a "unit" test that makes a real call to a network service, database, or third-party API, inheriting that dependency's own latency and availability as a source of nondeterminism.
- **Shared mutable fixtures/resource leakage**: fixtures (temp files, DB rows, in-memory singletons, test containers) reused across tests without adequate isolation/reset, so test outcomes depend on what ran before.

**Confidence note on Google's "Testing on the Toilet" (TotT) and empirical flaky-test research:** Google has published publicly on flaky tests, including TotT episodes and the well-known engineering blog post "Flaky Tests at Google and How We Mitigate Them" (Google Testing Blog, attributed to John Micco, discussing the scale of flaky test impact at Google and mitigation approaches like automatic re-run/quarantine). This skill treats that post's existence and general thesis (flaky tests are a large, measurable tax on CI reliability at scale, and quarantine/re-run policies are a common mitigation) as safe to reference by name and general claim. It does not cite specific statistics (e.g., precise percentages of flaky test runs) from memory, since exact figures from that post are not independently verified here; if a specific number is needed, look up the original post rather than treating a remembered figure as accurate.

## 6. Where This Skill's Manual Techniques Diverge From Tooled Equivalents

It is worth being explicit that this skill's Steps 3 and 4 (manual mutation reasoning, fuzz-applicability judgment) are *heuristics for a human/AI reviewer during code review*, not substitutes for actually running the corresponding tools:

- A manual mutation pass over a diff during review will catch only the mutations a reviewer thinks to try, on the lines actually changed; a real mutation-testing tool run in CI generates and tries far more mutants, systematically, across the whole target module.
- A fuzz-applicability judgment ("this parser has no fuzz test") is a gap-identification step, not a fuzzing run; it tells the team where a fuzz target would be valuable, not what that fuzz target would find. The recommendation is always to add the actual fuzz/property-based test, not to treat the manual review as having performed the equivalent verification.

This distinction is why `SKILL.md` §1 and §11 explicitly recommend periodic real tool runs (Stryker/PIT/mutmut; AFL/libFuzzer/go-fuzz/Hypothesis/fast-check) rather than presenting the manual heuristic as a full replacement.
