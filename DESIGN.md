---
name: The Global 256
edition: v3.4 Final Lock
format: google-labs-design-md
source: build_dashboard.py -> global_256_dashboard.html
fonts:
  display: Schibsted Grotesk (400-900)
  editorial_accent: Instrument Serif (italic 400)
colors:
  void: "#07090b"
  void_surface: "#0f1318"
  void_surface_alt: "#161b22"
  void_line: "rgba(244, 242, 236, 0.13)"
  void_line_strong: "rgba(244, 242, 236, 0.28)"
  void_muted: "#9aa3ae"
  bone: "#f4f2ec"
  chalk: "#faf9f5"
  stone: "#e7e4db"
  white: "#ffffff"
  ink: "#0c0f12"
  ink_soft: "#262b31"
  muted: "#555b62"
  line: "rgba(12, 15, 18, 0.13)"
  line_strong: "#0c0f12"
  flare: "#e0201a"
  flare_bright: "#ff453a"
  flare_hover: "#bd1813"
  pine: "#0b6b43"
  pine_bright: "#10b981"
  cobalt: "#1b4fd8"
  cobalt_bright: "#60a5fa"
  slate: "#4a5562"
layout:
  max_width: 1360px
  gutter: "clamp(20px, 4.8vw, 72px)"
  section_padding_block: "clamp(64px, 8.5vw, 128px)"
  scroll_margin_top: 76px
motion:
  ease: "cubic-bezier(0.22, 1, 0.36, 1)"
  ease_expo: "cubic-bezier(0.16, 1, 0.3, 1)"
---

# DESIGN.md — The Global 256

## 1. Visual Atmosphere & Brand Identity

**The Global 256** is an editorial football data monograph built on **binary polarity**: stark floodlit obsidian darkrooms alternating with warm match-programme bone and chalk daylight sheets, cut through by a single surgical **Stadium Flare Crimson (`#e0201a`)** spot color drawn straight from the hero night-terrace flare photography.

- **Reference posture:** brutalist motorsport & luxury editorial print meets rigorous interactive data journalism — high contrast, crisp hairline rules, sharp `0px` architectural corners, oversized typographic drama, zero generic SaaS card cages or neon glow.
- **Brand mark:** bespoke monoline SVG crest — 3 concentric terraced stadium-bowl arcs sliced vertically by a crimson center meridian and flare spot (used in header, preloader curtain, and inline SVG favicon).
- **Wordmark lockup:** bold tight neo-grotesk **`The Global`** (`Schibsted Grotesk` 900, `-0.04em` to `-0.052em`) paired with crimson italic **`256`** (`Instrument Serif` italic 400).
- **Photography set (`assets/`):**
  - `cover_flare.jpg` — full-bleed `100svh` night-terrace hero with live Canvas2D flare embers.
  - `concrete_steps.jpg` — stark B&W brutalist concrete terracing in the Core Thesis split.
  - `hero_stadium.jpg` — scroll-scrubbed floodlight canopy interlude (`"Empty seats make no sound."` + marquee).

---

## 2. Color System & Roles

Use **one focal accent (`--flare`)**. Reserve pine, cobalt, and slate strictly for semantic pillar/confederation/grade encoding.

| Token | Hex / Value | Role |
| --- | --- | --- |
| `--void` | `#07090b` | Primary darkroom ground (Hero, Preloader, Interlude, Atlas, Duel, Footer) |
| `--void-2` | `#0f1318` | Darkroom canvas/input surface |
| `--void-3` | `#161b22` | Elevated darkroom hover/secondary surface |
| `--void-muted` | `#9aa3ae` | Secondary copy on dark grounds |
| `--bone` | `#f4f2ec` | Match-programme daylight band & primary light-on-dark ink |
| `--chalk` | `#faf9f5` | Primary daylight reading surface (Thesis, Methodology, Rankings) |
| `--stone` | `#e7e4db` | Subtle daylight highlight / tag / track surface |
| `--white` | `#ffffff` | Data tables, sticky headers, slide-over dossier drawer |
| `--ink` | `#0c0f12` | Primary ink on light grounds |
| `--ink-soft` | `#262b31` | Long-form prose on light grounds |
| `--muted` | `#555b62` | Captions, metadata, secondary labels on light grounds |
| `--flare` | `#e0201a` | Primary accent, Terrace Voice pillar, `#256` cutoff, CTAs, focus ring |
| `--flare-bright` | `#ff453a` | High-contrast flare ink on `--void` dark grounds |
| `--flare-hover` | `#bd1813` | Primary button hover state |
| `--pine` / `--pine-bright` | `#0b6b43` / `#10b981` | Devotion pillar, Grade A, Pure Cauldrons quadrant, positive civic mods |
| `--cobalt` / `--cobalt-bright` | `#1b4fd8` / `#60a5fa` | Diaspora pillar, Grade B, Commercial Giants quadrant |
| `--slate` | `#4a5562` | Civic Gravity pillar & neutral structural tones |

