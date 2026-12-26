# Pass 1 — Subtract, Anti-Slop & Information Architecture (`SUB`, `SLOP`, `IA`)

> **Order rule:** Delete dead chrome and fix hierarchy *before* restyling. Respect Gate 0 precedence (`User Request > Repo DS/Brand > A11Y/FRM/STA > rest`).

---

## `[SUB]` Structural Subtraction
* **`[SUB-01]` Redundant dividers `[visual]`:** Remove `<hr>` and `border-b` between list items, settings rows, or chips *only when* spacing or surface contrast (`COL-05`/`COL-06`) already groups them clearly. Keep hairlines in dense tables/ledgers where the eye needs a horizontal track.
* **`[SUB-02]` Restated copy `[judgment]`:** Delete subtitles, eyebrows, or captions that merely paraphrase the heading immediately above them.
* **`[SUB-03]` Card-inside-card nesting `[visual]`:** Never wrap a map, chart, table, or image inside a padded card inside another card. Bleed media cleanly to its parent's edges.
* **`[SUB-04]` Duplicate visual mechanisms `[judgment]`:** Remove redundant *visual* feedback doing one job (e.g., progress bar *and* step counter, decorative icon repeating adjacent text). **Precedence:** Never remove accessible text labels (`GEO-07`, `A11Y-02`) or `aria-live` status announcements (`A11Y-07`).
* **`[SUB-05]` Bolted-on input controls `[visual]`:** Place secondary input actions (clear, search, unit, paste) *inside* the input wrapper (with proper padding so clicking them focuses the input) rather than floating beside it.
* **`[SUB-06]` Premature & dead chrome `[grep]`:** Hide controls irrelevant to the current state (e.g., "Export" on an empty canvas, or bulk toolbar actions like `Select all`/`Archive`/`Delete` on an empty list/inbox—leave only the primary empty-state CTA) and remove or implement stubbed `href="#"`, `onClick={() => console.log(...)}`, or no-op buttons/orphan banners.
* **`[SUB-07]` Flattened container nesting `[grep]`:** Collapse redundant wrapper `<div>`s that add gratuitous padding and flatten visual hierarchy.

---

## `[SLOP]` AI Slop Fingerprints *(apply only where no explicit brand mandate exists)*
* **`[SLOP-01]` Default purple/indigo gradients `[grep]`:** Eliminate purple-to-blue gradients and cyan-on-dark gradients used without an explicit brand mandate.
* **`[SLOP-02]` Gradient text headings & accented-word cliché `[grep]`:** Remove `bg-clip-text text-transparent` on hero headings (if kept by brand mandate, unset gradient on `::selection`). Do not single out one word in a headline with italic, color, or weight—use a deliberate line break for emphasis instead.
* **`[SLOP-03]` Glassmorphism on empty backgrounds `[grep]`:** Remove `backdrop-blur` when there is no rich imagery or scrolling content behind the surface to blur.
* **`[SLOP-04]` Card-itis, ghost cards & fake chrome `[visual]`:** Break up 4+ identical rounded shadowed cards (especially the "hero + 3 feature cards" template). Avoid colored left/side accent stripes on cards, "ghost cards" (visible hairline border + wide soft shadow together), glow/spotlight halos, decorative grid/stripe backgrounds, and fake hand-drawn browser window chrome (traffic lights/URL pills) or div-faked product UI when a real component or screenshot exists. Use varied layout rhythms, editorial lists, bento/asymmetric grids, or open typographic layouts.
* **`[SLOP-05]` Icon-in-a-rounded-square & sparkle clichés `[visual]`:** Remove repeated tinted rounded-square icon boxes (`bg-indigo-100 rounded-xl p-3`) and `✦` sparkle tiles as shorthand for AI. Do not use monospace as a "technical" costume outside code, data, and measurements. State what the feature does in plain copy.
* **`[SLOP-06]` Emoji as UI icons `[grep]`:** Replace raw emojis (`🚀`, `✨`, `🔥`) in product chrome with a single coherent SVG icon library.
* **`[SLOP-07]` Pill-badge, numbering & marketing crutch spam `[visual]`:** Delete decorative eyebrow/kicker pills (`"New"`, `"Beta"`, `"AI-Powered"`, pulsing green dots) above headings, fake `01 / 02 / 03` numbering on non-sequential lists, bouncing scroll arrows, tilted stamps, and decorative marquee strips. **Badges are for exceptions:** don't tag every normal/default/healthy item (`Active`, `Normal`, `Synced`)—reserve badges for states that deviate or need attention (`Overdue`, `Failed`, `Draft`, `Pending`) so they stay a real signal. Keep labels only where they name something real (`<figcaption>`, `<th>`, `<label>`, byline).
* **`[SLOP-08]` Anti-slop over-correction `[judgment]`:** Do not "fix" purple SaaS slop by swapping to cream + thin serif + terracotta/italic accent + pill buttons, or `bg-purple-600` → `bg-emerald-700`. Derive palette and type from the product domain.
* **`[SLOP-09]` Domain specificity test `[judgment]`:** Avoid generic layouts/copy that could belong to any competitor; anchor screens in real domain artifacts, data previews, and concrete terminology.
* **`[SLOP-10]` Hero restraint `[visual]`:** Keep hero headlines ≤ 2 lines, subtext ≤ 20 words, and primary CTA labels on a single unwrapped line.
* **`[SLOP-11]` Honest content `[judgment]`:** Never fabricate metrics, testimonials, logo walls, reviews, or fake `"Thanks, you're on the list"` forms with no backend. Render explicit missing-data placeholders (e.g., `"Venue to be announced"`) instead of inventing facts.

