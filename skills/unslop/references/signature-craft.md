# Signature Craft — High-Polish UI Playbook

> Load during **greenfield design**, **Pass 3/4 polish**, or **gesture/design-system work** after `A11Y`/`FRM`/`STA` fundamentals are solid. Honor Gate 0 precedence (`User Request > Repo DS/Brand > A11Y/FRM/STA > Craft`). Items marked **`[opt-in]`** are expressive/taste-dependent: never force them on routine edits or dense `Operate` apps—apply only when requested or propose 1–2 targeted upgrades for approval.

---

## 1. Lighting, Materials & Machined Surfaces

### Light-Mode Layered Shadows (Single Overhead Light Source)
Use 2–3 hue-tinted layers (tight contact + mid + soft negative-spread ambient). Keep `border: 1px solid transparent` so Windows High Contrast / `forced-colors` still draws an edge.

```css
.card-elevated {
  --shadow-hue: 245 30% 18%; /* match canvas hue, low lightness */
  background: var(--surface-1);
  border: 1px solid transparent; /* forced-colors edge; never pair visible border + wide shadow */
  box-shadow:
    0 1px 1px hsl(var(--shadow-hue) / 0.04),
    0 4px 8px -2px hsl(var(--shadow-hue) / 0.05),
    0 12px 24px -6px hsl(var(--shadow-hue) / 0.06);
}
```

### Dark-Mode Machined Surface & Specular Rim
Do not use drop shadows for dark elevation. Step lightness (`surface-0 < surface-1 < surface-2`) and add a `1px` top catchlight:

```css
.panel-dark {
  background: var(--surface-1); /* e.g., oklch(0.18 0.008 250) on oklch(0.14 0.008 250) */
  border: 1px solid rgb(255 255 255 / 0.08);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 0.06);
}
```

### Machined Primary Button Bevel
Subtle `4%` top-to-bottom lightness shift + inner rim light + crisp tinted contact shadow (skip heavy gloss/neon):

```css
.btn-primary {
  background: linear-gradient(
    to bottom,
    color-mix(in oklch, var(--accent) 96%, white),
    color-mix(in oklch, var(--accent) 96%, black)
  );
  border: 1px solid color-mix(in oklch, var(--accent) 85%, black);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 0.18),
    0 1px 2px rgb(0 0 0 / 0.12);
}
.btn-primary:active:not(:disabled) {
  transform: scale(0.97);
  transition: transform 120ms cubic-bezier(0.23, 1, 0.32, 1);
}
```

### Full-Bleed Canvas & Layered Glass (Only Over Rich Media, Maps, or Scrolling Content)
On `Experience`, `Persuade`, or spatial/map-centric views, let the hero visual or live map **bleed full-bleed edge-to-edge** (`SUB-03`) and float compact detail sheets, pills, or toolbars on top using layered glass (`backdrop-filter: blur()`) with a `1px` specular rim. Never apply glass over empty flat backgrounds (`SLOP-03`), never stack two light translucent layers, and preserve `≥4.5:1` text contrast (`A11Y-01`). Replace hard sticky-header borders with a scroll-edge mask fade:

```css
.toolbar-floating {
  background: rgb(250 250 252 / 0.68);
  backdrop-filter: blur(20px) saturate(180%);
  border-bottom: 1px solid rgb(0 0 0 / 0.06);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 0.45);
}
@media (prefers-reduced-transparency: reduce) {
  .toolbar-floating { background: var(--surface-0); backdrop-filter: none; }
}
```

### Ambient / Environmental Lighting (`Experience` & Media-Backed Views Only) `[opt-in]`
When a screen represents a live environment, time of day, or rich media scene (e.g., daylight vs. night sky, album art, map horizon), derive subtle ambient surface tinting and glass rim catchlights from the active scene so the chrome feels physically present—never spray arbitrary neon halos on dense `Operate` dashboards (`SLOP-04`), and verify `≥4.5:1` text contrast across every lighting state (`A11Y-01`).

