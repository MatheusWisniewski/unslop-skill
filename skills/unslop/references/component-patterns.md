# Component Patterns — Widget-Specific UX & Resilience

> **Extensible playbook:** Keep Pass 1–4 universal and `signature-craft.md` focused on visual/motion/CSS craft. Add deep, component-specific standards here (tables, editors, uploaders, command palettes, etc.) and load this file on demand whenever matching widgets exist in the screen or repo.

---

## 1. File Upload & Dropzones (`UPL`)

* **`[UPL-01]` Drag-over feedback & accessible fallback `[visual]`:** React immediately on `dragenter`/`dragover` with a clear border highlight, subtle surface/glow cue, and copy switching to `"Release to upload"` (show accepted formats and max file size upfront). Track drag depth with a counter so dragging over child elements never flickers `dragleave`. Always pair drag-and-drop with a keyboard-accessible file-picker `<button>` (WCAG 2.5.7).
* **`[UPL-02]` Honest determinate progress `[visual]`:** Never hide uploads behind an indeterminate spinner. Display filename, file size, exact `%` progress bar (`tabular-nums`), transfer speed (e.g., `2.5 MB/s`), and ETA (e.g., `8s left`) so users can decide whether to wait or walk away.
* **`[UPL-03]` In-memory failure recovery & inline Retry `[auto]`:** Never wipe a selected file or force re-selection if an upload fails mid-flight (e.g., connection lost at 90%). Keep the `File` reference in memory, explain what happened (e.g., `Upload failed · Connection lost`), and provide an inline **Retry** button alongside Cancel/Remove.
* **`[UPL-04]` Tangible upload preview `[visual]`:** A filename alone is not feedback. Render a preview card with a real image thumbnail (`URL.createObjectURL`, revoked on unmount/removal) plus dimensions for media (or a clear file-type badge for documents), filename, file type, formatted size, completion state, and direct **Replace** / **Remove** actions.
* **`[UPL-05]` Independent multi-file queue `[auto]`:** Give every file its own lane with per-file progress, an aggregate queue summary (e.g., `2 of 5 · 1 failed`), and isolated retry/cancel controls so one failing file never cancels or blocks the rest of the batch.

---

## 2. Data Tables & Row Actions (`TBL`)

* **`[TBL-01]` Horizontal hairlines only & quiet headers `[visual]`:** Drop vertical column borders and full cell grids; separate rows with subtle `1px` horizontal hairlines only (`SUB-01`). Keep `<thead>` visually subordinate to the data—avoid heavy solid high-contrast header bars; use a quiet surface with muted secondary text (still `≥4.5:1` per `A11Y-01`) at a compact meta scale (`12px` / `0.75rem`, weight `500`; sentence case or restrained CSS `text-transform: uppercase` with `+0.05em` tracking per `TYP-02`, never illegible `10px` spam).
* **`[TBL-02]` Numeric right-alignment & uniform column formatting `[visual]`:** Left-align text columns and **right-align numeric/currency columns along with their `<th>` headers**, pairing `font-variant-numeric: tabular-nums` (`TYP-03`) with one consistent format per column (same currency placement, fixed decimal precision, and one date format across every row) so digits and decimals align vertically for instant scanning.
* **`[TBL-03]` Scannable status pills `[visual]`:** Render row statuses as compact, soft-tinted pills with a leading status dot and a single concise title-case/sentence-case word (e.g., `Paid`, `Pending`, `Refunded`, `Failed`—never shouting `PAID!`), using hue-tinted text (`COL-04`) that meets `≥4.5:1` contrast (`A11Y-01`, `A11Y-02`).
* **`[TBL-04]` Quiet row actions (`⋯` menu by default) `[visual]`:** Never render rows of filled or bordered action buttons inside table cells that crowd out primary data columns. Default to collapsing row actions into a single `⋯` overflow menu per row (link the primary entity cell—e.g., Name/Order ID—directly instead of adding a "View" button); expose at most `1–2` compact unbordered inline icons *only* when a workflow demands single-click frequency on every row.
* **`[TBL-05]` Overflow menu & destructive isolation `[visual]`:** Render the `⋯` overflow menu in a portal with viewport flipping (`IA-08`). Isolate destructive actions (`Delete`) at the bottom of the menu behind a separator (with confirmation or undo per `IA-01`/`IA-07`) rather than placing an unguarded Delete icon flush beside Edit.
* **`[TBL-06]` Unambiguous icon tooltips & touch hit areas `[auto]`:** Pair every inline row icon button (and the `⋯` trigger) with an `aria-label` and a hover/focus tooltip (`MOT-06` sibling-skip cadence) while maintaining `≥24×24px` (`44×44px` on touch via `::after`) hit targets (`MOB-01`) and never hiding the sole action behind `:hover` (`MOB-03`).

