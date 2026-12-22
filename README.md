# unslop

A design-engineering, anti-slop UX audit, and high-craft UI skill for **Google Antigravity** (App, Web, CLI, IDE) and any Agent Skills-compatible coding agent (Claude Code, Cursor, Codex).

It enforces a **before-and-after UI gate** on every frontend edit and turns prompts like **`"unslop my project"`** or **`"polish UI"`** into a bounded, 4-pass refactor loop with explicit verification.

## How It's Organized (Progressive Disclosure)

`SKILL.md` stays lean (~100 lines) with precedence rules, execution flows, 9 always-on core invariants, a Task Router, and the verification/output contract. Detailed playbooks load on demand:

```text
skills/unslop/
├── SKILL.md                              # Core gates, Task Router, verification contract
└── references/
    ├── pass1-subtract-ia.md              # Pass 1: Subtract (SUB), anti-slop (SLOP), IA
    ├── pass2-resilience-a11y.md          # Pass 2: States (STA), forms (FRM), WCAG 2.2 (A11Y)
    ├── pass3-craft-type.md               # Pass 3: OKLCH/lighting (COL), geometry (GEO), type (TYP)
    ├── pass4-mobile-motion-aiux.md       # Pass 4: Mobile (MOB), motion (MOT), AI trust (AIUX)
    ├── signature-craft.md                # High-craft recipes: lighting, physics, baseline CSS, polish
    └── component-patterns.md             # Widget-specific UX: uploaders (UPL), tables (TBL), checkout (CHK), search (SRH)
```

## Installation

### 1. Copy into a single project / workspace (share with your team)

Run from the root of your project, then commit `.agents/skills/unslop/` so everyone working in the repo gets it automatically.

**macOS / Linux:**
```bash
git clone --depth=1 https://github.com/MatheusWisniewski/unslop-skill.git /tmp/unslop-skill \
  && mkdir -p .agents/skills \
  && cp -r /tmp/unslop-skill/skills/unslop .agents/skills/unslop \
  && rm -rf /tmp/unslop-skill
```

**Windows (PowerShell):**
```powershell
git clone --depth=1 https://github.com/MatheusWisniewski/unslop-skill.git "$env:TEMP\unslop-skill"
New-Item -ItemType Directory -Force -Path ".agents\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\unslop-skill\skills\unslop" ".agents\skills\unslop"
Remove-Item -Recurse -Force "$env:TEMP\unslop-skill"
```

### 2. Install globally in Antigravity (all projects)

**Option A — As a plugin (Antigravity CLI / App):**
```bash
git clone --depth=1 https://github.com/MatheusWisniewski/unslop-skill.git
agy plugin install ./unslop-skill
```

**Option B — As a personal global skill:**
```bash
git clone --depth=1 https://github.com/MatheusWisniewski/unslop-skill.git /tmp/unslop-skill \
  && mkdir -p ~/.gemini/config/skills \
  && cp -r /tmp/unslop-skill/skills/unslop ~/.gemini/config/skills/unslop \
  && rm -rf /tmp/unslop-skill
```

### 3. Antigravity Web (Remote Agents)

- Upload `skills/unslop/` under **Customizations → Skills**, **or**
- Commit it inside `.agents/skills/unslop/` in a connected GitHub repository (it loads automatically).

### 4. Other Agent Skills tools (Claude Code / Cursor / Codex)

```bash
npx skills add MatheusWisniewski/unslop-skill
```

Or copy `skills/unslop/` manually into `~/.claude/skills/unslop/`.

## Usage

- **Automatic on UI changes:** Any time the agent creates, edits, or reviews frontend code, styles, or components, it applies the core invariants and routes to the relevant `references/*.md` files.
- **Full-project audit & refactor:**
  - `"unslop my project"` — runs discovery, a 4-pass audit report (`P0 → P1 → P2`), tiered execution with git checkpoints, and up to 3 delta-only review iterations until `0` open P0/P1 findings remain.
  - `"polish UI"` — focuses on craft, lighting, typography, and motion upgrades after accessibility and state resilience are solid.
- **Explicit slash command:** `/unslop`

## Precedence & Safety

`Explicit User Request > Repo Design System / Brand Mandate > A11Y / FRM / STA > IA / MOB / MOT / AIUX > SUB / SLOP / COL / GEO / TYP`

- Honors existing design systems, brand colors, and component primitives.
- Excludes `tests/`, `fixtures/`, `stories/`, `locales/`, generated files, and `vendor/` from rewrites.
- Requires real evidence for build/grep/browser checks and explicitly reports anything `NOT VERIFIED`.

## License

MIT
