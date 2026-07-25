# Accessibility Review: Deep Reference

Companion to `SKILL.md` version 1.1.0 (see `SKILL.md` §16 for the
changelog). This document holds citation/technical detail; `SKILL.md`
owns the review workflow, decision framework, and disclaimer language;
update both files together when a citation changes.

This reference is organized differently from the other skills' methodology
docs. Because there is no single vendor product being reverse-engineered
here, this document **is itself the primary source**: it directly
summarizes and cites public, ratified standards (WCAG 2.2, WAI-ARIA APG,
Section 508) rather than research reconstructing an opaque vendor process.
No "unverified/uncertain" caveats are needed for the standards content
itself; uncertainty caveats in this skill apply only to *runtime AT
behavior*, which is covered in `SKILL.md` §7.

## 1. WCAG 2.2 Success Criteria by POUR Principle

WCAG 2.2 (W3C Recommendation, October 2023, https://www.w3.org/TR/WCAG22/)
organizes 13 guidelines under 4 principles, each with success criteria at
Level A (must), Level AA (should; the most commonly mandated conformance
target, including by Section 508 and most legal/regulatory frameworks), and
Level AAA (aspirational, rarely mandated wholesale). This table lists the
most code-review-relevant criteria; it is not exhaustive of all 86 success
criteria (78 carried over from WCAG 2.1, minus 4.1.1 Parsing removed as
obsolete, plus 9 new in 2.2).

### Perceivable

| SC | Name | Level | Code-review relevance |
|---|---|---|---|
| 1.1.1 | Non-text Content | A | Alt text on images, accessible names on icon buttons/controls, text alternatives for CAPTCHA/charts. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Transcripts required. |
| 1.2.2 | Captions (Prerecorded) | A | Captions on prerecorded video with audio. |
| 1.2.3 | Audio Description or Media Alternative | A | Described alternative for video's visual-only info. |
| 1.2.4 | Captions (Live) | AA | Live captioning for live audio/video content. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Full audio-description track. |
| 1.3.1 | Info and Relationships | A | Semantic markup (headings, lists, tables, form-label association) must convey structure programmatically, not just visually. |
| 1.3.2 | Meaningful Sequence | A | DOM/reading order matches visual/logical order. |
| 1.3.3 | Sensory Characteristics | A | Instructions must not rely solely on shape/color/location ("click the round button"). |
| 1.3.4 | Orientation | AA | Content not restricted to a single display orientation without essential need. |
| 1.3.5 | Identify Input Purpose | AA | Common input fields (`autocomplete` attribute) identify purpose programmatically. |
| 1.4.1 | Use of Color | A | Color not the sole means of conveying information. |
| 1.4.2 | Audio Control | A | Auto-playing audio >3s has a control to pause/stop/mute. |
| 1.4.3 | Contrast (Minimum) | AA | 4.5:1 normal text, 3:1 large text (≥18pt or ≥14pt bold). |
| 1.4.4 | Resize Text | AA | Text resizable to 200% without loss of content/functionality, without needing assistive tech. |
| 1.4.5 | Images of Text | AA | Prefer real text over images of text (with exceptions: logos, essential presentation). |
| 1.4.10 | Reflow | AA | Content reflows to 320 CSS px width without horizontal scrolling (except data tables/maps). |
| 1.4.11 | Non-text Contrast | AA | 3:1 contrast for UI component boundaries/states and meaningful graphics. |
| 1.4.12 | Text Spacing | AA | No loss of content when user overrides line-height/letter-spacing/word-spacing/paragraph-spacing to specified minimums. |
| 1.4.13 | Content on Hover or Focus | AA | Hover/focus-triggered content must be dismissible, hoverable, and persistent. |
| 1.4.6 | Contrast (Enhanced) | AAA | 7:1 normal text, 4.5:1 large text. |

### Operable

| SC | Name | Level | Code-review relevance |
|---|---|---|---|
| 2.1.1 | Keyboard | A | All functionality available via keyboard. |
| 2.1.2 | No Keyboard Trap | A | Keyboard focus can always move away from any component. |
| 2.1.4 | Character Key Shortcuts | A | Single-character shortcuts must be remappable/disableable or only active on focus. |
| 2.2.1 | Timing Adjustable | A | Time limits can be turned off, adjusted, or extended (with exceptions). |
| 2.2.2 | Pause, Stop, Hide | A | Moving/blinking/scrolling/auto-updating content can be paused. |
| 2.3.1 | Three Flashes or Below Threshold | A | No content flashes more than 3x/second. |
| 2.4.1 | Bypass Blocks | A | Skip-navigation mechanism (skip link) present. |
| 2.4.2 | Page Titled | A | Descriptive, unique `<title>` per page. |
| 2.4.3 | Focus Order | A | Focus order preserves meaning and operability. |
| 2.4.4 | Link Purpose (In Context) | A | Link text (or programmatic context) conveys destination/purpose. |
| 2.4.5 | Multiple Ways | AA | More than one way to locate a page (nav + search/sitemap), with exceptions. |
| 2.4.6 | Headings and Labels | AA | Headings/labels describe topic or purpose. |
| 2.4.7 | Focus Visible | AA | Keyboard focus indicator is visible. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA (new in 2.2) | Focused element not entirely hidden by other content (e.g. sticky headers). |
| 2.5.1 | Pointer Gestures | A | Multipoint/path-based gestures have a single-pointer alternative. |
| 2.5.2 | Pointer Cancellation | A | Down-event alone doesn't trigger the action; can abort/undo. |
| 2.5.3 | Label in Name | A | Accessible name contains the visible label text (for voice-control users). |
| 2.5.4 | Motion Actuation | A | Motion-triggered functions have a UI-control alternative and can be disabled. |
| 2.5.7 | Dragging Movements | AA (new in 2.2) | Drag-based functionality has a single-pointer, non-dragging alternative. |
| 2.5.8 | Target Size (Minimum) | AA (new in 2.2) | Touch targets ≥24×24 CSS px, or adequate spacing/exceptions apply. |
| 2.3.3 | Animation from Interactions | AAA | Motion-triggered animation can be disabled unless essential. |

### Understandable

| SC | Name | Level | Code-review relevance |
|---|---|---|---|
| 3.1.1 | Language of Page | A | `<html lang="...">` set correctly. |
| 3.1.2 | Language of Parts | AA | `lang` attribute on content in a different language than the page default. |
| 3.2.1 | On Focus | A | Focusing an element doesn't trigger an unexpected context change. |
| 3.2.2 | On Input | A | Changing a form control's value doesn't trigger an unexpected context change without warning. |
| 3.2.3 | Consistent Navigation | AA | Repeated navigation is presented in the same relative order across pages. |
| 3.2.4 | Consistent Identification | AA | Components with the same function are identified consistently. |
| 3.2.6 | Consistent Help | A (new in 2.2) | Help mechanisms appear in the same relative order across pages. |
| 3.3.1 | Error Identification | A | Errors identified in text, describing what's wrong. |
| 3.3.2 | Labels or Instructions | A | Labels/instructions provided for user input. |
| 3.3.3 | Error Suggestion | AA | Suggestions provided for fixing input errors, where known/feasible. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Reversible, checked, or confirmed submissions for consequential actions. |
| 3.3.7 | Redundant Entry | A (new in 2.2) | Previously-entered info is auto-populated or available to select, not required to be re-entered. |
| 3.3.8 | Accessible Authentication (Minimum) | AA (new in 2.2) | No cognitive-function test (e.g. puzzle, memorized password only) without an alternative; supports password managers/paste. |

### Robust

| SC | Name | Level | Code-review relevance |
|---|---|---|---|
| 4.1.1 | Parsing | A | (Deprecated/removed in WCAG 2.2 as obsolete given modern browser parsers; still worth valid HTML, but no longer a distinct SC.) |
| 4.1.2 | Name, Role, Value | A | Custom UI components expose correct name/role/value/state programmatically (the core ARIA-correctness criterion). |
| 4.1.3 | Status Messages | AA | Status messages (e.g. "3 results found", "item added to cart") are announced without requiring focus to move to them; the core live-region criterion. |

## 2. ARIA Authoring Practices Guide (APG): Common Widget Patterns

Source: https://www.w3.org/WAI/ARIA/apg/patterns/ (W3C WAI-ARIA Authoring
Practices Guide). Each pattern below is summarized to the roles/states and
keyboard map a code reviewer should check for; consult the live APG page
for the full pattern and example implementations.