### Subtle Grain Dithering (Kills 8-Bit Dark Gradient Banding) `[opt-in]`
Layer a tiny SVG turbulence noise overlay at `opacity: 0.02–0.04` with `pointer-events: none` over large dark gradients so color ramps feel filmic instead of banded.

### Eased Scrim Gradients & Grouped Overlap Opacity
- **Eased scrim:** Replace harsh 2-stop fades (`linear-gradient(to top, black, transparent)`) with multi-stop non-linear alpha easing (`0% → 0.738`, `19% → 0.541`, `47% → 0.194`, `73% → 0.049`, `100% → 0`) so overlays dissolve invisibly.
- **Fade overlaps as a group:** Wrap stacked avatars or layered shapes in a container with `isolation: isolate` and apply `opacity` to the container (not each child) so intersections never bleed through.

### Tactile `<kbd>` Keycap
```css
kbd {
  font: 500 0.75rem/1 var(--font-mono);
  font-variant-numeric: tabular-nums;
  padding: 0.2em 0.45em;
  border-radius: 5px;
  background: linear-gradient(to bottom, var(--surface-2), var(--surface-1));
  border: 1px solid var(--border-subtle);
  box-shadow: 0 1px 0 var(--border-subtle); /* subtle bottom bevel */
  white-space: nowrap; /* pair with \u00A0: ⌘\u00A0K */
}
```

---

## 2. Fluid Physics & Gesture Math (Interactive / Draggable UI)

- **Spring presets (damping ratio + response):**
  - Default UI / move / reposition: **`damping: 1.0, response: 0.3–0.4`** (critically damped, zero overshoot).
  - Momentum / flick / drawer release: **`damping: ~0.8, response: 0.3–0.4`** (slight overshoot *only* when preceded by a physical flick).
- **1:1 Drag tracking:** Use Pointer Events with `el.setPointerCapture(e.pointerId)`, preserve `grabOffset = e.clientY - rect.top`, **never tween while held** (`transition: none` during active drag so the element tracks 1:1 with zero lag), require `~10px` hysteresis before committing direction, and track recent `(pos, timestamp)` samples for release velocity.
- **Arcs for multi-axis movement:** Elements moving across both X and Y should follow a subtle curved arc (CSS `offset-path` or decoupled X/Y easing curves) rather than a stiff diagonal straight line.
- **Velocity-sign commit & swipe dismiss:** Decide reverse vs. commit by release velocity sign (not halfway position); dismiss threshold **`~0.11 px/ms`**.
- **Velocity handoff:** Pass release velocity straight into the spring (`relativeVelocity = gestureVelocity / (target - current)` if normalized) so there is zero seam between drag and animation.
- **Apple momentum projection:**
  ```ts
  const project = (vPxPerSec: number, d = 0.998) => (vPxPerSec / 1000) * d / (1 - d);
  const target = nearestSnapPoint(currentPos + project(releaseVelocity));
  ```
- **Rubber-banding at hard edges:**
  ```ts
  const rubberband = (overshoot: number, dim: number, c = 0.55) =>
    (overshoot * dim * c) / (dim + c * Math.abs(overshoot));
  ```
- **Asymmetric timing:** Slow where the user decides (e.g., `1.5–2s linear` hold-to-delete bar using `clip-path: inset()`, where **early release drains back smoothly**), fast where the system responds (`150–200ms ease-out`).
- **Spring detent scrubbers:** Timeline or chapter scrubbers pulse subtly and tick at discrete snap points (aligned with optional haptic/audio feedback on the causal frame).

---

## 3. Modern Baseline CSS Craft *(wrap newer features in `@supports`)*

