---
name: accessibility
description: Reviews code for accessibility (a11y) issues synthesized from WCAG 2.2, ARIA Authoring Practices, and industry-standard automated/manual a11y review practice: semantic HTML, keyboard operability, screen-reader compatibility, color contrast, focus management, and ARIA correctness. Use when reviewing UI code (web, and where applicable mobile/desktop) for accessibility compliance and inclusive-design quality, as a complement to security/quality-focused review skills which do not cover this discipline.
---

# Accessibility (a11y) Code Review

**Skill Version:** 1.1.0. See [§16](#16-skill-versioning--changelog) for the changelog and version-bump policy.

## 1. Purpose

This skill reviews UI-facing code for accessibility defects: places where the
markup, styling, or interaction logic would prevent or degrade use by people
relying on assistive technology (screen readers, screen magnifiers, switch
devices, voice control) or on keyboard-only, low-vision, low-hearing, motor-
impaired, or cognitively-different interaction patterns.

**Honesty about provenance:** unlike the vendor-specific skills in this
library (context-graph-review, multi-pass-verification, structural-pattern-analysis, semantic-security-analysis, credential-exposure-analysis), which each
reverse-engineer a specific product's methodology, this skill has no single
product to reverse-engineer. It is **synthesized directly from public,
established standards and practice**: the W3C Web Content Accessibility
Guidelines 2.2 (WCAG 2.2, https://www.w3.org/TR/WCAG22/), the WAI-ARIA
Authoring Practices Guide (APG, https://www.w3.org/WAI/ARIA/apg/), Section
508 of the U.S. Rehabilitation Act (which incorporates WCAG 2.0 AA by
reference, https://www.section508.gov/), the rule categories used by
automated a11y engines such as axe-core and `eslint-plugin-jsx-a11y`, and
general semantic-HTML/ARIA/keyboard/screen-reader best practice as documented
by MDN and the accessibility engineering community. Where WCAG 3.0 is
referenced, it is noted as forward-looking/draft direction, not a ratified
requirement; WCAG 2.2 (October 2023) is the current normative standard this
skill grades against.

**Use this skill when reviewing:**
- Web UI code: HTML templates, JSX/TSX, Vue/Svelte templates, CSS/styling
  that affects presentation of content.
- Component libraries and design-system primitives (buttons, modals, menus,
  form controls, tooltips, tabs, accordions, comboboxes).
- Forms and validation/error-messaging flows.
- Any code that renders user-facing markup, including server-rendered HTML,
  emails, and PDF/document-generation templates.
- Native mobile/desktop UI code where the platform has an accessibility API
  (iOS UIAccessibility/SwiftUI accessibility modifiers, Android
  AccessibilityNodeInfo/Compose semantics, Electron/desktop AT bridges):
  the POUR principles and severity model still apply; the concrete
  APIs differ from web ARIA and should be named explicitly when reviewing
  that platform's idioms. See `reference/methodology.md` §9 for the
  iOS/Android platform-API equivalents and what static review can and
  cannot verify on native mobile code.

**Out of scope / do not use this skill for:**
- Pure backend logic with no UI surface (database layers, internal services,
  CLI tools with no interactive terminal UI, batch jobs, infrastructure
  code).
- Business logic correctness, performance, or security: those are covered
  by the other skills in this library (structural-pattern-analysis,
  semantic-security-analysis, credential-exposure-analysis,
  context-graph-review, multi-pass-verification) and by
  `master-review-framework` when running a
  combined pass.
- Content/copy quality unrelated to accessibility (tone, grammar): flag
  only where wording affects comprehension for a defined a11y need (e.g.
  a link whose text is only understandable in surrounding visual context,
  which fails WCAG 2.4.4).
- Legal compliance certification and subjective design judgment calls:
  see §14 (legal context/disclaimer) and §15 (when this skill defers to a
  human) before presenting this skill's output as a compliance sign-off
  or a final design decision.

## 2. Review Philosophy

- **Semantic HTML first, ARIA only when necessary: the "First Rule of
  ARIA."** The WAI-ARIA spec itself states this: if a native HTML element
  or attribute has the semantics and behavior you need, use it instead of
  re-purposing an element and adding ARIA. A native `<button>` gets
  keyboard focus, `Enter`/`Space` activation, and the `button` role for
  free; a `<div onClick>` gets none of that and requires the developer to
  manually rebuild all of it correctly. ARIA can only describe a role/state;
  it cannot grant native keyboard behavior. (https://www.w3.org/TR/wai-aria-1.2/#usage_intro)
- **Keyboard operability is non-negotiable.** WCAG 2.1.1 (Keyboard, Level A)
  is one of the oldest and most foundational success criteria: every
  interactive function must be operable through a keyboard interface
  without requiring specific timing for individual keystrokes. A mouse-only
  or touch-only interaction is a Level A failure, not a nice-to-have gap;
  treat it with the same seriousness a security skill treats a missing
  auth check.
- **POUR is the organizing frame.** Every WCAG success criterion falls
  under one of four principles: **P**erceivable, **O**perable,
  **U**nderstandable, **R**obust. When triaging an unfamiliar issue, ask
  which POUR principle it violates; that usually points directly at the
  relevant success criterion family (see `reference/methodology.md` for
  the full criterion-by-principle map).
- **Accessibility is a spectrum of severity, not pass/fail.** A page can
  be WCAG-conformant on paper and still be frustrating to use with a
  screen reader; conversely a single missing `alt` attribute doesn't make
  an entire product "inaccessible." Grade each finding on its own
  blocking/degrading/polish spectrum (§6), not as a binary compliant/
  non-compliant verdict.
- **Automated tools catch roughly 30–50% of issues.** Industry-cited
  figures for axe-core and similar engines (Deque, WebAIM research) put
  automatable WCAG coverage in that range: pattern-matchable things like
  missing `alt`, missing form labels, contrast ratios, invalid ARIA
  attribute values, duplicate IDs. Everything requiring judgment (does
  this alt text actually convey the image's purpose, does this focus
  order make logical sense, does this custom widget behave like the ARIA
  APG pattern it claims to implement, is this error message actually
  understandable) requires manual/heuristic reasoning. When performing
  this review, explicitly do both passes: a pattern-matchable static sweep
  and a judgment-based walkthrough. Never claim the static sweep alone
  constitutes a complete review.
- **Assistive technology diversity is real.** "Screen reader" is not one
  thing: JAWS, NVDA, VoiceOver, and TalkBack have different quirks and
  parsing behavior for the same markup. When a finding's real-world impact
  depends on AT-specific behavior you cannot verify from code alone, say
  so rather than asserting a universal outcome (see §7 Confidence
  Scoring).

## 3. Review Workflow

Work through UI code in this order; each pass builds on assumptions
validated by the previous one:

1. **Semantic structure pass.** Read the markup independent of styling.
   Is there exactly one `<h1>` (or reasonable page-title equivalent) and
   does heading level (`h1`→`h2`→`h3`...) reflect actual content hierarchy
   with no skipped levels? Are landmark regions present and correctly
   used (`<header>`/`banner`, `<nav>`, `<main>`, `<footer>`/`contentinfo`,
   `<aside>`/`complementary`) and not duplicated without
   distinguishing `aria-label`s? Are lists marked up as `<ul>`/`<ol>`/`<dl>`
   rather than divs? Is content in reading/DOM order equivalent to visual
   order (no CSS-only reordering that breaks screen-reader/keyboard
   traversal order)?
2. **Keyboard/focus pass.** Can every interactive element be reached via
   `Tab`/`Shift+Tab` and operated via `Enter`/`Space`/arrow keys as
   appropriate to its role? Is there a visible focus indicator on every
   focusable element (not stripped via `outline: none` without a
   replacement)? Does focus order match visual/logical order? For any
   custom widget (modal, menu, combobox, tabs), does focus move
   correctly on open/close/selection, and is focus trapped inside modal
   dialogs while open and returned to the invoking element on close? Are
   there any positive `tabindex` values (anti-pattern, see §9)?
3. **ARIA correctness pass.** For every element carrying an ARIA `role`,
   `aria-*` attribute: is the role valid and appropriate for the element
   and its intended interaction pattern? Does it match a known ARIA APG
   pattern if it's a composite widget (see `reference/methodology.md`)?
   Are required states/properties for that role present (e.g.
   `aria-expanded` on a disclosure trigger, `aria-selected` on tab/option
   roles, `aria-checked` on checkbox/switch/radio roles)? Is ARIA
   redundant with (or conflicting with) native semantics (e.g.
   `role="button"` on an actual `<button>`, or `aria-hidden="true"` on a
   focusable element, a direct APG/axe violation)?
4. **Color/contrast/visual pass.** Does foreground/background text
   contrast meet the applicable WCAG ratio for its size/weight (see §6
   for severity mapping and `reference/methodology.md` §4 for exact
   thresholds and the contrast formula)? Is any information
   (errors, required fields, chart series, status) conveyed by color
   alone with no redundant text/icon/pattern? Does the UI remain usable
   and legible when the user applies 200% text zoom or a
   high-contrast/forced-colors mode?
5. **Forms/error-messaging pass.** Does every form control have a
   programmatically associated label (`<label for>`, wrapping `<label>`,
   or `aria-label`/`aria-labelledby`)? Are required fields marked both
   visually and programmatically (`required`/`aria-required`)? Are
   validation errors announced to assistive technology (not just shown
   visually), identified in text (not color-only), and associated with
   their field (`aria-describedby` pointing at the error text,
   `aria-invalid="true"` on the field)? Is there enough time to complete
   the form, or is there a way to extend/disable a session timeout?
6. **Dynamic content/live-region pass.** Does content that updates without
   a full page navigation (toasts, async validation, live search results,
   chat messages, progress indicators) get announced via an appropriate
   `aria-live` region (`polite` for non-urgent, `assertive` sparingly for
   urgent/error content), or via a role that implies live-region behavior
   (`role="alert"`, `role="status"`)? Does focus get moved appropriately
   when content is injected (e.g. into a newly opened panel) without
   being moved disruptively for routine updates?
7. **Media/alt-text pass.** Does every meaningful `<img>`/icon convey its
   purpose via `alt` text (and is every purely decorative image correctly
   marked `alt=""` or `aria-hidden="true"` so it's skipped, not
   double-announced)? Do video/audio elements have captions/transcripts
   and, for video, audio descriptions where visual-only information is
   conveyed? Does autoplaying media have accessible controls to pause/
   stop/mute, and does it avoid content that flashes more than three
   times per second (seizure risk, WCAG 2.3.1)?

## 4. Decision Framework: Is This a Real Finding?

For every candidate issue, ask, in order:

1. **Does it block a specific assistive-technology or interaction-mode
   user from completing a task**, or only degrade the experience, or is
   it a best-practice polish item with no concrete user impact? This
   maps directly to severity (§6).
2. **Which WCAG success criterion does it map to, and at which
   conformance level (A/AA/AAA)?** If you cannot name a criterion, it may
   still be a valid best-practice finding (APG/axe-rule-level, not
   WCAG-level); say so explicitly rather than inventing a criterion
   number.
3. **Is the element/pattern one where a native HTML equivalent exists and
   was skipped?** If yes, the finding is almost always valid regardless of
   how much ARIA was bolted on afterward; restating the "First Rule of
   ARIA" violation is itself the finding.
4. **Would the issue reproduce identically across the major screen readers/
   browsers, or is it specific to a browser/AT combination's known quirk?**
   If uncertain from code alone, say so and lower confidence rather than
   asserting universal impact (§7).
5. **Is there a compensating mechanism elsewhere** (e.g. a skip link
   already solves a heading-order concern in practice, a global focus-
   visible polyfill already restores an outline stripped locally)? If so,
   downgrade or note the mitigation rather than double-flagging.
6. **Is this element decorative, duplicate, or intentionally hidden from
   AT** (see §10 False-Positive Reduction); if so it is very likely not
   a finding at all.

## 5. Issue Categories

| Category | What it covers |
|---|---|
| Semantic structure & landmarks | Heading hierarchy, landmark regions, list/table semantics, reading-order vs. visual-order mismatches. |
| Keyboard operability | Unreachable/unoperable interactive elements, missing keyboard equivalents for pointer-only handlers, keyboard traps, non-standard/broken tab order. |
| Focus management | Missing/invisible focus indicators, focus not moved on route/view change or dialog open, focus not restored on dialog close, focus lost on DOM removal. |
| ARIA misuse | Missing role/label where needed, redundant ARIA on elements with native semantics, conflicting/invalid ARIA attribute values, missing required states for a given role, ARIA on the wrong element in a composite widget. |
| Color contrast & visual presentation | Text/UI-component contrast ratio failures, color-only signaling, reliance on hover/focus-only visibility for essential content, failure under zoom/reflow/forced-colors. |
| Forms & error identification | Unlabeled controls, errors not programmatically associated with fields, color-only error indication, missing/insufficient instructions for required/format constraints, no error prevention for legal/financial/data-deletion actions. |
| Dynamic content & live regions | Missing/incorrect `aria-live`/`role="alert"`/`role="status"` usage, over-use of `assertive` causing announcement spam, focus not managed on dynamic insertion. |
| Media alternatives | Missing alt text, missing captions/transcripts, missing audio description, autoplaying media without accessible controls, flashing-content seizure risk. |
| Touch target size & mobile a11y | Touch targets below minimum size/spacing (WCAG 2.5.8 AA: 24×24 CSS px minimum, with documented exceptions), gestures with no single-pointer/no-path-dependent alternative (2.5.1), orientation lock with no justification (1.3.4). |
| Motion/animation & vestibular safety | Motion-triggered functionality with no disable option (2.3.3 AAA, but treat as a real finding at any level given vestibular-disorder impact), parallax/auto-scroll without `prefers-reduced-motion` support, animation that can't be paused (2.2.2). |
| Cognitive load & readability | Unnecessarily complex language for critical instructions, inconsistent navigation/identification across a flow, no way to request more time, timeouts without warning, unclear/inconsistent icon-only affordances. |

## 6. Severity Definitions

Five tiers, each explicitly mapped to a WCAG conformance level and to
concrete user-impact language, so this is compatible with
`master-review-framework`'s unified severity model:

| Severity | WCAG level typically implicated | User impact | Example |
|---|---|---|---|
| **Critical** | Level A | Blocks task completion entirely for a defined AT/interaction-mode user; no workaround exists in the interface as built. | Custom modal with no keyboard way to close it and no focus trap (keyboard user is stuck); icon-only submit button with no accessible name (screen-reader user cannot identify or activate it, WCAG 4.1.2/1.1.1). |
| **High** | Level A or AA | Severely degrades task completion: technically possible but requires significant extra effort, error-prone workaround, or only works for some AT. | Error message shown only via color with no text (1.4.1); focus not returned after modal close, disorienting screen-reader/keyboard navigation; contrast ratio well below 4.5:1 on body text (1.4.3). |
| **Medium** | Level AA | Degrades experience noticeably but a viable path to task completion still exists. | Heading level skipped (h2→h4) that confuses but doesn't block screen-reader navigation; touch target slightly under 24×24px with adequate spacing; missing `aria-live` on a non-critical status update. |
| **Low** | Level AA or best-practice | Minor friction or inefficiency; most users complete the task without noticing. | Redundant ARIA role on a native element (no functional break, just noise in the accessibility tree); slightly suboptimal but still-associated label wording. |
| **Informational** | AAA or general best practice | Polish-level improvement, no conformance failure, or an AAA-only criterion the team may reasonably choose not to pursue. | Contrast at 4.6:1 (passes AA, would need 7:1 for AAA); suggestion to add `prefers-reduced-motion` handling beyond current WCAG-required scope. |

When a single underlying defect maps to multiple criteria (common: a
`<div>` acting as a button typically fails 1.1.1/2.1.1/4.1.2 at once),
report it as one finding and list all implicated criteria rather than
splitting it into duplicate findings.

## 7. Confidence Scoring

Static code review can verify structure and code-level intent, but many
a11y issues can only be *fully* confirmed with actual assistive-technology
testing (a real screen reader, a switch device, a magnifier at 400% zoom,
a keyboard-only pass in a real browser). Be honest about this ceiling:
do not claim `Confirmed` for anything that requires runtime AT behavior
you did not actually exercise:

- **High confidence**: the code-level condition is unambiguous and
  requires no runtime interpretation: a `<div onClick>` with no `role`,
  no `tabindex`, no key handler; an `<img>` with no `alt` attribute at
  all; a form input with no associated label anywhere in the DOM; a
  hardcoded color pair whose contrast ratio you can compute exactly and
  which falls below threshold.
- **Moderate confidence**: the code strongly suggests a problem but its
  real-world severity depends on runtime rendering, computed styles, or
  AT-specific behavior not fully visible from source (e.g. `aria-live`
  region present but its actual announcement behavior depends on how the
  DOM mutation is performed at runtime; focus-visible style present in
  CSS but its actual contrast/visibility depends on the computed color
  against a dynamic background).
- **Low confidence**: the finding is plausible from a structural/naming
  heuristic but genuinely needs manual AT testing to confirm or refute
  (e.g. "this custom combobox's ARIA looks APG-compliant on paper, but
  whether it actually behaves correctly with VoiceOver/NVDA cannot be
  determined from markup alone," flag it as needing a manual test pass).

Always state explicitly when a finding's confidence ceiling is Moderate/
Low specifically because it needs runtime/AT verification; say the
specific test that would confirm it (e.g. "verify with NVDA + Firefox
that the live region announces on update without requiring focus to be
inside it"), rather than implying the static review alone settled the
question.

## 8. Review Prompts

1. **Missing-name sweep**: "Walk this component tree and list every
   `<img>`, icon-only button/link, and form control. For each, state
   whether it has a programmatically determinable accessible name (`alt`,
   `<label>`, `aria-label`, `aria-labelledby`, or visible text content)
   and, if so, whether that name actually describes its purpose/
   destination rather than being generic (e.g. `alt="image"`,
   `aria-label="click here"`)."
2. **Modal/dialog focus-trap sweep**: "Review this modal/dialog
   implementation against the ARIA APG Dialog (Modal) pattern: does it
   set `role="dialog"` (or `alertdialog`) and `aria-modal="true"`, move
   focus to the dialog (or its first focusable element) on open, trap
   `Tab`/`Shift+Tab` cycling within the dialog while open, close on
   `Escape`, and return focus to the triggering element on close?"
3. **Custom-widget-vs-APG-pattern check**: "Identify the ARIA APG pattern
   this custom widget is trying to implement (combobox, listbox, menu,
   tabs, accordion, tooltip, tree, slider). Compare its roles, states,
   and keyboard interaction map line-by-line against that pattern's
   'Keyboard Interaction' and 'WAI-ARIA Roles, States, and Properties'
   sections in `reference/methodology.md`. List every deviation."
4. **Keyboard-only walkthrough**: "Trace every interactive element in
   this view in DOM order. For each, determine reachability via `Tab`,
   the key(s) that activate it, and whether any handler exists only for
   `onClick`/`onPointerDown`/`onMouseDown` with no keyboard equivalent
   (`onKeyDown` for `Enter`/`Space`, or native semantics)."
5. **Forms/error sweep**: "For every form in this code: confirm each
   input has an associated label; confirm required/format constraints
   are stated in text, not placeholder-only; confirm validation errors
   are associated to their field via `aria-describedby`/`aria-invalid`
   and are not color-only; confirm errors are announced (live region or
   focus-move to a summary) rather than only appearing visually."
6. **Contrast & color-only-signal sweep**: "List every text/background
   and meaningful-icon/background color pair in this stylesheet/
   component. Compute contrast ratios where colors are static values;
   flag any use of color alone (no icon, text, or pattern) to convey
   state: error/success/required/selected/disabled."

## 9. Heuristics: Concrete Anti-Patterns to Search For

- `<div>`/`<span>` with an `onClick`/`onPress`/`onTap` handler and no
  `role="button"`/`role="link"` (as appropriate), no `tabIndex="0"`, and
  no `onKeyDown` handler for `Enter`/`Space`: the "clickable div" is the
  single most common a11y regression in component-based UIs.
- `<img>` with no `alt` attribute at all (distinct from `alt=""`, which
  is a valid, deliberate "decorative" marker; see §10).
- Form `<input>`/`<select>`/`<textarea>` with no `<label for>`, no
  wrapping `<label>`, and no `aria-label`/`aria-labelledby`, including
  inputs whose only "label" is adjacent placeholder text (placeholder is
  not a label substitute; it disappears on input and often fails contrast).
- `tabindex` set to any positive integer (`tabindex="1"`, `"2"`, ...):
  this hijacks the natural DOM tab order and creates unpredictable,
  hard-to-maintain focus sequences; only `"0"` and `"-1"` are legitimate.
- `outline: none` / `outline: 0` in CSS on a focusable element with no
  replacement `:focus-visible` style provided anywhere: removes the only
  visible indicator of keyboard focus location.
- Heading levels that skip (e.g. an `<h2>` followed directly by an
  `<h4>` with no intervening `<h3>`), or multiple `<h1>`s used purely for
  visual sizing rather than document structure.
- Color-only signaling: red input border/red text with no icon, no
  `(required)`/`(invalid)` text, and no non-color visual difference (e.g.
  a red dot next to a green dot as the *only* status indicator).
- Custom interactive widgets (dropdown, combobox, tabs, accordion, menu,
  slider, tree) with no `role` at all, or with a role but missing the
  required accompanying states for that role (`aria-expanded` on a
  disclosure/dropdown trigger, `aria-selected` on tab/option elements,
  `aria-checked` on checkbox/radio/switch roles, `aria-controls`/
  `aria-owns` linking a trigger to the content it controls).
- Autoplaying `<video>`/`<audio>` with no visible/accessible pause,
  stop, or mute control, or background media that autoplays with sound.
- `aria-hidden="true"` applied to an element that itself contains a
  focusable descendant: the descendant remains keyboard-reachable but
  becomes invisible to screen readers, creating a "ghost focus" trap.
- `aria-label`/`aria-labelledby` present on a native element that
  already has clear accessible text content, with a *different*,
  redundant or conflicting string (e.g. a `<button>Submit</button>` also
  carrying `aria-label="Click here"`).
- Redundant role on a native element (`<button role="button">`,
  `<nav role="navigation">`): harmless but signals ARIA-by-habit rather
  than understanding; worth a Low-severity note since it often co-occurs
  with real misuse elsewhere in the same file.
- `role="presentation"`/`aria-hidden="true"` on an element that is
  actually the only accessible-name source for a control (removes the
  name entirely rather than just hiding decoration).
- Fixed pixel/viewport units or `user-scalable=no`/`maximum-scale=1` in
  the viewport meta tag, which blocks pinch-zoom (fails WCAG 1.4.4/1.4.10).
- CSS `:hover`/`:focus`-only reveal of essential content (e.g. a tooltip
  or menu that appears only on mouse hover) with no keyboard-triggered
  equivalent (`:focus`/`:focus-within`) and/or dismissible-on-`Escape`
  behavior per WCAG 1.4.13.

## 10. False-Positive Reduction

Do **not** flag:

- `alt=""` (empty but present) on a genuinely decorative image: this is
  the *correct* pattern (tells AT to skip it silently), not a missing-alt
  bug. Only flag a missing `alt` attribute entirely, or an empty `alt` on
  an image that is clearly informative (e.g. a chart, a scanned document,
  a product photo that is the only content in a link).
- Icon fonts/SVG icons correctly wrapped with `aria-hidden="true"` (or
  `focusable="false"` for SVG) *and* accompanied by visible or
  screen-reader-only text conveying the same meaning elsewhere in the
  control (e.g. an icon + `<span class="sr-only">Delete</span>` inside a
  button): this is the correct pattern, not a violation.
- Intentional `aria-hidden="true"` on a duplicate *visual-only* copy of
  content that has an accessible equivalent elsewhere (e.g. a
  visually-styled duplicate heading hidden from AT while the real
  semantic heading remains exposed), common in responsive layouts with
  mobile/desktop variants of the same content.
- Third-party embedded widgets (payment iframes, OAuth login widgets, ad
  units, analytics/chat-bubble embeds) whose internal markup the team
  does not control and cannot modify: note the issue exists and that
  it's outside the team's direct control (worth escalating to the vendor)
  rather than treating it as an actionable finding against this codebase.
- `tabindex="-1"` used deliberately to make a non-interactive container
  programmatically focusable for scripted focus management (e.g. moving
  focus to a heading after a route change, or into a dialog): this is
  correct usage, distinct from the positive-tabindex anti-pattern.
- Redundant ARIA that is genuinely inert (adds no conflicting
  information and changes no behavior) should be downgraded to
  Informational/Low rather than treated as equivalent in severity to
  ARIA that actively removes or overrides correct native semantics.
- Contrast findings on text that is itself decorative/part of a logo, or
  on disabled-state controls, both of which WCAG 1.4.3 explicitly
  exempts; verify the exemption applies (genuinely disabled via
  `disabled`/`aria-disabled`, not just styled to look muted while still
  interactive) before excluding.
- Test IDs, `data-*` attributes, and non-visual test hooks are not a11y
  surface at all; don't flag their presence or absence.

## 11. Best Practices to Recommend to Teams

- Adopt "semantic HTML first" as a lint-enforced default: use
  `eslint-plugin-jsx-a11y` (React), `vue-a11y`/`eslint-plugin-vuejs-accessibility`
  (Vue), or equivalent, in CI, not just as an editor suggestion.
- Run an automated scanner (axe-core, Lighthouse accessibility audit, or
  equivalent) in CI on component stories/pages, but treat a clean
  automated pass as a floor, not a ceiling; pair it with the manual
  workflow in §3.
- Build and reuse accessible primitives (a single audited `Modal`,
  `Menu`, `Combobox`, `Tabs` component per design system) rather than
  re-implementing ARIA interaction patterns ad hoc in every feature;
  this concentrates the hard-to-get-right APG compliance work in one
  place.
- Include a keyboard-only pass and a screen-reader smoke test (VoiceOver
  on macOS/iOS, NVDA on Windows, at minimum) in the team's manual QA/PR
  checklist for any new interactive component, not only for
  "accessibility-labeled" tickets.
- Set and enforce a contrast-checked color palette in the design system
  itself, so contrast failures are prevented at the token level rather
  than caught late in code review.
- Write alt text and ARIA labels as part of the design/content spec, not
  as an afterthought bolted on by whoever implements the ticket.
- Support `prefers-reduced-motion` globally for any non-essential
  animation/parallax/auto-play behavior.
- Treat accessibility bugs with the same severity taxonomy and
  triage/SLA process as functional bugs, not as a separate,
  lower-priority backlog.

## 12. Reusable Review Checklist

- [ ] Heading hierarchy is logical with no skipped levels; landmarks
      present and not ambiguously duplicated.
- [ ] Every interactive element is reachable and operable via keyboard
      alone, with no keyboard traps.
- [ ] Every focusable element has a visible focus indicator.
- [ ] Focus is managed correctly on modal/dialog open (moved in,
      trapped) and close (returned to trigger).
- [ ] No positive `tabindex` values present.
- [ ] Every `<img>`/icon has an appropriate `alt`/`aria-hidden` treatment
      (present + descriptive for informative images, empty/hidden for
      decorative ones).
- [ ] Every form control has a programmatically associated label.
- [ ] Validation errors are text-based (not color-only), associated to
      their field via `aria-describedby`/`aria-invalid`, and announced.
- [ ] Custom widgets (combobox, dialog, tabs, menu, accordion, tooltip)
      match their corresponding ARIA APG pattern's roles, states, and
      keyboard interaction map.
- [ ] No ARIA that conflicts with or duplicates native semantics; no
      `aria-hidden` on elements containing focusable descendants.
- [ ] Text and meaningful non-text contrast ratios meet the applicable
      WCAG threshold (§6 and `reference/methodology.md` §4).
- [ ] No information conveyed by color alone.
- [ ] Dynamic content updates use appropriate `aria-live`/`role="alert"`/
      `role="status"` with sensible `polite`/`assertive` choice.
- [ ] Media has captions/transcripts/audio description as applicable;
      autoplaying media has accessible pause/stop/mute controls.
- [ ] Touch targets meet minimum size/spacing; gestures have
      single-pointer alternatives.
- [ ] Motion/animation respects `prefers-reduced-motion` and can be
      paused; no content flashes more than 3x/second.
- [ ] Each finding has a severity, a WCAG success-criterion citation (or
      explicit note that it's APG/best-practice-level, not WCAG-mapped),
      and a confidence level with runtime-verification caveat where
      applicable.

## 13. Communication Style

Every finding should read as something a sighted, mouse-using reviewer
would not otherwise notice, made concrete:

- **Cite the specific WCAG success criterion by number and name**, e.g.
  "1.1.1 Non-text Content (Level A)" or "2.4.7 Focus Visible (Level AA),"
  not just "accessibility issue." If the finding is APG/best-practice
  level rather than a direct WCAG mapping, say so explicitly instead of
  inventing a criterion number.
- **State the assistive-technology impact concretely**, naming the user
  and the failure mode: "A screen reader user cannot determine this
  button's purpose because it has no accessible name; VoiceOver will
  announce only 'button'" rather than "missing label." "A keyboard-only
  user cannot close this modal because focus is trapped with no
  `Escape` handler and no visible close control reachable by `Tab`."
- **Lead with severity and WCAG level**, then the concrete impact, then
  the fix, mirroring the format below.
- **State confidence and, when Moderate/Low, name the specific
  verification step** that would confirm it (which AT, which behavior to
  check) rather than presenting a plausible-but-unverified issue as
  settled fact.
- **Propose the concrete fix**, preferring the native-HTML solution over
  an ARIA patch wherever one exists.

Example format:

```
[a11y.category.short-descriptive-id] | SEVERITY (WCAG 2.4.7, Level AA) | confidence: HIGH
File: src/components/Modal.tsx:38
Message: The close control is a <span onClick> with no role, tabindex,
or keyboard handler. A keyboard-only user cannot reach or activate it;
Tab skips over it entirely.
Category: Keyboard operability / Focus management
WCAG: 2.1.1 Keyboard (A), 4.1.2 Name, Role, Value (A)
Confidence: HIGH. Condition is unambiguous from markup alone.
Fix: Replace with a native <button type="button" aria-label="Close
dialog" onClick={onClose}>, or if the span must remain, add
role="button", tabIndex={0}, and an onKeyDown handler for Enter/Space.
```

## 14. Legal & Regulatory Context: Not Legal Advice

Accessibility carries real legal-compliance stakes, and buyers evaluating
this skill will ask about it directly. Be explicit about what this skill
does and does not establish:

- **What this skill does**: identify technical WCAG 2.2 / ARIA APG
  nonconformance in code, mapped to a criterion, level, and severity. This
  is evidence relevant to a compliance program, not a compliance
  determination itself.
- **What this skill does not do**: issue a legal opinion, certify ADA
  Title III, Section 508, EAA, or AODA conformance, or replace a VPAT/ACR
  (Voluntary Product Accessibility Template / Accessibility Conformance
  Report) prepared by a certified auditor (e.g. IAAP CPACC/WAS-credentialed)
  or reviewed by counsel.
- **Frameworks a reviewer should recognize by name** (technical detail and
  citations in `reference/methodology.md` §6):
  - **ADA Title III** (US): has no ARIA/WCAG requirement written into the
    statute itself, but DOJ guidance and the large majority of settled/
    litigated web-accessibility cases (e.g. *Robles v. Domino's Pizza*)
    treat **WCAG 2.1 Level AA** as the de facto benchmark courts and
    plaintiffs' counsel point to. Being "WCAG 2.2 AA clean" substantially
    reduces litigation exposure but does not immunize against suit;
    plenty of ADA claims target process/intent, not just code.
  - **Section 508** (US federal procurement): incorporates **WCAG 2.0
    Level A/AA** by regulatory reference; treat as a compliance floor for
    anything sold to or built for a US federal agency.
  - **EAA (European Accessibility Act)** (EU): enforceable since 28 June
    2025 for in-scope products/services (e-commerce, banking, e-books,
    telecom, transport, and more; see `reference/methodology.md` §6 for
    the fuller product list); requires conformance with **EN 301 549**,
    which itself maps to **WCAG 2.1 Level AA**. Non-conformance carries
    per-member-state penalty regimes, not just civil suit risk.
  - Other regional analogs exist (e.g. Canada's AODA/ACA): name the
    applicable one if the codebase/product context makes it obvious (a
    `.ca` domain, Ontario-specific copy), otherwise don't guess.
- **Standard phrasing to use in a report's summary/cover note** (adapt, do
  not omit the substance): "This review identifies technical
  accessibility defects against WCAG 2.2 and ARIA APG. It is not a legal
  accessibility audit, VPAT/ACR, or attorney work product, and passing
  this review does not guarantee immunity from an ADA/EAA/Section 508
  claim. For a compliance sign-off, engage a certified accessibility
  auditor and/or counsel, and supplement this static review with testing
  by actual assistive-technology users."

## 15. When This Skill Defers to a Human

Some judgment calls are outside what a code-level review, AI or human,
can or should resolve unilaterally. Name the deferral explicitly rather
than guessing or silently skipping the issue:

- **Brand/visual-design trade-offs.** Contrast ratio is a computable fact
  (§4 of `reference/methodology.md`); *which* new color to pick to fix a
  failure is a design-system decision. Report the failing ratio and the
  minimum ratio needed; do not prescribe a specific replacement hex value
  unless asked, and never silently "fix" brand colors in generated code.
- **Novel widgets with no clear APG analog.** If a custom interaction
  doesn't map cleanly to any pattern in `reference/methodology.md` §2,
  say so explicitly ("this doesn't match a standard APG pattern; closest
  is X, but the interaction model needs a product/design decision") rather
  than forcing it into the nearest pattern and reporting false-confidence
  compliance.
- **Accept-the-risk / prioritization calls.** This skill's job is to
  state severity, WCAG level, and user impact (§6) accurately. Whether a
  team ships a known AA gap this sprint and fixes it next sprint is a
  business decision for the team, not something this skill should decide
  or imply an opinion on beyond stating the risk.
- **Runtime/AT-behavior certainty.** Per §7, Moderate/Low-confidence
  findings require actual assistive-technology testing to confirm. Defer
  to that test, don't manufacture certainty a static review can't earn.
- **Legal conformance sign-off.** Per §14, defer to a certified auditor
  and/or counsel; this skill informs that process, it doesn't replace it.

## 16. Skill Versioning & Changelog

This skill follows semantic versioning. Bump the **major** version for
any change that alters what counts as a finding at a given severity or
removes/renumbers a section that other skills (`master-review-framework`)
cross-reference by number; bump **minor** for new criteria coverage, new
framework tables, or new decision-tree branches; bump **patch** for
wording/clarity fixes, citation corrections, or example fixes that don't
change reviewer behavior.

| Version | Change |
|---|---|
| 1.0.0 | Initial release: WCAG 2.2 / ARIA APG-based review methodology, POUR-organized decision framework, and severity model, plus a legal-context/disclaimer section (§14) and a human-deferral section (§15). |
| 1.1.0 | Added native mobile accessibility guidance (`reference/methodology.md` §9), covering iOS/Android/desktop platform-API equivalents and the confidence limits of static review on native code. States the exact WCAG 2.2 success-criterion count (86) and the full EAA in-scope-product list (§14). |

When updating this skill, add a new row rather than editing history in
place, and update the `reference/methodology.md` companion note in its
§8 Sources section if the change touches a citation.
