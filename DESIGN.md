# Design System: D'Verse Apps (`Dcode9/apps`)

**Live URL:** `https://d-verse.in` (apex) & `https://apps.d-verse.in` (launchpad)  
**Scope:** Launchpad (`index.html`), D-Drop (`/drop/`), PollyText (`/pollytext/`), Worlds (`/worlds/`), Horror Remote & Horror Sync (`/Horror-remote/`, `/horror_remote/`, `/horror-sync/`), Privacy (`/privacy/`), and shared token layer (`shared/dverse-tokens.css`).

---

## 1. Visual Theme & Atmosphere

D'Verse Apps is a tactile, editorial-instrument software ecosystem—calm, legible, and built like a well-lit drafting studio paired with a precision darkroom.

- **Launchpad (`apps.d-verse.in`)**: Warm archival paper ground (`#f4f1ea`) with crisp charcoal ink (`#1c1e19`), hairline structural borders, and a single burnt-terracotta accent (`#b8441e`). Asymmetric editorial composition with clear spatial zones and generous breathing room.
- **Studio Darkroom Tools (`d-verse.in`, D-Drop, PollyText, Worlds, Horror Remote/Sync)**: Deep obsidian neutral base (`#111214`, never pure `#000000`), layered matte charcoal panels (`#181a1e`, `#202329`), warm bone ink (`#f0ede6`, never pure `#ffffff`), and a single calibrated warm-ember accent (`#d96338`)—or crimson signal (`#cf3a3a`) on the Horror Remote/Sync audio controller.
- **Density & Motion**: Balanced daily-tool density; restrained, purposeful hardware-accelerated motion (`transform` and `opacity` only), instant `:focus-visible` outlines, and full `prefers-reduced-motion: reduce` support.

---

## 2. Color Palette & Roles

All colors are declared as CSS custom properties in `shared/dverse-tokens.css` and `:root` blocks. No literal color values appear in component rules. Maximum one brand accent per surface, saturation under 80%, zero purple-to-blue gradients, zero violet/lavender, zero pure `#000000` or `#ffffff`.

### Light Editorial Surface (Launchpad & Privacy)
- **Warm Studio Paper** (`#f4f1ea`) — Primary page ground (`--dv-bg`)
- **Archival Sheet** (`#faf8f3`) — Elevated card and input surface (`--dv-surface`)
- **Drafting Tray** (`#ebe7dc`) — Recessed workbench and chip tray (`--dv-surface-recessed`)
- **Charcoal Ink** (`#1c1e19`) — Primary headings, labels, and active controls (`--dv-ink`)
- **Olive Slate** (`#575a4f`) — Secondary body text and descriptions, >6:1 contrast on paper (`--dv-ink-muted`)
- **Hairline Rule** (`#d6d2c4`) — Structural 1px borders and dividers (`--dv-border`)
- **Drafting Rule** (`#b5b0a0`) — Interactive borders and hover strokes (`--dv-border-strong`)
- **Signal Rust** (`#b8441e`) — Single primary accent for CTAs, active indicators, and focus rings (`--dv-accent`)
- **Signal Rust Hover** (`#9c3716`) — Pressed/hovered primary accent (`--dv-accent-hover`)
- **Signal Rust Wash** (`rgba(184, 68, 30, 0.10)`) — Subtle active tint (`--dv-accent-tint`)

### Dark Studio Surface (Apex Coming Soon, D-Drop, PollyText, Worlds)
- **Obsidian Ground** (`#111214`) — Primary darkroom canvas (`--dv-dark-bg`)
- **Matte Slate** (`#181a1e`) — Primary panel and card fill (`--dv-dark-surface`)
- **Elevated Graphite** (`#202329`) — Secondary raised panel and hover state (`--dv-dark-elevated`)
- **Recessed Well** (`#141619`) — Inputs, code wells, and terminal outputs (`--dv-dark-input`)
- **Warm Bone** (`#f0ede6`) — Primary dark-mode ink (`--dv-dark-ink`)
- **Muted Pewter** (`#9b9ea6`) — Secondary dark-mode copy, >6.5:1 contrast on obsidian (`--dv-dark-ink-muted`)
- **Graphite Hairline** (`#2a2d35`) — Subtle 1px structural borders (`--dv-dark-border`)
- **Graphite Rule** (`#3d424e`) — Interactive borders and active strokes (`--dv-dark-border-strong`)
- **Warm Ember** (`#d96338`) — Single dark-mode brand accent (`--dv-dark-accent`)
- **Warm Ember Hover** (`#e3774f`) — Hover state for dark-mode accent (`--dv-dark-accent-hover`)
- **Warm Ember Wash** (`rgba(217, 99, 56, 0.14)`) — Subtle active tint (`--dv-dark-accent-tint`)

### Horror Controller Darkroom Variant (Horror Remote & Horror Sync)
- Shares the exact Obsidian neutral ramp (`#111214`, `#181a1e`, `#202329`, `#f0ede6`, `#9b9ea6`, `#2a2d35`) with **Crimson Signal** (`#cf3a3a`) as the single accent, paired with text/icon state cues and zero neon outer glows.

### Semantic Status (Paired with Icon or Label—Never Color Alone)
- **Connected / Success**: `#2d8a5e` (light) / `#46b882` (dark)
- **Warning / Pending**: `#b87a1c` (light) / `#dfa13d` (dark)
- **Error / Destructive**: `#b83232` (light) / `#e05a5a` (dark)

---

## 3. Typography Rules