- **Pure-CSS `<dialog>` / `[popover]` transitions:** Combine `@starting-style` + `transition-behavior: allow-discrete` to animate `display` + `overlay` with `opacity` and `scale(0.95 → 1)` — zero JS animation wrapper required.
- **Animate to `height: auto` (anti-clipping accordion):** Opt in `interpolate-size: allow-keywords` inside `@supports` for smooth `<details>`/accordion height transitions. Delay inner text fade-in slightly while height opens, and **fade content out first (`~60–90ms` lead)** before collapsing height so text never clips against a shrinking box.
- **Optical text centering:** `text-box: trim-both cap alphabetic;` inside `@supports (text-box: trim-both cap alphabetic)` stops labels sitting low inside buttons and badges.
- **`clip-path: inset()` & `mask-image` animations:** Use for razor-sharp segmented-control active pills, image reveals, color inversions, comparison sliders, and hold-to-confirm button fills (GPU-composited, crisp transitions without layout shifts).
- **Relative color syntax & `color-mix()`:** Derive hover/active/tint states directly from semantic tokens (`oklch(from var(--accent) calc(l - 0.05) c h)` or `color-mix(in oklab, var(--accent), black 8%)`) instead of maintaining disconnected hex tables.
- **`subgrid`, `@container` & view transitions (no white flash):** Align sibling card footers/headers with `grid-template-rows: subgrid`; adapt reusable cards via `@container`; opt into cross-document **`@view-transition { navigation: auto; }`** for smooth, zero-white-flash page transitions, and reuse the same **`layoutId`** (Motion/Framer Motion) or **`view-transition-name`** / `document.startViewTransition()` so elements morph continuously across states and views instead of unmounting and remounting (skip when `prefers-reduced-motion: reduce` matches).

---

## 4. Precision Micro-Interactions & Details Models Skip

- **Trigger-local morph:** Swap copy/icon states (e.g., Copy → Checkmark) right inside the button using `scale(0.95 → 1)` + `opacity` + brief `filter: blur(2px)` bridge (`160ms`). Reserve toasts for non-local outcomes.
- **Zero-flicker skeleton handoff:** Delay showing skeletons for `300ms` (skip if data lands fast), hold for `≥300ms` once shown, match geometry 1:1 to final content, and **always transition** into live content via a **staggered opacity cross-dissolve** (`~30ms` per item, capped `≤250ms`)—never hard-swap DOM immediately.
- **Button-to-progress state morph:** Morph a button in-place into a determinate progress bar (fixed dimensions for zero CLS) and return cleanly on completion.
- **Tab pill glide & directional panel slide:** On sliding active tab pills, animate the leading edge faster than the trailing edge. When tab/step content transitions are animated (wizards/occasional flows — keep `100+/day` power-user tabs instant per `MOT-02`), slide panels left/right matching tab index order (`0 → 1` enters from right, `2 → 0` enters from left).
- **Toast stack depth, fan-out, dedup & undo ring:** Collapse simultaneous bursts into a compact depth-scaled stack that fans out smoothly on hover/focus (or tap on touch devices) and dismisses with swipe velocity (`~0.11 px/ms`). Deduplicate identical repeats into one toast with a `tabular-nums` count badge (`×2`, `×3`), scale auto-dismiss timers by message length, keep error/action-required toasts persistent until manually closed, and embed a radial countdown ring on reversible destructive undo snackbars (all timers paused on hover/`focus-within`/`visibilitychange`).
- **Overlapping state swaps:** Overlap outgoing and incoming states simultaneously instead of `out → blank beat → in` gaps (prevent empty flashes between view/content transitions).
- **Stagger & follow-through settling:** Stagger list rows by **`~30ms` per row** (never `200ms`; cap total `≤250ms`) with only **one** focal animation per viewport. Let secondary details (badges, counters, subtext) trail the parent container's settle by **`~40–50ms`** instead of stopping rigidly in unison.
- **Tactile knob stretch (`~12%`) `[opt-in]`:** On toggle switches or range thumbs, subtly elongate the thumb along its axis (`scaleX(1.12)`) while pressed or traveling, then settle crisply to `1`.
- **Success confirmation pulse:** Trigger a single restrained scale pulse (`1 → 1.04 → 1`) on meaningful success commits (paired with a color/icon cue, never looping).
- **Pointer-following hairline border sheen (dark cards only) `[opt-in]`:** Gate behind `@media (hover: hover) and (pointer: fine)`; render a subtle radial gradient mask on a `1px` `::before` ring updating only the gradient origin (never animate layout or parent-inherited child transforms).
- **Smart streaming auto-scroll:** Stick to bottom while user is near bottom; yield *immediately* on upward wheel/touch/scroll and surface a floating `"Jump to latest"` pill.
- **Multimodal feedback restraint `[opt-in]`:** Align visual + optional haptic/sound on the exact causal frame; reserve for high-value commits (toggle snap, success, error).
- **Optional showcase moments (`Persuade` / `Experience` only) `[opt-in]`:** Pick **at most 1**, never in dense `Operate` apps, and gate behind `prefers-reduced-motion: no-preference`: subtle cursor-magnetic CTA lean (`@media (hover: hover) and (pointer: fine)`), velocity-proportional drag tilt, playful liquid icon fill for rare delight, or CSS scroll-driven parallax header collapse (`animation-timeline: scroll()`).

