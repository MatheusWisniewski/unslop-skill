# Pass 2 — Resilience, Forms & Accessibility (`STA`, `FRM`, `A11Y`)

> **Precedence:** `A11Y`, `FRM`, and `STA` outrank purely visual/aesthetic rules (`SUB`, `SLOP`, `COL`, `GEO`, `TYP`).

---

## `[STA]` States, Data Resilience & Perceived Speed
* **`[STA-01]` Canonical 6-state matrix `[visual]`:** Design and verify every data-driven view across: `empty (0)`, `single (1 — no awkward stretching)`, `ideal (6–12)`, `overflow (100+ — pagination/virtualization/search/sort)`, `loading`, and `error`.
* **`[STA-02]` Actionable empty & zero-result states `[visual]`:** Empty states explain what belongs in the view and offer 1 clear primary CTA (plus optional templates/examples). Zero-result search/filter states always provide a one-click `"Clear filters"` escape hatch.
* **`[STA-03]` Anti-flicker loading & skeleton handoff `[visual]`:** Use 1:1 layout-matched skeletons or inline button spinners to avoid layout jumps, and **cross-dissolve skeletons directly into live content** rather than harshly swapping the DOM. Delay showing a spinner/skeleton by `~150–300ms` so fast responses never flicker, and once shown keep it visible for `≥300ms` to avoid jarring blinks.
* **`[STA-04]` Optimistic UI, Doherty threshold & predictive prefetch `[auto]`:** Target `<400ms` perceived response (Doherty threshold). For low-risk frequent mutations (toggles, likes, renames, copy), update UI optimistically and roll back cleanly with clear feedback on failure. Show feedback next to its trigger (e.g., inline checkmark on copy) rather than firing a distant toast. Prefetch likely routes/data on pointer trajectory (saves `100–200ms` over hover-only prefetch).
* **`[STA-05]` Isolated partial failure, Retry & offline shell `[auto]`:** Wrap independent widgets/panels in error boundaries so one failing call never crashes the page. On failed requests, explain what happened and show an inline **Retry** button—never an infinite spinner or a blank screen. Render the app shell and cached/critical UI immediately; never block the entire screen on non-critical requests.
* **`[STA-06]` Long-string & localization resilience `[visual]`:** Test 60-char names, long unbroken URLs, and verbose locales (German/Portuguese). Apply `min-w-0` on flex/grid children, explicit `truncate`, `break-words`, or `overflow-wrap: anywhere` (for unbroken URLs/tokens so pages never scroll sideways), and CSS logical properties (`margin-inline`, `padding-inline`, `text-align: start`) for RTL/i18n readiness.
* **`[STA-07]` Permission & locked states `[visual]`:** Render clear locked/upgrade states with actionable next steps instead of broken controls or raw `403` errors.
* **`[STA-08]` Data-viz & chart resilience `[visual]`:** Use colorblind-safe palettes with direct labels (not legend-only color coding), provide an accessible table/summary fallback, and handle zero/sparse/dense series cleanly.

---