### Dialog (Modal)
- **Roles/attrs**: `role="dialog"` (or `role="alertdialog"` for
  interruptive confirmations) on the container; `aria-modal="true"`;
  `aria-labelledby` (pointing at a visible title) or `aria-label`.
- **Keyboard**: focus moves into the dialog on open (to the dialog itself
  or its first logical control); `Tab`/`Shift+Tab` cycle only among
  focusable elements inside the dialog (focus trap) while open; `Escape`
  closes the dialog (unless doing so would cause data loss without
  confirmation); focus returns to the triggering element on close.
- **Common defects**: no focus trap (Tab escapes to background page); no
  initial focus move; no focus restoration on close; background content
  not `inert`/`aria-hidden` while dialog is open (screen-reader users can
  navigate "through" the modal into hidden background content).

### Combobox
- **Roles/attrs**: input has `role="combobox"`, `aria-expanded`,
  `aria-controls` (pointing at the listbox), `aria-autocomplete` (`none`/
  `inline`/`list`/`both`; `inline` means the input's own value is
  autocompleted with inline suggested text, `list` means a suggestion
  popup appears without changing the input value, `both` combines the
  two); popup list has `role="listbox"`; options have `role="option"`
  with `aria-selected`.
- **Keyboard**: `Down`/`Up` arrows move among options without leaving the
  input; `Enter` selects the highlighted option; `Escape` closes the
  popup; typing filters/matches options.