- **Display / Headings (`--dv-font-display`)**: `'Bricolage Grotesque'`, sans-serif — Expressive modern grotesque with subtle ink-trap warmth. Tight heading tracking (`-0.025em` to `-0.035em`), line-height `1.08–1.2`, single weight and single color per heading (no italic word inside a roman heading).
- **Body / Interface (`--dv-font-sans`)**: `'Instrument Sans'`, sans-serif — Clean, highly legible humanist-geometric sans. Base `1rem` (`16px`), unitless line-height `1.55`, max body measure `65ch`, `text-wrap: pretty` on paragraphs and `text-wrap: balance` on headings.
- **Technical / Mono (`--dv-font-mono`)**: `'IBM Plex Mono'`, monospace — Strictly reserved for technical artifacts (6-character drop codes, room codes, API endpoints, timers, tabular counts with `font-variant-numeric: tabular-nums`). Never used as a blanket UI font.
- **Banned Typefaces**: `Inter`, `Arial`, `Roboto`, `Helvetica`, `Times New Roman`, `Georgia`, `Space Grotesk`, `Creepster`, and `JetBrains Mono` as default UI faces.
- **Case & Label Discipline**: Zero eyebrows, zero tracked all-caps labels, zero `LABEL // YEAR` or `01 / CATEGORY` conventions. Tags, badges, nav links, and form labels use the body face in sentence case, untracked.
- **Mobile Input Floor**: All form inputs use at least `16px` (`1rem`) on touch viewports to prevent iOS Safari zoom without disabling user zoom (`user-scalable=no` and `maximum-scale=1` are banned).

---

## 4. Component Stylings

- **Buttons**: Flat solid fill for the single primary action per view (`--dv-accent` with contrasting ink), 1px bordered neutral fill for secondary actions. Minimum `44px` height/touch target. Tactile press scales to `0.97` over `140ms ease-out` on `:not(:disabled):active`. Zero neon outer glows, zero `transition: all`.
- **Cards & Containers**: Subtly rounded corners (`12px` standard, `16px` outer containers; concentric `outer = inner + padding`). Structural `1px solid` hairline borders instead of heavy drop shadows. Never nest a card inside a card.
- **Inputs & Forms**: Explicit visible `<label>` above every field, realistic example placeholders, inline error messages linked via `aria-describedby`, and `2px solid` `:focus-visible` ring with `2px` offset.
- **Icons & Diagrams**: Crisp inline SVGs using `currentColor` and `1.75px` stroke weight. Zero emojis anywhere in UI controls, headings, or sound pads. Architectural schematics follow orthogonal routing, 4px geometry, and minimal node density.
- **Navigation & Footers**: Edge-aligned minimal header with brand mark and direct links; footer with clean spaced links (no middle-dot-joined meta strings, no arrows glued to link text).

---

## 5. Layout & Responsive Principles

- **Container Cap**: Centered `.shell` capped at `1200px` (`1320px` for multi-pane studios like Worlds and PollyText) so at `1920px` gutters grow cleanly without stretching line lengths.
- **Asymmetric Launchpad Grid**: Left-aligned editorial hero paired with an orthogonal ecosystem diagram on desktop (`1.2fr 0.8fr`), followed by a varied 12-column bento directory (featured tools at 6-col span, supporting micro-tools at 4-col span) rather than a monotonous 3-equal-card wall.
- **Overflow & Viewport Safety**: `overflow-x: clip` on both `html` and `body` (never `overflow-x: hidden`, never `width: 100vw`). Full-height layouts use `min-height: 100dvh` (never `100vh`). Grid tracks use `minmax(0, 1fr)` and flex children carry `min-width: 0`.
- **Responsive Collapse (320px–1920px)**: All multi-column grids collapse cleanly to single-column below `768px`, with zero horizontal scroll or element collision down to `320px`. Sticky headers set `scroll-padding-top` so focused elements are never obscured.

---

## 6. Motion & Accessibility Contract

- **Hardware-Accelerated Only**: Animate strictly `transform` and `opacity` (plus `background-color` and `border-color` on crisp `150ms` pointer feedback). Never `transition: all`, never animate `width`, `height`, `top`, or `left`.
- **Hover Gating**: Pointer hover lifts (`translateY(-2px)`) are gated inside `@media (hover: hover)` so touch taps never stick.
- **Focus & Keyboard**: Every interactive control is a native `<button>` or `<a href>` with instant `:focus-visible` outlines (`outline: 2px solid var(--dv-focus); outline-offset: 2px`), skip-to-content links where navigation precedes main content, and proper `aria-pressed` / `aria-live="polite"` states.
- **Reduced Motion**: Every animation, transition, and kinetic sweep honors `@media (prefers-reduced-motion: reduce)` by disabling travel/loops while keeping all content immediately visible (including with JavaScript disabled).

---

## 7. Anti-Patterns Explicitly Banned

- Pure black (`#000000`) or pure white (`#ffffff`) fills/text
- Purple-to-blue gradients, violet/lavender accents, or neon outer glows
- Generic fonts (`Inter`, `Arial`, `Roboto`, `Georgia`, `Creepster`)
- Tracked all-caps eyebrows, `01 / CATEGORY` tags, decorative glowing status dots
- Emojis used as UI icons or pad glyphs
- Middle-dot-joined meta strings (`•`), arrows glued to link text (`↗`, `→`), or card-inside-card nesting
- Invented metrics, fake uptime numbers, or AI copywriting clichés
- `overflow-x: hidden`, `width: 100vw`, `transition: all`, `user-scalable=no`, or `maximum-scale=1`