### Semantic Pillar Encoding (Locked Across All Charts)
- **Terrace Voice (`30%`):** `#e0201a` (light) / `#ff453a` (dark)
- **Devotion (`30%`):** `#0b6b43` (light) / `#10b981` (dark)
- **Physical Scale (`20%`):** `#0c0f12` (light) / `#f4f2ec` (dark)
- **Civic Gravity (`10%`):** `#4a5562` (light) / `#9aa3ae` (dark)
- **Diaspora (`10%`):** `#1b4fd8` (light) / `#60a5fa` (dark)

---

## 3. Typography Rules

- **Strict 2-font pairing** (no 3rd monospace font):
  - **Primary:** `'Schibsted Grotesk', 'Helvetica Neue', Arial, sans-serif` (weights `400`, `500`, `600`, `700`, `800`, `900`).
  - **Counter-voice:** `'Instrument Serif', Georgia, serif` (`italic`, `400`) — reserved strictly for the `256` hero numeral, chapter display accents, poetic interlude quote, and oversized chapter numerals.
- **Display tightening:** Hero `h1` `clamp(54px, 11.2vw, 168px)`, `line-height: 0.87`, `letter-spacing: -0.052em`.
- **Body prose:** `15.5px`, `line-height: 1.56`, max measure `52ch–58ch`.
- **Numeral discipline (critical `Schibsted Grotesk` quirk):**
  - Use `font-variant-numeric: tabular-nums` **only** on decimal score columns, aligned scores, ranks, bars, ticks, and counters.
  - Use `font-variant-numeric: proportional-nums lining-nums` on **comma-grouped integer counts** (`53,269`, `282,644`, `352,712`) so commas never render oversized gaps.

---

## 4. Layout, Gutters & Responsive Invariants

1. **Zero edge-kissing:** `.container` and `.top-in` always use:
   - `width: 100%`
   - `max-width: calc(1360px + var(--gutter) * 2)`
   - `margin-inline: auto`
   - `padding-inline: var(--gutter)` (`clamp(20px, 4.8vw, 72px)`)
2. **Never override `.container` horizontal padding:** Section vertical rhythm uses **`padding-block`** exclusively — **never** shorthand `padding: ... 0;` on a class combined with `.container`.
3. **Grid overflow guard:** Every multi-column grid carrying a `<canvas>`, SVG, or table uses `.grid-safe > * { min-width: 0; }`.
4. **Overflow hygiene:** `html, body { overflow-x: clip; }` (never break `position: sticky`).
5. **Viewports verified:** `1440×900` desktop, `1280×720` laptop (full 17-column table visible without clipping), and `390×844` mobile (`100svh` full-bleed cover, sticky `#` table column, 2-column compact Duel chips, single-row fading scrollable tabs).

---

## 5. Chapter Rhythm & Openers (Never Repeat One Header Scaffold)

Every act opens with a **distinct visual cadence** matching its content role:

