# Master Review Framework: Reference

This document is supporting depth for `../SKILL.md`. Unlike the reference docs
for `context-graph-review`, `multi-pass-verification`, `structural-pattern-analysis`,
`semantic-security-analysis`, and `credential-exposure-analysis`, which
document each skill's own independently-developed methodology in depth, this
document is **synthesized**, not a methodology document in its own right. It
exists to make the orchestration logic in `SKILL.md` concrete: worked examples
of deduplication, a fuller derivation of the category-scoring formula, and an
end-to-end example finding so the schema in `SKILL.md` §8 is unambiguous in
practice.

---

## 1. Why orchestration is its own discipline

Each of the five source skills is internally coherent and independently
useful. The hard part this framework solves is not "what does a good
security finding look like" (`semantic-security-analysis` and
`structural-pattern-analysis` already answer that); it's:

1. **Ordering**: which pass should run first so later passes are grounded
   instead of redundant.
2. **Vocabulary reconciliation**: five different severity/confidence
   languages need to collapse into one without losing information
   (a `structural-pattern-analysis` `ERROR` and a `credential-exposure-analysis`
   `Verified` are both "very serious" but for structurally different
   reasons, so the unified model has to preserve *why*, not just flatten to
   the same label).
3. **Corroboration accounting**: recognizing when two lenses independently
   converge on the same root cause and treating that convergence as a
   confidence *multiplier*, not a duplicate-noise problem.
4. **Scope discipline at scale**: five lenses running in parallel can
   *increase* noise if not actively deduplicated and filtered. The
   framework's value only holds if §6 and §10 of `SKILL.md` are followed
   rigorously, not treated as optional polish.

## 2. Worked deduplication example

Suppose a PR adds this Python Flask handler:

```python
API_KEY = "sk_live_REPLACE_WITH_YOUR_OWN_NOT_A_REAL_KEY"

@app.route("/orders/<order_id>")
def get_order(order_id):
    query = f"SELECT * FROM orders WHERE id = {order_id}"
    return db.execute(query).fetchone()
```

Running all four detection-oriented phases against this snippet would surface:

- **Phase 2 (`structural-pattern-analysis`-style)**: two structural hits:
  `python.security.hardcoded-secret` (WARNING/HIGH-confidence, a literal
  matching `sk_live_` Stripe key shape assigned to a module-level constant)
  and `python.security.sql-injection-fstring` (ERROR/HIGH-confidence,
  an f-string built into `db.execute`).
- **Phase 3 (`semantic-security-analysis`-style taint)**: a fully traced path, source
  `order_id` (Flask route parameter) → sink `db.execute(query)`, no
  sanitizer on the path → SQL Injection, CWE-89, Critical (unauthenticated,
  directly reachable), Confirmed confidence.
- **Phase 4 (`credential-exposure-analysis`-style)**: `API_KEY` matches the Stripe live-secret-key
  pattern; verification attempted against Stripe's API, and **suppose it comes
  back Verified** (the key is genuinely live).
- **Phase 6 (`context-graph-review`-style contextual)**: notes this handler has no
  authorization check at all: any caller can read any order by guessing an
  ID, flagged as a business-logic/authorization concern, Medium confidence
  (can't fully confirm from this snippet alone whether an upstream
  middleware enforces auth globally).

**Phase 7 dedup** produces exactly **three** merged findings, not five raw
hits:

1. **SQL Injection in `get_order`**: root cause is unsanitized `order_id` in
   `f"SELECT ... {order_id}"`. Contributing methodologies: `structural-pattern-analysis`-style
   structural match + `semantic-security-analysis`-style taint trace (same location, same root
   cause) → merged, severity Critical (max of the two), confidence promoted
   to Confirmed (95%) because the taint trace independently corroborates the
   structural match.
2. **Live Stripe secret key committed to source**: root cause is the literal
   value of `API_KEY`. Contributing methodologies: `structural-pattern-analysis`-style
   hardcoded-secret pattern + `credential-exposure-analysis`-style verification (same location,
   same literal) → merged, severity Critical (verification dominates
   regardless of what the structural match alone would justify), confidence
   Confirmed (99%, "verified live as of scan time").
3. **Missing authorization check on `get_order`**: root cause is absence of
   an ownership/permission check before returning order data (IDOR shape).
   Only one contributing methodology (`context-graph-review`-style contextual
   reasoning); reported alone, Medium severity, Moderate confidence (55%),
   explicitly noting the gap: "could not confirm whether a global
   auth middleware covers this route; verify before treating as fully
   unauthenticated."

Note what did **not** happen: the SQL injection was not reported twice (once
per lens), and the secret was not reported twice. But the authorization
concern was *not* forced into either merged finding; it has a different
root cause (an absent check, not a data-flow or literal-value issue) and
stays separate per `SKILL.md` §6.3's "would fixing one still leave the other"
test.

## 3. Deriving category scores (Phase 8 / Executive Summary)

`SKILL.md` §7 Phase 8 states category scores are directional, not certified. This
section gives a concrete, reproducible starting formula so two runs of this
framework against the same codebase produce comparable numbers, while making
clear it's a heuristic, not a validated psychometric instrument.

