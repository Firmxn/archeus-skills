# Archeus Skills

A collection of AI agent skills for the Archeus ecosystem (OpenBot, Ghostex, OpenCode, Claude Code, Codex).

## Skills

| Skill | Description | Location |
| :--- | :--- | :--- |
| `figcraft-mcp-connect` | Fast connection, port `7979` verification, control channel recovery, and active document selection for FigCraft MCP (`--attach`). | [`skills/figcraft-mcp-connect/`](skills/figcraft-mcp-connect/SKILL.md) |
| `figma-ui-build` | Design and build clean UI on Figma Desktop using `gethopp/figma-mcp-bridge` (auto-layout, nested radius, components/variants, `run_script`, and `get_screenshot` verification). | [`skills/figma-ui-build/`](skills/figma-ui-build/SKILL.md) |
| `figma-ui-audit` | Visual and UX audit for Figma designs or screenshots (WCAG AA contrast, cognitive load, spacing, states, and anti-slop rules with `P0–P3` scoring). | [`skills/figma-ui-audit/`](skills/figma-ui-audit/SKILL.md) |
| `syncthing-vault-sync` | Set up and troubleshoot two-way Markdown/Obsidian vault synchronization via Syncthing CLI `v2+`, `.stignore` hygiene, and Simple File Versioning. | [`skills/syncthing-vault-sync/`](skills/syncthing-vault-sync/SKILL.md) |
| `grilling` | Design-tree interview to stress-test plans or brainstorm approaches (customized triggers from [`mattpocock/skills`](https://github.com/mattpocock/skills)). | [`skills/grilling/`](skills/grilling/SKILL.md) |
| `to-questionnaire` | Turn unresolved decisions into a structured async questionnaire (auto-trigger enabled, adapted from [`mattpocock/skills`](https://github.com/mattpocock/skills)). | [`skills/to-questionnaire/`](skills/to-questionnaire/SKILL.md) |
| `wait-what` | Stop, clarify, and re-pitch ambiguous or conflicting instructions (auto-trigger enabled, adapted from [`mattpocock/skills`](https://github.com/mattpocock/skills)). | [`skills/wait-what/`](skills/wait-what/SKILL.md) |

## Installation

Via the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add Firmxn/archeus-skills
```

Or copy the desired folder inside `skills/` directly into your agent's skills directory (e.g., `~/.agents/skills/`).