1. **Hero (`--void`):** Full-bleed `100svh` night flare cover, embers canvas, `The Global 256` monumental lockup, single `--flare` CTA.
2. **Core Thesis (`--chalk`):** Asymmetric concrete-steps photo + overlapping dark stat callout beside Boca (`#1`) vs. Real Madrid (`#228`) diverging dumbbell SVG.
3. **Top 10 Lookbook (`--bone`):** Centered monograph opener (`em` italic serif accent), editorial showcase card flush with `#01`–`#10` index.
4. **Methodology `03` (`--chalk`):** Oversized italic crimson numeral (`03`) masthead + inline formula strip + exact CSS-grid `30fr 30fr 20fr 10fr 10fr` weight ruler + 8 glossary accordions.
5. **Interlude (`--void`):** Full-bleed `hero_stadium.jpg` parallax canopy (`"Empty seats make no sound."`) + subtle scroll marquee.
6. **Darkroom Atlas Lab (`--void`):** Compact horizontal lab header with `border` status pill, underline preset tabs, 5-slider custom weight controls (with safe zero-sum & single-axis fallbacks), `[32,99] × [34,100]` collision-free canvas with leader lines.
7. **Head-to-Head Duel (`--void`):** Centered hairline-flanked matchup opener, `4×2` desktop / `2×4` mobile quick-pair chips, `<select>` dropdowns with generous vertical clearance above `#vsRadar` (`Terrace` vertex), diverging mirror bars.
8. **Regional Spread & Nations (`--bone`):** True circle-packed beeswarm (`[32,96]`, exact even-sample medians, haloed `#256 cut` clearance) + Top Nations min→max dot-range chart.
9. **FAQ (`--chalk`):** Asymmetric sticky left editorial rail + right hairline-ruled list.
10. **Calibration Trail (`--bone`):** Left crimson-bordered dossier strip + milestone-annotated `v3.0 → v3.4` bump chart with dotted endpoint connector ticks.
11. **Complete Rankings & Audits (`--chalk`):** Double-ruled broadsheet masthead, sticky-header 17-column table (`Score ↓` sort arrow, `MS` pill badge, live filtered count, `Export CSV` all 358 vs `Download CSV (N)` filtered), 3 audit ledgers (`Gate 30`, `Civic 36`, `Unreported 52`), verbatim 3-bullet Limitations block, and dark footer.

---

## 6. Motion, Interaction & Accessibility

- **Preloader:** Crisp `0.9s` stroke-draw crest curtain (`clip-path` wipe), instantly bypassed under `prefers-reduced-motion: reduce`.
- **Dynamic Header Polarity:** Transparent over hero, switching smoothly between `.scrolled-dark` (`rgba(7,9,11,0.84)` + blur) and `.scrolled-light` (`rgba(250,249,245,0.90)` + blur) based on the active section beneath.
- **Magnetic Desktop Cursor:** Fine-pointer desktop only (`(hover: hover) and (pointer: fine)`). Hidden until first `pointermove`; hides immediately on `wheel`, `scroll` (including capture-phase nested scroll), `blur`, `mouseleave`, touch, `1400ms` idle, or when the drawer is open.
- **Scroll choreography:** Event-driven `rAF`-throttled parallax & progress rail (`zero` idle 60fps CPU loops); `IntersectionObserver` reveals with safe fallback so content never stays stuck at `opacity: 0`.
- **Accessibility:**
  - Visible `2px solid var(--flare)` `:focus-visible` outline (`offset: 2px`).
  - Club Dossier drawer uses `role="dialog"`, `aria-modal="true"`, `aria-hidden`, focus trap on `Tab`, `Escape` dismissal, and focus restoration.
  - Full `@media (prefers-reduced-motion: reduce)` support disabling animations, preloader, parallax, and custom cursor.

---

## 7. Do / Don't Guardrails for Future Edits

- **DO** read frozen `c.score_v3`, `c.rank`, and `c.core` directly in `v3` and default custom modes (never recompute rounded pillar sums for canonical ranks).
- **DO** escape interpolated strings (`esc()`) and preserve uppercase acronyms (`AFC`, `SDN`, `GPL`, `NPFL`, `ALL-SEATER`) via `fmtFlag()`.
- **DO** run `node --check` on extracted inline `<script>`, sync `global_256_dashboard.html` with `release_v3.4_final/global_256_dashboard.html`, and verify SHA-256 hashes of frozen data files remain unchanged.
- **DON'T** introduce rounded card soup, neon gradients, 3rd monospace fonts, or unrequested data edits to `score_v3.py` / `master_358*`.
- **DON'T** use shorthand `padding` on `.container` wrappers or omit `min-width: 0` on CSS grid children holding canvases or wide tables.
- **DON'T** remove or paraphrase the verbatim **Known structural limitations (v3.4 Final Lock)** 3-bullet disclosure.