---

## 5. Typography Scale & Browser-Chrome Matrix

| Role | Size | Tracking (`em`) | Leading (unitless) | Weight |
| :--- | :--- | :--- | :--- | :--- |
| Display (`≤20 chars`) | `clamp(2.5rem, 5vw, 4rem)` | `-0.03em` | `1.05` | `500–600` (or `300/800` extreme) |
| Section Heading (`H2`) | `1.5–2rem` | `-0.02em` | `1.2` | `500–600` |
| Body Copy | `1rem` (`16px+`) | `0` | `1.55` | `400` |
| UI Control / Small | `0.875rem` | `0` to `+0.005em` | `1.35` | `400–500` |
| True Uppercase Meta | `0.75rem` (rare) | `+0.05em` | `1.3` | `500` |

- Use `font-optical-sizing: auto`, standard CSS properties (`font-weight: 650`) rather than raw `font-variation-settings` so fallbacks render cleanly, `font-variant-numeric: slashed-zero` for monospace code/tokens, and `hanging-punctuation: first last` for pull quotes.
- **Browser-chrome & link-preview polish:** `::selection` (accent tint), `caret-color`, refined scrollbars + `scrollbar-gutter: stable`, `text-underline-offset: 0.18em`, `<meta name="theme-color">`, explicit `<select>` option colors, a `prefers-color-scheme`-aware SVG favicon, and an Open Graph preview image (`1200×630`) + metadata on shareable pages.

---

## 6. Composition Matrix & Surface Ladder

| Surface Mode | Ambition | Typical Color Strategy |
| :--- | :--- | :--- |
| **Persuade** (marketing / launch) | Bold in **1** focal element; quiet elsewhere | `Committed` (30–60%) or `Drenched` (or `Restrained <5%`) |
| **Operate** (dashboards / apps / tools) | Precision, calm density, zero noise | `Restrained` (accent `<5%` of viewport) |
| **Read** (docs / articles / essays) | Measure, rhythm, typography | `Restrained` (`<5%` accent, `65–75ch` measure) |
| **Experience** (portfolios / showcases) | Spatial motion, editorial pacing | `Full` (3–4 role colors) or `Drenched` |

**Surface Ladder (stop at the lowest rung that reads clearly):**
`whitespace` → `hairline` → `tinted well` → `card (border OR shadow, never both)`

---

## 7. Cheapest-Fix & Craft Review Ladder

Fix in order of leverage and minimum complexity:
**`Delete` → `Native platform primitive` → `Existing repo token/component` → `Tune value` → `Add new code`**

Before signing off on interactive polish, inspect transitions at **`2–5×` slow motion** (DevTools Animations panel) to catch double-fades, mismatched origins, clipping, and reversal pops.
