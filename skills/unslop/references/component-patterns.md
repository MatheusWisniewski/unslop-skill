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

* **`[TBL-01]` Compact row-action budget (`≤3` inline icons) `[visual]`:** Never render a row of filled labeled buttons inside table cells that crowds out primary data columns. Keep at most `2–3` high-frequency primary actions as compact icon buttons inline (prefer linking the primary entity cell—e.g., Name/Order ID—directly over spending a dedicated inline "View" button) so data columns remain visible.
* **`[TBL-02]` Overflow menu & destructive isolation `[visual]`:** Collapse all secondary row actions (`Copy`, `Export`, `Share`, `Archive`, etc.) into a single `…` overflow menu rendered in a portal with viewport flipping (`IA-08`). Isolate destructive actions (`Delete`) at the bottom of the overflow menu with a separator (or clearly distinguished + confirmation/undo per `IA-01`/`IA-07`) rather than placing an unguarded Delete icon flush beside Edit.
* **`[TBL-03]` Unambiguous icon tooltips & touch hit areas `[auto]`:** Pair every inline row icon button with an `aria-label` and a hover/focus tooltip (with `MOT-06` sibling-skip cadence) so compact icons stay self-explanatory without adding column width, while maintaining `≥24×24px` (`44×44px` on touch via `::after`) hit targets (`MOB-01`) and never hiding the sole action behind `:hover` (`MOB-03`).