For a given category, starting from 100:

- Subtract **25** per Critical finding in that category (cap the category at
  0, don't go negative).
- Subtract **12** per High finding.
- Subtract **5** per Medium finding.
- Subtract **1.5** per Low finding.
- Informational findings do not subtract, but three or more in one category
  is worth a one-line note in that category's report section (signals
  under-investment even if nothing is individually blocking).
- Multiply the deduction by the finding's confidence band midpoint
  (Confirmed ≈1.0, High ≈0.8, Moderate ≈0.55, Low ≈0.27, Speculative ≈0.08)
  so a single Speculative-confidence Critical doesn't tank a category score
  the way a Confirmed one should.
- Floor the category at 0, and note explicitly if a category was **not
  assessed** (e.g., "Performance" wasn't meaningfully exercised by a
  documentation-only PR) rather than defaulting it to 100: an unassessed
  category should read as "N/A, not applicable to this change," not as a
  clean bill of health.

**Overall score** is the finding-count-weighted average across all
*assessed* categories, not a simple mean of category scores. A codebase
with one severely broken category and eight clean ones should read as
meaningfully worse than a naive average would suggest, since users
experience the worst part of a system, not the average.

This formula is intentionally simple and legible over statistically
sophisticated: the goal is a number a team can sanity-check by eye
("we have two Critical security findings, of course Security is low"), not
a black-box score they have to trust blindly.

## 4. Full worked finding example (schema in practice)

Using finding #1 from §2 above, filled out against the exact 16-field
schema in `SKILL.md` §8:

1. **Title**: SQL Injection via unsanitized `order_id` in `get_order`
2. **Description**: The `order_id` route parameter is interpolated directly
   into a SQL query string using an f-string, then passed to
   `db.execute()`. Any caller can supply a crafted `order_id` to alter the
   query's logic, extract unauthorized data, or potentially modify/delete
   data depending on the database driver's multi-statement behavior.
3. **Category**: Security (secondary tag: Input validation)
4. **Severity**: Critical, unauthenticated, directly reachable, full
   read/potential-write impact on the orders table.
5. **Confidence score**: 95% (Confirmed): structural match and full
   source-to-sink taint trace independently corroborate.
6. **Affected files/functions**: `app/routes/orders.py:6-8`, function
   `get_order`.
7. **Why it matters**: An attacker can read arbitrary orders (cross-tenant
   data exposure) or, depending on the DB driver, chain statements to
   modify/delete data; this is a direct path to a customer-data breach.
8. **How it was detected**: `structural-pattern-analysis`-style structural sweep (Phase 2)
   flagged the f-string-into-`execute` shape; `semantic-security-analysis`-style taint trace
   (Phase 3) confirmed an unbroken path from the Flask route parameter to
   the `execute` sink with no sanitizer.
9. **Which methodology(ies) detected it**: `structural-pattern-analysis`-style structural match +
   `semantic-security-analysis`-style taint trace (corroborated, see reference §2).
10. **Evidence**: `order_id` (source, `app/routes/orders.py:6`, Flask route
    param) → `query` (`app/routes/orders.py:7`, f-string interpolation, no
    escaping) → `db.execute(query)` (sink, `app/routes/orders.py:8`). No
    parameterization, allow-list, or type coercion anywhere on the path.
11. **Potential impact**: Unauthorized read of any order record by ID
    enumeration; possible data modification/deletion depending on driver;
    regulatory/compliance exposure if order data includes PII or payment
    references.
12. **Recommended fix**: Use a parameterized query instead of string
    interpolation.
13. **Example implementation**:
    ```python
    @app.route("/orders/<order_id>")
    def get_order(order_id):
        query = "SELECT * FROM orders WHERE id = %s"
        return db.execute(query, (order_id,)).fetchone()
    ```
14. **Estimated effort**: Trivial (<5 min): single-line change to use
    parameter binding.
15. **Risk if ignored**: Remains exploitable indefinitely; risk compounds
    if the `orders` table gains more sensitive columns over time or if this
    pattern is copy-pasted into other handlers (check for that explicitly).
16. **Potential regressions from the fix**: None identified. Parameterized
    queries are semantically equivalent for this query shape; verify the
    DB driver's parameter placeholder syntax matches (`%s` vs `?` vs `$1`
    depending on driver/library in use).

## 5. On synthesis vs. each sibling's own methodology

Everything in `SKILL.md` §2–§10 is derived by combining the five source
skills' own documented methodologies (each independently developed and
documented in their respective `reference/methodology.md` files) into a
single orchestration layer. This framework is not itself a sixth
independent detection methodology; it's the composition logic that sits on
top of the other five. Where this document states a specific numeric
formula (§3) or a specific worked severity/confidence outcome (§2, §4), that
is this framework's own synthesized convention, not a claim about how any
one of the five sibling skills computes its own internal scores in
isolation: `semantic-security-analysis`'s reachability-weighted severity
and `multi-pass-verification`'s effort-estimation scoring, for example, each
have their own internal derivation described in their own reference docs,
which this framework consumes as an input rather than re-deriving. Treat
the numbers here as a reasonable, reproducible starting convention to adapt
per project, not as a ground-truth industry standard.
