# Archeus Skills

Koleksi skill AI agent untuk ekosistem Archeus (OpenBot, Ghostex, OpenCode, Claude Code, Codex).

## Daftar Skill

| Skill | Deskripsi | Lokasi |
| :--- | :--- | :--- |
| `figcraft-mcp-connect` | Prosedur cepat koneksi, verifikasi port `7979`, pemulihan *control channel*, dan pemilihan dokumen aktif pada FigCraft MCP (`--attach`). | [`skills/figcraft-mcp-connect/`](skills/figcraft-mcp-connect/SKILL.md) |
| `figma-ui-build` | Desain dan bangun UI rapi di Figma Desktop lewat `gethopp/figma-mcp-bridge` (auto-layout, nested radius, komponen/varian, `run_script`, verifikasi `get_screenshot`). | [`skills/figma-ui-build/`](skills/figma-ui-build/SKILL.md) |
| `figma-ui-audit` | Audit visual dan UX desain Figma atau screenshot (kontras WCAG AA, beban kognitif, spacing, state, dan larangan *anti-slop* dengan skor `P0–P3`). | [`skills/figma-ui-audit/`](skills/figma-ui-audit/SKILL.md) |
| `syncthing-vault-sync` | Setup dan troubleshooting sinkronisasi 2 arah vault Markdown/Obsidian lewat Syncthing CLI `v2+`, `.stignore`, dan *Simple File Versioning*. | [`skills/syncthing-vault-sync/`](skills/syncthing-vault-sync/SKILL.md) |

## Cara Pasang

Via [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add Firmxn/archeus-skills
```

Atau salin folder di dalam `skills/` langsung ke direktori skill agen masing-masing (mis. `~/.agents/skills/`).
