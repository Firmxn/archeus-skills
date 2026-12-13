# Archeus Skills

Focused AI agent skills for **Figma/FigCraft UI**, **thinking & alignment**, **Android wireless debugging**, **vault sync**, **agent platform access**, **token-efficient communication**, **codebase architecture**, and **AI-text humanization** — built on the open `SKILL.md` standard.

![Skills](https://img.shields.io/badge/skills-18-blue) ![Compatible](https://img.shields.io/badge/compatible-Antigravity%20(agy)%20%7C%20OpenBot%20%7C%20Ghostex%20%7C%20OpenCode%20%7C%20Claude%20Code%20%7C%20Codex-111827)

## How These Skills Work Together

![Archeus Skills Map](assets/skill-map.svg)

---

## Skills by Workflow

### 1. Design & Canvas
Build and critique UI directly in Figma Desktop, or connect reliably to FigCraft.

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`figma-ui-build`** | Build UI frames, auto-layout, nested radii, components, and variants via `gethopp/figma-mcp-bridge` (includes ACP HTTP RPC fallback & timeout guards). | Archeus Native | `figma-ui-audit` | [`skills/figma-ui-build/`](skills/figma-ui-build/SKILL.md) |
| **`figma-ui-audit`** | Audit Figma frames or screenshots across contrast (WCAG AA), cognitive load, spacing, states, and anti-slop rules with `P0–P3` scoring. | Archeus Native | `figma-ui-build` | [`skills/figma-ui-audit/`](skills/figma-ui-audit/SKILL.md) |
| **`figcraft-mcp-connect`** | Connect, verify port `7979`, recover control channels, and target active tabs in FigCraft MCP (`--attach`) without netstat false negatives. | Archeus Native | Standalone *(FigCraft workflow)* | [`skills/figcraft-mcp-connect/`](skills/figcraft-mcp-connect/SKILL.md) |

### 2. Thinking & Alignment
Clarify messy requests, stress-test plans, or turn open questions into async forms. *(Customized auto-triggers adapted from [`mattpocock/skills`](https://github.com/mattpocock/skills).)*

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`wait-what`** | Stop and re-pitch when instructions are ambiguous, conflicting, or unclear *(auto-trigger enabled)*. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `grilling`, `to-questionnaire`, `triage` | [`skills/wait-what/`](skills/wait-what/SKILL.md) |
| **`grilling`** | Relentless design-tree interview to stress-test plans or brainstorm approaches *(merged upstream `1fffdf0` + `brainstorm` trigger)*. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `wait-what`, `codebase-design`, `to-spec` | [`skills/grilling/`](skills/grilling/SKILL.md) |
| **`to-questionnaire`** | Turn unresolved decisions into a structured Markdown questionnaire for async or third-party fill-in *(auto-trigger enabled)*. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `wait-what` | [`skills/to-questionnaire/`](skills/to-questionnaire/SKILL.md) |
| **`triage`** | Move issues and external PRs through triage roles (`needs-triage` → `ready-for-agent`), verify claims, and write agent-ready briefs. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `grilling`, `wait-what`, `to-tickets` | [`skills/triage/`](skills/triage/SKILL.md) |

### 3. Mobile Development & Device Debugging
Keep real Android devices reachable over Wi-Fi for app development and debugging.

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`android-wireless-adb-debugging`** | Pair, reconnect, deploy, inspect logs, and diagnose wireless ADB drops while protecting device trust and network security. | Archeus Native | Mobile app development workflows | [`skills/android-wireless-adb-debugging/`](skills/android-wireless-adb-debugging/SKILL.md) |

### 4. Sync & Infrastructure
Repeatable machine setup and vault synchronization.

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`syncthing-vault-sync`** | Two-way Markdown/Obsidian vault sync across Linux (`systemd`) and Windows/desktop using Syncthing CLI `v2+`, `.stignore`, and Simple File Versioning. | Archeus Native | Standalone | [`skills/syncthing-vault-sync/`](skills/syncthing-vault-sync/SKILL.md) |

### 5. Agent Platform Access & Communication
Tools for agents to reach external platforms and communicate efficiently.

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`agent-reach`** | Read-only CLI wrapper v1.6.1 — web, YouTube transcripts, GitHub, Reddit, X, LinkedIn, Instagram, Facebook, Bilibili, V2EX, and more. JSON output. | [`Panniantong/Agent-Reach`](https://github.com/Panniantong/Agent-Reach) | Standalone *(read-only platform CLI)* | [`skills/agent-reach/`](skills/agent-reach/SKILL.md) |
| **`caveman`** | Terse voice — answer first, fluff gone, every technical fact kept. Active in OpenBot (18 agents) & Ghostex `Chief Coordinator`. Trigger: `/caveman`, "be brief". | [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) | `caveman-ultra`, `humanizer`, `handoff` | [`skills/caveman/`](skills/caveman/SKILL.md) |
| **`caveman-ultra`** | Extreme compression for DM/channel status — max char savings, zero data loss. Mandatory for 11 OpenBot agents. | [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) | `caveman` | [`skills/caveman-ultra/`](skills/caveman-ultra/SKILL.md) |
| **`handoff`** | Compact the current conversation into a clean handoff doc in `$TMPDIR` with `Suggested Skills` for fresh sessions (`Chief Coordinator` / `Documenter` / `Chief`). | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `caveman` | [`skills/handoff/`](skills/handoff/SKILL.md) |

### 6. Codebase Architecture, Planning & AI-Text Quality
Deep module vocabulary, spec/ticket planning (`mattpocock/skills`), and AI-tell removal for prose.

| Skill | Role | Source | Pairs With | Link |
| :--- | :--- | :--- | :--- | :--- |
| **`codebase-design`** | Shared vocabulary for deep modules (interface, seam, testability, AI-navigability). Use for "architect this", "design this". | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `grilling`, `to-spec`, `to-tickets`, `wayfinder` | [`skills/codebase-design/`](skills/codebase-design/SKILL.md) |
| **`to-spec`** | Synthesize discussion and codebase seams into a structured spec without re-interviewing. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `grilling`, `codebase-design`, `to-tickets` | [`skills/to-spec/`](skills/to-spec/SKILL.md) |
| **`to-tickets`** | Break a plan or spec into tracer-bullet vertical-slice tickets with blocking edges. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `to-spec`, `codebase-design`, `wayfinder` | [`skills/to-tickets/`](skills/to-tickets/SKILL.md) |
| **`wayfinder`** | Map large multi-session work as decision tickets (`wayfinder:map`) until the route is clear. | [`mattpocock/skills`](https://github.com/mattpocock/skills) | `grilling`, `to-spec`, `to-tickets` | [`skills/wayfinder/`](skills/wayfinder/SKILL.md) |
| **`humanizer`** | Rewrite AI-sounding text to read like the writer (ID/EN, `v4.0.0`). Removes: not-X-but-Y, forced triads, dashes everywhere, sales language, stock AI words. Embedded mode in 10 agents. | [`blader/humanizer`](https://github.com/blader/humanizer) | `caveman`, `caveman-ultra` | [`skills/humanizer/`](skills/humanizer/SKILL.md) |

---

## Installation

Install via the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
# Install all skills
npx skills add Firmxn/archeus-skills -g -y

# Design & Figma pack only
npx skills add Firmxn/archeus-skills@figma-ui-build -g -y
npx skills add Firmxn/archeus-skills@figma-ui-audit -g -y

# Mobile development pack only
npx skills add Firmxn/archeus-skills@android-wireless-adb-debugging -g -y

# Thinking & Alignment pack only
npx skills add Firmxn/archeus-skills@wait-what -g -y
npx skills add Firmxn/archeus-skills@grilling -g -y
npx skills add Firmxn/archeus-skills@to-questionnaire -g -y
npx skills add Firmxn/archeus-skills@triage -g -y

# Communication & Platform Access pack
npx skills add Firmxn/archeus-skills@agent-reach -g -y
npx skills add Firmxn/archeus-skills@caveman -g -y
npx skills add Firmxn/archeus-skills@caveman-ultra -g -y
npx skills add Firmxn/archeus-skills@handoff -g -y

# Codebase, Planning & Prose Quality pack
npx skills add Firmxn/archeus-skills@codebase-design -g -y
npx skills add Firmxn/archeus-skills@to-spec -g -y
npx skills add Firmxn/archeus-skills@to-tickets -g -y
npx skills add Firmxn/archeus-skills@wayfinder -g -y
npx skills add Firmxn/archeus-skills@humanizer -g -y
```

Or copy any folder inside `skills/` directly into your agent's skills directory (e.g. `~/.agents/skills/`).

---

## Upstream Sources & Attribution

Every skill in this repository is either native to Archeus or an explicit adaptation of an official upstream repo:

| Upstream Repo | Skills in This Repo | Notes |
| :--- | :--- | :--- |
| **Archeus Native** (`Firmxn/archeus-skills`) | `figma-ui-build`, `figma-ui-audit`, `figcraft-mcp-connect`, `android-wireless-adb-debugging`, `syncthing-vault-sync` | Built for Figma/FigCraft (`gethopp/figma-mcp-bridge`), Android ADB, and Syncthing `v2+`. |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | `wait-what`, `grilling`, `to-questionnaire`, `triage`, `handoff`, `codebase-design`, `to-spec`, `to-tickets`, `wayfinder` | Adapted for OpenBot & Ghostex workflows (with auto-trigger customizations on `wait-what`, `grilling`, `to-questionnaire`). |
| [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) | `caveman`, `caveman-ultra` | Token-saving terse voice + extreme DM/channel compression variant (`caveman-ultra`). |
| [`blader/humanizer`](https://github.com/blader/humanizer) | `humanizer` | `v4.0.0` adapted with Indonesian + English AI-tell patterns and Embedded mode. |
| [`Panniantong/Agent-Reach`](https://github.com/Panniantong/Agent-Reach) | `agent-reach` | Read-only CLI `v1.6.1` wrapper for multi-platform search/transcripts/web fallback. |