- **Common defects**: popup implemented as a plain unstyled `<div>` list
  with no `role="listbox"`/`role="option"`; no `aria-activedescendant`
  (or focus not managed) so a screen reader never announces which option
  is highlighted; `aria-expanded` not toggled to reflect actual open/
  closed state.

### Tabs
- **Roles/attrs**: tab list container `role="tablist"`; each tab
  `role="tab"` with `aria-selected` and `aria-controls` pointing at its
  panel; each panel `role="tabpanel"` with `aria-labelledby` pointing at
  its tab.
- **Keyboard**: `Left`/`Right` arrows (or `Up`/`Down` for vertical tabs)
  move between tabs; activation is either automatic on arrow move or
  requires `Enter`/`Space` (manual activation); pick one model and be
  consistent; only the active tab is in the `Tab` sequence (`tabindex="0"`
  on active, `"-1"` on inactive, roving tabindex pattern).
- **Common defects**: all tabs individually `Tab`-focusable (breaks the
  roving-tabindex expectation); panel content not associated to its tab
  via `aria-labelledby`/`aria-controls`.

### Accordion
- **Roles/attrs**: each trigger is a `<button>` with `aria-expanded`
  reflecting open/closed state and `aria-controls` pointing at its panel;
  panel has appropriate `role="region"` with `aria-labelledby` if it
  should be a landmark (optional, use sparingly to avoid landmark
  clutter).
- **Keyboard**: `Enter`/`Space` toggle the trigger (native `<button>`
  gives this for free); optionally arrow keys move between accordion
  headers.
- **Common defects**: trigger implemented as a `<div>`/`<h3>` with a
  click handler and no `<button>`/keyboard support; `aria-expanded`
  missing or not kept in sync with actual visual state.