---

## `[IA]` Information Architecture, Hierarchy & Navigation
* **`[IA-01]` Single clear primary action & focal anchor (Hick's Law) `[visual]`:** Establish **1 filled primary CTA** per view (visible above the fold on desktop and mobile)—never place two equal-weight primary buttons side by side (e.g., `Start free trial` + `Subscribe now`). On status, detail, or telemetry screens, lead with the **one primary number or answer** the user came for at focal scale and demote secondary telemetry underneath. Demote secondary actions to ghost/outline buttons or plain text links, collapse `>3` secondary actions into a `More options` / overflow menu, and isolate destructive actions. Eliminate competing focal points.
* **`[IA-02]` Task-driven grouping & real navigation `[judgment]`:** Group UI by user workflow (not database tables/API endpoints). Audit top-level nav against real workflows; remove filler links (propose removals in Mode C if product-owned).
* **`[IA-03]` Progressive disclosure `[visual]`:** Surface only the `2–3` core controls upfront and hide advanced/secondary settings behind tabs, drawers, command palettes (`⌘K`), or collapsed disclosures showing what's inside (e.g., `Advanced · 4 more`) instead of dumping every slider, filter, export, and setting onto one screen.
* **`[IA-04]` Wayfinding & active nav states `[visual]`:** Every screen must answer: *Where am I? Where can I go? What's there? How do I get out?* Use content-specific nav names (`"Invoices"`, `"Library"`) over vague umbrellas (`"Home"`/`"Items"`). Deeply nested views must include breadcrumbs, clear page titles, and an obvious return path. Highlight parent nav items accurately on nested sub-routes (with `aria-current="page"`).
* **`[IA-05]` No stacked modals `[visual]`:** Never open a dialog on top of another dialog; transition content in place, use an inline picker/combobox inside the form, or use a dedicated route/drawer.
* **`[IA-06]` URL-synced state (PII-safe) `[auto]`:** Sync multi-step flows, tabs, filters, and sort order to URL query params / history so browser Back and reload work cleanly. **Security:** Never persist PII, emails, auth tokens, or payment fields in URLs/logs/Referer; validate all parsed URL params against an allowlist.
* **`[IA-07]` Destructive action safety `[auto]`:** Require either an explicit confirmation dialog or an immediate undo toast for deletes, revocations, and irreversible mutations.
* **`[IA-08]` Overlay escape & portal positioning `[auto]`:** Every modal, drawer, and popover must render in a top-layer (`<dialog>`) or portal (no `overflow: hidden` clipping or z-index wars), flip within viewport bounds (Floating UI / Radix), and close on `Escape` and outside click—**except** on dirty forms (`FRM-07`, prompt before discarding edits) and search palettes with a non-empty query (`SRH-06`, first `Escape` clears the query, second closes).