## `[FRM]` Forms, Validation & Data Recovery
* **`[FRM-01]` Never wipe user input or block paste `[auto]`:** Preserve all entered form values and filter states on validation or server errors. **Never block paste** (passwords, emails, OTPs)—accept messy input (spaces, dashes, casing) and normalize/validate gracefully (Postel's law).
* **`[FRM-02]` Inline scoped errors (`aria-describedby`) `[auto]`:** Attach validation errors directly to the offending field via `aria-describedby` + `aria-invalid="true"`, not solely in a top banner.
* **`[FRM-03]` Reward early, punish late `[auto]`:** Validate on blur or submit (never on the first keystroke), and only re-check on keystroke *after* a field has shown an error so errors clear immediately as the user fixes them. Wrap inputs in `<form>` so `Enter` submits natively.
* **`[FRM-04]` Upfront format hints, modern autocomplete & auto-grow `[grep]`:** Omit obvious helper text; show expected formats (dates, passwords, phone) upfront. Use semantic `type="email"|"tel"|"url"`, `inputMode="numeric"`, and accurate `autocomplete` (`"one-time-code"` for SMS/2FA OTPs, `"username webauthn"` for passkey Conditional UI; disable `spellcheck` on codes/usernames). Progressively enhance multi-line textareas with `field-sizing: content`.
* **`[FRM-05]` Style `:autofill` `[grep]`:** Explicitly style `:-webkit-autofill` so browser autofill preserves text/background contrast in both light and dark modes.
* **`[FRM-06]` Lifecycle-scoped submit button `[auto]`:**
  - *Pre-submit:* Keep submit clickable rather than silently disabling it; on click, focus the first invalid field and explain what is missing.
  - *In-flight async:* Disable submit with an inline spinner and `aria-busy="true"` to prevent double-submission.
* **`[FRM-07]` Unsaved-changes guard `[auto]`:** Warn before navigating away or dismissing a modal/drawer (`IA-08`) when a form is dirty. Toggles in settings that save immediately should take effect without a redundant "Save" button.
* **`[FRM-08]` File uploads & dropzones `[visual]`:** Require reactive drag-over feedback + picker fallback, honest `%`/speed/ETA progress, in-memory inline Retry on failure, tangible thumbnail/metadata previews (`Replace`/`Remove`), and independent per-file queues — see `references/component-patterns.md` (`[UPL-01..05]`).

---

## `[A11Y]` Accessibility & Assistive Tech (WCAG 2.2)
* **`[A11Y-01]` Contrast (WCAG 2.2 SC 1.4.3 & 1.4.11) `[visual]`:** Enforce `≥4.5:1` for normal text and `≥3:1` for large text, meaningful icons, focus indicators, and boundaries needed to identify interactive controls (inputs, checkboxes, toggles). Decorative container hairlines (`COL-05`) are exempt from 3:1 when separation is already clear.
* **`[A11Y-02]` Never rely on color alone `[visual]`:** Pair status colors (red/green/amber) with icons, text labels, or patterns.
* **`[A11Y-03]` Visible `:focus-visible` rings `[grep]`:** Never strip `outline: none` without a `≥3:1` contrast `:focus-visible` replacement (use `outline` with `outline-offset` or `box-shadow` that follows `border-radius`).
* **`[A11Y-04]` Focus containment & restoration `[auto]`:** Use native `<dialog>.showModal()` (which natively marks background `inert` and handles `Escape`—do *not* layer a redundant JS focus trap on top) or Radix/React Aria Dialog; always restore focus to the trigger element on close.
* **`[A11Y-05]` Keyboard ergonomics & roving `tabindex` `[auto]`:** Use arrow-key (`↑`/`↓`/`←`/`→`) navigation with roving `tabindex` in toolbars, tabs, menus, and sequential lists (`⌘K` for command menus where appropriate). Ensure `skip-to-content` link exists on multi-nav pages.
* **`[A11Y-06]` Semantic interactive elements `[grep]`:** Use native `<button>` for actions and `<a href>` for navigation—never clickable `<div>` or `<span>`. Disabled buttons must not own hover-only tooltips (they are unreachable by keyboard).
* **`[A11Y-07]` Live regions & persistent error toasts `[auto]`:** Announce toasts, async status updates, and non-fatal feedback via `aria-live="polite"` / `role="status"`. Reserve `aria-live="assertive"` / `role="alert"` strictly for critical/blocking failures, and never auto-dismiss error or action-required toasts—keep them visible until manually closed (`TYP-06`).
* **`[A11Y-08]` Sequential headings & image `alt` policy `[grep]`:** Never skip heading levels (`h1` → `h4`) for visual sizing; decouple font size from heading tag. Render meaningful images with `<img>` + descriptive `alt`; mark purely decorative images/SVGs `alt=""` or `aria-hidden="true"`; give HTML/CSS illustrations an explicit `aria-label`.
* **`[A11Y-09]` Associated labels `[grep]`:** Every input must have a visible `<label for>` / `<label htmlFor>` (never rely on `placeholder` alone). Clicking the label must focus the control; icon-only search/toolbar inputs must provide `aria-label` or `aria-labelledby`.
* **`[A11Y-10]` Reflow, zoom & user-preference media `[visual]`:** Zero overlap, clipping, or 2D scroll at `320px` width and `200%` zoom (WCAG 1.4.10). Prevent sticky headers/footers from obscuring focused or anchored (`[id]`) elements using `scroll-padding-top` / `scroll-margin-top` matched to the sticky header's height (WCAG 2.4.11). Provide single-pointer button alternatives for any drag-and-drop interaction (WCAG 2.5.7). Honor `@media (prefers-reduced-transparency: reduce)` (raise background opacity, drop blur), `prefers-contrast: more` (solid backgrounds + defined borders), and `forced-colors: active` (include `border: 1px solid transparent` on shadow-only cards so High Contrast Mode renders edges).
