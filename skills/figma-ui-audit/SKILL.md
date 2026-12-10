---
name: figma-ui-audit
description: Audit and critique UI designs in Figma or rendered screenshots across contrast, spacing, typography, cognitive load, states, and anti-slop craft rules. Use when reviewing, auditing, or polishing a UI screen or component before handoff.
---

# UI Audit & Critique

Systematic visual and UX audit for Figma frames (`get_screenshot` / `get_design_context`) and UI screens. Report findings first; fix only when asked or after reporting.

## 1. Visual & Craft Floor Checks

Inspect the rendered screenshot and node properties together:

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
  - Body line length 65–75ch, clear scale/weight steps, no clipped or overflowing text.
- **States & Completeness:**
  - Verify real copy (no lorem ipsum), plus hover, disabled, loading, error, and empty states where applicable.
  - **Post-theme migration check:** after any theme switch (e.g., Dark to Light), audit **every** interactive state (`Normal`, `Hover`, `Active`, `Disabled`) for leftover tokens from the old theme, invisible pills/labels, or inverted hover contrast.
  - Touch targets >= 44x44px for mobile/interactive controls (minimum 24x24px WCAG AA).

## 2. Anti-Slop Bans (Refuse These Defaults)

Flag and remove generic AI UI habits unless explicitly required by the brief:

- Same-size cards of icon + heading + text repeated as the whole page scaffold; nested cards.
- Eyebrow/kicker label above every heading when the heading already stands alone.
- Decorative section numbers (`01 / 02 / 03`) without real sequence value.
- Gradient text, decorative glass/blur, or one-sided accent bars on rounded cards.
- Hard offset shadows (`4px 4px 0`) outside an explicit neobrutalist theme.
- Ghost cards (1px border + wide soft shadow combined — pick one elevation method).
- Unicode emojis standing in for a consistent vector icon set.

## 3. Audit Report Format

Score each dimension `0–4` (`0` = broken, `1` = major gaps, `2` = partial, `3` = good, `4` = excellent):

| Dimension | Score | Key Finding |
| :--- | :---: | :--- |
| Hierarchy & Cognitive Load | ?/4 | ... |
| Accessibility & Contrast | ?/4 | ... |
| Layout, Spacing & Tokens | ?/4 | ... |
| States & Craft Integrity | ?/4 | ... |
| **Total** | **??/16** | **Rating** |

Tag every issue with severity:
- **P0 (Blocking):** Prevents task completion or unreadable text. Fix immediately.
- **P1 (Major):** WCAG AA contrast/target failure, broken layout, or severe clutter.
- **P2 (Minor):** Spacing/radius inconsistency, minor hierarchy polish.
- **P3 (Polish):** Optional micro-refinement.

For each finding, include: **Location** (frame/node name), **Impact**, and **Concrete Fix** (exact spacing/color/token/layout change).