---

## 3. Checkout & Option Selectors (`CHK`)

* **`[CHK-01]` Concrete dates over mental calendar math `[visual]`:** Never force users to count business days across weekends (`"3–5 working days"`, `"in 5 business days"`). Compute and display explicit locale-formatted arrival dates or date ranges (`"Tomorrow, 26 Mar"`, `"Mon 30 Mar – Wed 1 Apr"` via `Intl.DateTimeFormat`) so the real outcome is immediate.
* **`[CHK-02]` Outcome-first option hierarchy `[visual]`:** In selectable option/radio cards (delivery methods, shipping speeds, appointment slots, plan tiers), lead with the user-facing outcome (arrival date or concrete result) as the primary headline, and demote internal method or carrier labels (`"Standard Delivery"`, `"Express"`) to smaller muted secondary copy underneath.
* **`[CHK-03]` Single right-aligned price edge `[visual]`:** Never bury costs inline with middots (`"One-Day Delivery · £4.99"`). Separate prices and labels (`£4.99`, `Free`) onto a single right-aligned vertical edge with `tabular-nums` (`TYP-03`, `GEO-02`) so options compare down one clean column without horizontal hunting.
* **`[CHK-04]` Sensible non-predatory default selection `[auto]`:** Pre-select one sensible, user-beneficial default (e.g., standard/free or most common option) in required single-choice radio groups so the primary CTA is immediately active instead of starting disabled (`FRM-06`). **Dark-pattern guardrail (`AIUX-05`):** Never pre-select paid upgrades, add-on insurance, optional tips, or marketing opt-ins.

---

## 4. Search & Command Palettes (`SRH`)

* **`[SRH-01]` Instant access & live typeahead `[auto]`:** Bind `⌘K` / `Ctrl+K` globally to open command palettes from any view (instant open with no entrance delay per `MOT-02`). Show live results as the user types instead of forcing a full-page submit-and-spinner reload, debouncing remote queries and aborting/ignoring out-of-order responses so stale payloads never overwrite newer keystrokes.
* **`[SRH-02]` Match highlighting & grouped results `[visual]`:** Bold or highlight the matched characters inside each result (rendered safely as text nodes—never raw HTML) so users immediately see *why* each item matched. Group heterogeneous results by entity type (`Pages`, `People`, `Actions`) under clear section labels rather than mixing them in one flat list.
* **`[SRH-03]` Keyboard-first combobox (`aria-activedescendant`) `[auto]`:** Pre-select the top result in command palettes and quick-switchers so `Enter` works immediately. Let `↑`/`↓` move the active row while **keeping DOM focus inside the text input** (`role="combobox"` + `aria-activedescendant`) so users can keep typing or backspacing seamlessly.
* **`[SRH-04]` Useful empty state & per-item removal `[visual]`:** When the input is empty, show recent searches or top quick actions instead of a blank void. Let users remove individual recent items via an accessible `×` button (`aria-label`) that remains reachable via keyboard focus and touch (never hover-only per `MOB-03`).
* **`[SRH-05]` Stale-while-fetching & actionable zero-results `[visual]`:** On slow networks, never wipe prior results into a blank spinner box—keep existing results visible at subtly reduced opacity with a compact inline spinner inside the input edge, swapping in-place once new results land. On zero matches, echo the query and offer concrete next steps (`Clear filters`, `Search all…`, or `+ Create "…"`) instead of a dead-end `"No results."` (`STA-02`).
* **`[SRH-06]` Inline clear & two-stage `Escape` `[auto]`:** Place an accessible `×` clear button inside the right edge of the input when non-empty (`SUB-05`, restoring focus to the input on click). Handle `Escape` in two stages: first `Escape` clears a non-empty query back to the empty/recent state; a second `Escape` on an empty input closes the palette or popover (`IA-08`).