### Menu / Menu Button
- **Roles/attrs**: trigger button has `aria-haspopup="menu"` and
  `aria-expanded`; menu container `role="menu"`; items `role="menuitem"`
  (or `menuitemcheckbox`/`menuitemradio` as applicable).
- **Keyboard**: `Enter`/`Space`/`Down` on trigger opens menu and moves
  focus to first item; `Up`/`Down` move among items; `Escape` closes and
  returns focus to trigger; typing a character jumps to matching item.
- **Common defects**: using native application-menu semantics (`role=
  "menu"`) for what is actually simple navigation; APG explicitly warns
  `menu`/`menuitem` are for widgets that behave like desktop application
  menus, not general navigation lists (a common over-application of ARIA).

### Tooltip
- **Roles/attrs**: `role="tooltip"` on the popup content;
  `aria-describedby` on the triggering element pointing at the tooltip's
  id (use `aria-labelledby` only if the tooltip *is* the element's name,
  which is unusual).
- **Keyboard/interaction**: appears on both `:hover` and keyboard `:focus`
  of the trigger (never hover-only); dismissible via `Escape` without
  moving focus; does not appear only transiently in a way that a
  screen-reader user can't get enough time to perceive (ties to WCAG
  1.4.13 Content on Hover or Focus).
- **Common defects**: hover-only tooltip with no focus-triggered
  equivalent (invisible to keyboard users entirely).

## 3. Anti-Pattern → Fix Tables by Framework

### Plain HTML

| Anti-pattern | Fix |
|---|---|
| `<div onclick="...">Submit</div>` | `<button type="button" onclick="...">Submit</button>` |
| `<img src="chart.png">` (no alt) | `<img src="chart.png" alt="Quarterly revenue chart showing 12% growth">` |
| `<input type="text" placeholder="Email">` (no label) | `<label for="email">Email</label><input id="email" type="text">` |
| `<div class="heading-lg">Section Title</div>` | `<h2>Section Title</h2>` (correct level for hierarchy) |
| `<a href="#" onclick="doThing()">click here</a>` | `<button type="button" onclick="doThing()">Download report</button>` (avoid `href="#"` for JS-only actions; use a real `<button>`) |
| `outline: none;` on `a, button, input` with nothing else | `:focus-visible { outline: 2px solid #___; outline-offset: 2px; }` |

### React / JSX

| Anti-pattern | Fix |
|---|---|
| `<div onClick={handleClick}>Delete</div>` | `<button type="button" onClick={handleClick}>Delete</button>` |
| `<span onClick={toggle} className="icon-close" />` (icon-only, no accessible name) | `<button type="button" onClick={toggle} aria-label="Close dialog"><CloseIcon aria-hidden="true" /></button>` |
| Custom `<Select>` built from `<div>`s with no roles | Use `role="combobox"`/`role="listbox"`/`role="option"` per APG Combobox pattern, or adopt an audited headless library (Radix UI, React Aria, Headless UI) that implements the pattern for you. |
| `dangerouslySetInnerHTML` injecting an image/icon with no alt equivalent | Ensure the injected markup itself carries `alt`/`aria-hidden` correctly; don't assume sanitization implies accessibility. |
| Modal built with plain `useState` show/hide, no focus management | Use `aria-modal="true"`, `role="dialog"`, and either a focus-trap utility or a library-provided Dialog primitive (Radix `Dialog`, React Aria `Dialog`) that implements APG focus behavior. |
| `<input aria-label="Search" placeholder="Search" />` only, no visible label at all in a data-heavy form | Prefer a visible `<label>` (`className="sr-only"` if visual design truly requires hiding it) over `aria-label` alone; visible labels help low-vision/cognitive users too, not just AT users. |

### Vue

