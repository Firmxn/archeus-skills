# Archeus Skills

Focused AI agent skills for **Figma/FigCraft UI**, **thinking & alignment**, **Android wireless debugging**, and **vault sync** — built on the open `SKILL.md` standard.

![Skills](https://img.shields.io/badge/skills-8-blue) ![Compatible](https://img.shields.io/badge/compatible-Antigravity%20(agy)%20%7C%20OpenBot%20%7C%20Ghostex%20%7C%20OpenCode%20%7C%20Claude%20Code%20%7C%20Codex-111827)

## How These Skills Work Together

![Archeus Skills Map](assets/skill-map.svg)

---

## Skills by Workflow

### 1. Design & Canvas
Build and critique UI directly in Figma Desktop, or connect reliably to FigCraft.

| Skill | Role | Pairs With | Link |
| :--- | :--- | :--- | :--- |
| **`figma-ui-build`** | Build UI frames, auto-layout, nested radii, components, and variants via `gethopp/figma-mcp-bridge` (includes ACP HTTP RPC fallback & timeout guards). | `figma-ui-audit` *(+ `ui-ux-pro-max`)* | [`skills/figma-ui-build/`](skills/figma-ui-build/SKILL.md) |
| **`figma-ui-audit`** | Audit Figma frames or screenshots across contrast (WCAG AA), cognitive load, spacing, states, and anti-slop rules with `P0–P3` scoring. | `figma-ui-build` | [`skills/figma-ui-audit/`](skills/figma-ui-audit/SKILL.md) |
| **`figcraft-mcp-connect`** | Connect, verify port `7979`, recover control channels, and target active tabs in FigCraft MCP (`--attach`) without netstat false negatives. | Standalone *(FigCraft workflow)* | [`skills/figcraft-mcp-connect/`](skills/figcraft-mcp-connect/SKILL.md) |

### 2. Thinking & Alignment
Clarify messy requests, stress-test plans, or turn open questions into async forms. *(Customized auto-triggers adapted from [`mattpocock/skills`](https://github.com/mattpocock/skills).)*

| Skill | Role | Pairs With | Link |
| :--- | :--- | :--- | :--- |
| **`wait-what`** | Stop and re-pitch when instructions are ambiguous, conflicting, or unclear *(auto-trigger enabled)*. | `grilling`, `to-questionnaire` | [`skills/wait-what/`](skills/wait-what/SKILL.md) |
| **`grilling`** | Relentless design-tree interview to stress-test plans or brainstorm approaches *(merged upstream `1fffdf0` + `brainstorm` trigger)*. | `wait-what` | [`skills/grilling/`](skills/grilling/SKILL.md) |
| **`to-questionnaire`** | Turn unresolved decisions into a structured Markdown questionnaire for async or third-party fill-in *(auto-trigger enabled)*. | `wait-what` | [`skills/to-questionnaire/`](skills/to-questionnaire/SKILL.md) |

### 3. Mobile Development & Device Debugging
Keep real Android devices reachable over Wi-Fi for app development and debugging.

| Skill | Role | Pairs With | Link |
| :--- | :--- | :--- | :--- |
| **`android-wireless-adb-debugging`** | Pair, reconnect, deploy, inspect logs, and diagnose wireless ADB drops while protecting device trust and network security. | Mobile app development workflows | [`skills/android-wireless-adb-debugging/`](skills/android-wireless-adb-debugging/SKILL.md) |

### 4. Sync & Infrastructure
Repeatable machine setup and vault synchronization.

| Skill | Role | Pairs With | Link |
| :--- | :--- | :--- | :--- |
| **`syncthing-vault-sync`** | Two-way Markdown/Obsidian vault sync across Linux (`systemd`) and Windows/desktop using Syncthing CLI `v2+`, `.stignore`, and Simple File Versioning. | Standalone | [`skills/syncthing-vault-sync/`](skills/syncthing-vault-sync/SKILL.md) |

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
```

Or copy any folder inside `skills/` directly into your agent's skills directory (e.g. `~/.agents/skills/`).
