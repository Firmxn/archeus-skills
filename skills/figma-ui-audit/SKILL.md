---
name: figma-ui-audit
description: Audit and critique UI designs in Figma or rendered screenshots across mode fit, contrast, spacing, typography, cognitive load, states, DESIGN.md alignment, and anti-slop craft rules. Use when reviewing, auditing, or polishing a UI screen or component before handoff.
---

# UI Audit & Critique

Systematic visual, node-level, and UX audit for Figma frames (`get_screenshot` / `get_design_context` / `run_script`) and rendered UI screens. Report findings first; fix only when asked or after reporting.

## 1. Set Context First

- **Visitor mode:** classify the surface before scoring so density and drama match intent:
  - **Persuade** (landing, pricing): clear focal point, strong hierarchy, real imagery.
  - **Operate** (dashboards, apps, forms): scanability, consistency, compact states, clear actions.
  - **Read** (docs, articles): reading rhythm, measure, clear headings.
  - **Experience** (portfolios, showcases): artifact leads, minimal chrome.
- **`DESIGN.md` & Brief check:** if `DESIGN.md` exists in the project, verify canvas colors, fonts, radii, and spacing match its tokens. Verify every brief requirement is findable within seconds and labels name real actions.

## 2. Visual, Node & Craft Floor Checks

Inspect `get_screenshot` and node properties together. Use a quick `run_script` pass on the target frame to catch mechanical defects eyes miss: `clipsContent: true` clipping drop shadows, truncated/overflowing text, child `FRAME`s missing Auto Layout, extreme tracking (`< -0.04em`), and missing `tnum` (tabular numerals) on data tables or metrics.

- **Contrast (WCAG AA):** body & placeholder text >= 4.5:1; large text (>= 18pt / 14pt bold) & UI icons >= 3:1. On colored surfaces, tint secondary text from that hue rather than neutral gray.
- **Hierarchy & Cognitive Load:**
  - Clear single primary focal point per screen/section; max 1 primary + 1–2 secondary actions per decision group.
  - Working memory rule: <= 4 visible options/items per group; chunk dense lists.
  - Consistent pattern: same action type uses the same component/visual weight.
- **Spacing & Auto Layout:**
  - Tightly group related elements; generous separation between sections; more space above a heading than below it.
  - Every `FRAME` with children uses Auto Layout with consistent scale (`4, 8, 12, 16, 24, 32, 48, 64`).
  - Nested radius rule: `inner_radius = outer_radius - padding` when `padding < 32` and result `> 2`.
- **Typography:**
  - Body line length 65–75ch, clear scale/weight steps, tracking floor `-0.04em`, tabular numerals (`tnum`) for tables/metrics/prices, no clipped or overflowing text.
- **States & Completeness:**
  - Verify real copy and realistic demo data (no lorem ipsum or fabricated commercial claims), plus hover, disabled, loading, error, and empty states where applicable.
  - **Post-theme migration check:** after any theme switch (e.g., Dark to Light), audit **every** interactive state (`Normal`, `Hover`, `Active`, `Disabled`) for leftover tokens from the old theme, invisible pills/labels, or inverted hover contrast.
  - Touch targets >= 44x44px for mobile/interactive controls (minimum 24x24px WCAG AA).

## 3. Anti-Slop Bans (Refuse These Defaults)

Flag and remove generic AI UI habits unless explicitly required by the brief:

- Same-size cards of icon + heading + text repeated as the whole page scaffold; nested cards.
- Hero-metric filler (oversized number + small label + decorative sparkline or progress ring standing in for real content).
- Eyebrow/kicker label above every heading when the heading already stands alone.
- Decorative section numbers (`01 / 02 / 03`) without real sequence value.
- Gradient text, decorative glass/blur, or one-sided accent bars on rounded cards.
- Zero-offset colored glow shadows or hard offset shadows (`4px 4px 0`) outside an explicit neobrutalist theme.
- Ghost cards (1px border + wide soft shadow combined — pick one elevation method).
- Monospace used as a "technical" costume on non-code/non-data labels.
- Unicode emojis standing in for a consistent vector icon set, or coarse geometric masks (`circle`/`polygon`) cutting organic photos.

## 4. Audit Report & Post-Fix Verdict

Score each dimension `0–4` (`0` = broken, `1` = major gaps, `2` = partial, `3` = good, `4` = excellent):

| Dimension | Score | Key Finding |
| :--- | :---: | :--- |
| Hierarchy, Mode Fit & Load | ?/4 | ... |
| Accessibility & Contrast | ?/4 | ... |
| Layout, Spacing & Tokens | ?/4 | ... |
| States & Craft Integrity | ?/4 | ... |
| **Total** | **??/16** | **Rating** |

End with `disposition: ship | fix | rebuild` and tag every issue with severity (**P0** Blocking, **P1** Major, **P2** Minor, **P3** Polish), **Location** (frame/node name), **Impact**, and **Concrete Fix** (exact spacing/color/token/layout change).

**Post-fix verification pass:** if fixes are applied, take a fresh `get_screenshot`, mark each item `resolved`, `partial`, or `unresolved` from visible pixels (never assume a node edit fixed the render), check for new regressions, and recompute `disposition`.