| Anti-pattern | Fix |
|---|---|
| `<div @click="submit">Submit</div>` | `<button type="button" @click="submit">Submit</button>` |
| `<img :src="url">` with no `alt` binding | `<img :src="url" :alt="descriptiveAltText">` |
| Custom `v-model` input component with no `<label>` wiring | Bind `:id` on the input and `for` on a paired `<label>`, or forward `aria-label`/`aria-labelledby` props through the component. |
| `<transition>` toggling content visibility with `v-if` and no `aria-live` on the container | Wrap the dynamic region in an element with `aria-live="polite"` (persistent in the DOM, only its content changes) so screen readers announce the update. |
| Custom dropdown/menu built with raw `v-for` + click handlers, no roles | Use `role="menu"`/`"listbox"` + `role="menuitem"`/`"option"` per the matching APG pattern, or an accessible component library (Headless UI for Vue, PrimeVue, etc.) rather than hand-rolling ARIA. |

## 4. Color Contrast: Formulas and Thresholds

WCAG 2.x contrast is computed from **relative luminance**, per the WCAG
contrast formula (https://www.w3.org/TR/WCAG22/#dfn-relative-luminance and
`#dfn-contrast-ratio`):

1. For each of R, G, B (as sRGB values 0–1):
   `C = C_srgb / 12.92` if `C_srgb ≤ 0.03928`, else
   `C = ((C_srgb + 0.055) / 1.055) ^ 2.4`
2. Relative luminance: `L = 0.2126*R + 0.7152*G + 0.0722*B`
3. Contrast ratio between the lighter (`L1`) and darker (`L2`) color:
   `(L1 + 0.05) / (L2 + 0.05)`, where `L1` is always the greater luminance.
4. Ratio ranges from 1:1 (no contrast, identical colors) to 21:1 (black on
   white, maximum contrast).

**Thresholds (WCAG 2.2):**

| Content type | AA minimum | AAA minimum |
|---|---|---|
| Normal text | 4.5:1 (SC 1.4.3) | 7:1 (SC 1.4.6) |
| Large text (≥18pt / 24px regular, or ≥14pt / 18.66px bold) | 3:1 (SC 1.4.3) | 4.5:1 (SC 1.4.6) |
| UI components & graphical objects (icons, form field borders, focus indicators) | 3:1 (SC 1.4.11) | no AAA-specific SC |
| Incidental / disabled / decorative / logo text | Exempt from 1.4.3 | Exempt |

When reviewing code, compute the ratio directly from the two hex/RGB
values involved wherever both are static (design tokens, Tailwind config,
hardcoded hex): this is a High-confidence, code-level-verifiable finding.
When either color is computed at runtime from user data/theme state you
cannot resolve statically, say so and mark the finding Moderate confidence,
recommending a runtime/automated-tool check (axe, Lighthouse, or a contrast
checker against the rendered page).

## 5. Touch Target Size (WCAG 2.5.8, AA, new in 2.2)

- Minimum target size: **24×24 CSS pixels**, unless one of these
  exceptions applies: **Spacing** (target is smaller but has ≥24px of
  clear space to the nearest adjacent target, measured center-to-center
  minus radii), **Equivalent** (an equivalent same-function control
  elsewhere already meets the minimum), **Inline** (the target is in a
  sentence/block of text), **Essential** (the target's specific size is
  legally/functionally required, e.g. a signature pad).
- Note: this is looser than the commonly-cited platform guidance
  (Apple HIG recommends 44×44pt, Android Material Design recommends
  48×48dp); WCAG 2.5.8 is the *minimum legal/conformance* floor, not the
  recommended target; recommend teams design to platform guidance and
  treat 24×24 as the absolute floor.

## 6. Legal/Regulatory Landscape: Technical Detail

This is technical/citation detail supporting `SKILL.md` §14, which owns
the disclaimer language and the "not legal advice" framing. Do not restate
the disclaimer here; cross-reference it.

