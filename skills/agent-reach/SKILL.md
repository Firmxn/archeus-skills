---
name: agent-reach
description: Read-only CLI access to platform content: search, read posts, view comments, fetch YouTube subtitles/transcripts, GitHub repos/issues, Reddit, Twitter/X, LinkedIn, Instagram, Facebook, Bilibili, V2EX, and web fallback. Use situationally when the user shares a link or asks to search/read platform content and built-in web search/fetch is unavailable, fails, or misses body text, comments, or subtitles. Does not post, comment, like, message, or log in for the user. Prefer your built-in tools or OpenBot browser/MCP when sufficient; Reach fills the gaps.
---

# Agent Reach (`Panniantong/Agent-Reach`)

CLI `v1.6.1` (MIT) untuk akses **read-only** multi-platform dengan output JSON terstruktur. Terpasang lokal via venv di `/var/lib/openbot/OpenBot/Shared/tools/agent-reach-venv/bin/agent-reach` (symlink `~/.local/bin/agent-reach`).

Gunakan ketika built-in web search/fetch tidak cukup: butuh komentar, subtitle YouTube, isi GitHub issue, atau fallback web.

## 1. Preflight & Verifikasi

```bash
# Cek binary ada & versi
agent-reach --version
# Expected: v1.6.1
```

- **Read-only penuh** — tidak ada aksi write/post/login.
- **Output:** JSON dengan `ok: true` + data terstruktur, atau `ok: false` + `error`.
- **Timeout default:** 30 detik; override via env `AGENT_REACH_TIMEOUT_MS`.

## 2. Perintah Utama

| Perintah | Deskripsi | Contoh |
|----------|-----------|--------|
| `web read <url>` | Ambil konten halaman web | `agent-reach web read https://example.com` |
| `youtube transcript <video-id>` | Subtitle/transkrip YouTube | `agent-reach youtube transcript dQw4w9WgXcQ` |
| `github repo <owner>/<repo>` | Info repo GitHub | `agent-reach github repo Panniantong/Agent-Reach` |
| `github issue <owner>/<repo> <number>` | Detail issue GitHub | `agent-reach github issue owner/repo 123` |
| `search "<query>"` | Web search fallback | `agent-reach search "openbot agent"` |

**Platform eksperimental (opsional):** Twitter/X, Reddit, LinkedIn, Instagram, Facebook, Bilibili, V2EX, XiaoHongShu, Boss, Xueqiu, Xiaoyuzhou — aktif bila binary mendukung flag `--platform`.

## 3. Pola Pakai di Agent

```bash
# Via shell tool
agent-reach web read "https://github.com/openbot/openbot"
# -> JSON: { "ok": true, "title": "...", "content": "...", "links": [...] }

# YouTube transcript (butuh video ID, bukan URL penuh)
agent-reach youtube transcript "dQw4w9WgXcQ"
# -> JSON: { "ok": true, "segments": [{ "start": 0.0, "text": "..." }] }
```

**Parsing output:** selalu cek `ok` sebelum akses field data. Gunakan `jq` atau `python -m json.tool` untuk inspeksi cepat.

## 4. Batasan & Anti-Pattern

| ❌ Jangan | ✅ Benar |
|-----------|----------|
| Post, comment, like, follow, login | Hanya `read` / `search` / `transcript` |
| Pakai untuk konten butuh auth (DM, private repo) | Hanya konten publik |
| Asumsikan binary selalu ada | Cek `agent-reach --version` dulu |
| Abaikan `ok: false` | Handle error, log `error` message, fallback ke tool lain |

## 5. Agent yang Pakai (9)

| Agent | Divisi | Alasan Utama |
|-------|--------|--------------|
| Researcher | Tech | Riset teknis, verifikasi fakta, fallback web |
| Weber | Tech | Ekstrak konten web saat `playwright-shared` mentok |
| Scoutly | HQ | Cek feed publik read-only |
| Techlyc | Facilities | Harga hardware, spesifikasi produk |
| Director | Video | Riset tren/video kompetitor |
| Copyly | Social Media | Riset copy kompetitor, referensi thread |
| Dogter | Meta | Cari skill eksternal, riset platform |
| Personacth | Branding | Riset lowongan, profil karir |
| Growly | Social Media | Riset strategi kompetitor, `yt-viral` |

**Tidak dipakai:** Orchestrator (dicopot per update Dogter), Executor, Reviewer, Designer, Notely, Documenter, Cleaner, Medlyc, Chief, Poster, Remotioner, Muskey, Telegram Orchestrator.

## 6. Integrasi OpenBot

- **Skill lokal:** `local-skill-bede4b89-448e-4492-8329-6d76c16e9313` (wrapper memanggil binary via shell).
- **MCP context7/deepwiki** dipakai dulu untuk docs library/resepo; `agent-reach` sebagai **fallback situasional**.
- **Verifikasi live:** `agent-reach web read https://example.com` → `ok: true` (dicatat di matriks-skill-openbot.md `[VERIFIED]`).

## 7. Troubleshooting Cepat

| Gejala | Penyebab | Solusi |
|--------|----------|--------|
| `command not found` | Symlink/venv hilang | `ls -la /var/lib/openbot/OpenBot/Shared/tools/agent-reach-venv/bin/agent-reach` |
| `ok: false` + `timeout` | Jaringan lambat / platform block | Tambah `AGENT_REACH_TIMEOUT_MS=60000`, retry |
| `ok: false` + `unsupported platform` | Platform eksperimental nonaktif | Cek binary `--help`, gunakan `web read` sebagai fallback |
| Output tidak JSON | Binary versi lama | Update ke v1.6.1 via venv |