- **Section 508** (U.S. Rehabilitation Act, as revised, effective January
  2018) incorporates WCAG 2.0 Level A and AA success criteria by reference
  for ICT (information and communication technology) procured or developed
  by U.S. federal agencies
  (https://www.section508.gov/manage/laws-and-policies/). It does not
  separately define its own technical criteria for web content; treat
  "Section 508 compliant" as equivalent to "WCAG 2.0 AA conformant" for web
  content specifically. WCAG 2.1/2.2's newer criteria (e.g. 2.5.8 Target
  Size, 1.3.5 Identify Input Purpose) are best practice beyond the strict
  508 floor but are increasingly referenced in updated procurement
  language.
- **ADA Title III** (U.S. Americans with Disabilities Act) contains no
  statutory web-accessibility technical standard. DOJ's 2022 guidance
  (https://www.ada.gov/resources/web-guidance/) and the substantial
  majority of settled/litigated web-accessibility cases point to
  **WCAG 2.1 Level AA** as the practical benchmark, but this is
  interpretive/case-law convention, not codified regulatory text; do not
  cite a specific ADA section number the way this reference cites WCAG SC
  numbers.
- **EAA (European Accessibility Act)** (Directive (EU) 2019/882),
  transposed into national law across EU member states, with the
  compliance deadline reached **28 June 2025** for in-scope products and
  services (e-commerce, banking, e-books, telecom, passenger transport
  self-service terminals, and more). It requires conformance with
  **EN 301 549**, the EU's harmonized ICT accessibility standard, which in
  turn incorporates **WCAG 2.1 Level AA** as its web-content requirement
  (https://ec.europa.eu/social/main.jsp?catId=1202). Treat "EAA
  conformant" for web content as equivalent to "WCAG 2.1 AA conformant"
  plus the EAA's additional product-specific (non-web) requirements this
  skill does not cover.
- **Other regional frameworks** (e.g. Canada's Accessible Canada Act /
  Ontario's AODA, Australia's Disability Discrimination Act) exist and
  typically also converge on a WCAG 2.x AA baseline; name the applicable
  one only when the codebase context makes the jurisdiction clear.

## 7. WCAG 3.0: Forward-Looking Note

WCAG 3.0 (https://www.w3.org/TR/wcag-3.0/) is a W3C Working Draft, not a
ratified Recommendation, and is expected to differ substantially from the
2.x series, including a proposed shift from pass/fail success criteria to
a graded scoring model closer to this skill's own severity-spectrum
philosophy (§2, §6 of SKILL.md). Do not cite WCAG 3.0 as a conformance
requirement in findings; it may be mentioned as directional context only
("this issue would likely also be flagged under WCAG 3.0's draft scoring
approach"), never as the basis for a Pass/Fail/severity determination.

## 8. Sources

- WCAG 2.2, W3C Recommendation (5 October 2023): https://www.w3.org/TR/WCAG22/
- WCAG 2.2 "How to Meet" Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/
- WAI-ARIA 1.2, W3C Recommendation: https://www.w3.org/TR/wai-aria-1.2/
- WAI-ARIA Authoring Practices Guide (APG): https://www.w3.org/WAI/ARIA/apg/
- Section 508 (U.S. Access Board / GSA guidance): https://www.section508.gov/
- ADA Title III web guidance (U.S. DOJ, 2022): https://www.ada.gov/resources/web-guidance/
- European Accessibility Act (Directive (EU) 2019/882) and EN 301 549: https://ec.europa.eu/social/main.jsp?catId=1202
- WCAG 3.0, W3C Working Draft (forward-looking, non-normative for this
  skill's purposes): https://www.w3.org/TR/wcag-3.0/
- axe-core rule descriptions (Deque Systems): https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md
- eslint-plugin-jsx-a11y rule set: https://github.com/jsx-eslint/eslint-plugin-jsx-a11y
- MDN Web Docs, Accessibility section: https://developer.mozilla.org/en-US/docs/Web/Accessibility

These are public, ratified (or, for WCAG 3.0, explicitly marked draft)
standards documents, not company-proprietary or reverse-engineered
research; this reference cites them directly as primary sources rather
than treating them as an unverified reconstruction of a vendor's internal
methodology.

## 9. Native Mobile Accessibility: iOS / Android / Desktop

`SKILL.md`'s frontmatter and scope note (§1) claim coverage of
"mobile/desktop where applicable." WCAG/ARIA are web-content standards;
they do not directly govern native app UI toolkits, so this section names
the platform-native equivalents a reviewer should check for when the code
under review is SwiftUI/UIKit, Jetpack Compose/Android Views, or an
Electron/native-desktop AT bridge, rather than silently applying web ARIA
vocabulary to non-web code.

| Concern (POUR-equivalent) | iOS (UIKit/SwiftUI) | Android (Views/Compose) |
|---|---|---|
| Accessible name/description | `accessibilityLabel` / `.accessibilityLabel()`; `accessibilityHint` for supplementary context | `contentDescription`; `Modifier.semantics { contentDescription = ... }` |
| Role/trait | `accessibilityTraits` (`.button`, `.header`, `.link`, ...) | `role` in `Modifier.semantics` (`Role.Button`, etc.), or the widget's native class (e.g. `Button`) which exposes its role via `AccessibilityNodeInfo` automatically |
| State (expanded/selected/checked) | `accessibilityValue`, `.accessibilityAddTraits(.isSelected)` | `stateDescription`, `Modifier.semantics { selected = ... }`, `toggleableState` |
| Grouping/hierarchy | `accessibilityElements`, `.accessibilityElement(children: .combine)` | `Modifier.semantics(mergeDescendants = true)` |
| Focus order (screen-reader) | VoiceOver follows on-screen visual order by default; `accessibilitySortPriority` overrides it | TalkBack follows layout/traversal order; `Modifier.semantics { traversalIndex = ... }` overrides it |
| Live announcements | `UIAccessibility.post(notification: .announcement, argument:)` | `View.announceForAccessibility()`, or `LiveRegionMode` in Compose semantics |
| Touch target size | Apple HIG recommends 44×44pt minimum | Material Design recommends 48×48dp minimum (both stricter than WCAG 2.5.8's 24×24 CSS px floor; see §5) |
| Dynamic text / reflow equivalent | Support Dynamic Type (`UIFont.preferredFont(forTextStyle:)`, `.dynamicTypeSize()`) | Respect user font-scale (`sp` units, not fixed `dp`, for text) |
| Reduced motion | `UIAccessibility.isReduceMotionEnabled` | `Settings.Global.ANIMATOR_DURATION_SCALE` / `AccessibilityManager` reduce-motion signal |
| Manual AT testing tool | VoiceOver (Settings > Accessibility > VoiceOver) | TalkBack (Settings > Accessibility > TalkBack); Accessibility Scanner app for automated Android checks |

**What this skill can and cannot claim on native mobile code:** it can
reliably flag the *structural* absence of an accessible name/role/state
API call on a custom control (analogous to the web "clickable div" check),
because that is a static, code-level fact. It cannot verify VoiceOver/
TalkBack's actual announcement behavior, gesture-navigation interaction,
or Dynamic Type/font-scale rendering; those require running the app on
device or simulator with the AT enabled, exactly as §7 of `SKILL.md`
requires for web AT behavior. Treat any native-mobile finding from static
code review alone as Moderate/Low confidence unless the missing API is
unambiguous (e.g. a custom `UIControl` subclass or Compose `clickable`
modifier with no semantics block at all).

This table is deliberately not exhaustive: Electron/cross-platform
desktop frameworks each bridge to the OS accessibility API differently
(e.g. Electron relies on Chromium's underlying UIA/NSAccessibility/ATK
bridge) and should be reviewed against that specific framework's
accessibility documentation rather than assumed to inherit web ARIA
semantics just because the code is written in HTML/JS.
