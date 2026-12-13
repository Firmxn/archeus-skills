---
name: humanizer
description: Rewrite AI-sounding text so it reads like the writer without changing what it says. Use when drafting, editing, or reviewing prose (copy, social posts, scripts/VO, profiles, or CVs in Indonesian or English) as a final check for AI tells: not-X-but-Y contrasts, one-line closers, staged openers, forced triads, dashes everywhere, inflated claims, sales language, stock AI words, bold labels, or filler.
---

# Humanizer (`blader/humanizer`)

**Source repo:** https://github.com/blader/humanizer (v4.0.0, rev lokal 3 di OpenBot)

Penghapus **pola tulisan AI** (AI tells) untuk prose Indonesia & Inggris. Dipakai sebagai **final check** sebelum publish/kirim.

## 1. Pola AI yang Dihapus (AI Tells)

| Pola | Contoh AI | Contoh Human |
|------|-----------|--------------|
| **Not-X-but-Y** | "Not just fast, but reliable" | "Cepat dan reliabel" |
| **One-line closer** | "Let me know if you need anything!" | (hapus) |
| **Staged opener** | "Here's a comprehensive guide..." | "Ini panduannya:" |
| **Forced triad** | "Fast, secure, and scalable" | "Cepat, aman, skalabel" (kalau natural) |
| **Dashes everywhere** | "The key — the real key — is..." | "Kuncinya:" |
| **Inflated claims** | "Revolutionary, game-changing" | "Mempercepat 3x" (angka) |
| **Sales language** | "Unlock the power of..." | "Pakai fitur ini buat..." |
| **Stock AI words** | "delve, tapestry, landscape, realm" | Kata sehari-hari |
| **Bold labels** | "**Summary:** Done" | `status: DONE` |
| **Filler** | "In conclusion, it's important to note..." | (hapus) |

## 2. Mode Operasi

| Mode | Deskripsi | Agent |
|------|-----------|-------|
| **Embedded** (default) | Cek akhir otomatis saat drafting/editing | Copyly, Director, Personacth, Telegram Orchestrator, Techlyc, Medlyc, Growly, Researcher, Chief, Orchestrator |
| **Standalone** | Dipanggil eksplisit: "humanize this" | Semua agent |

## 3. Aturan Khusus Indonesia

- **Pronoun:** `lu/gua` (casual), `kamu/aku` (netral), hindari `anda/saya` kalau gak formal
- **Partikel:** `yah`, `dong`, `sih`, `deh` untuk nada natural
- **Kata hubung:** `trus`, `abis itu`, `gitu` bukan "kemudian", "setelah itu"
- **Tidak:** "tidak X melainkan Y" → "bukan X, Y"
- **Angka/ID/path:** **jangan diubah** (tetap utuh)

## 4. Pengecualian (Jangan Di-humanize)

| Format | Alasan |
|--------|--------|
| `Pembuatan CV ATS` | Format baku, keyword ATS wajib utuh |
| `threads-post-craft` | Sudah punya voice `id-casual-threads` |
| Naskah video (Remotioner) | Sudah punya beat `[ON SCREEN]`, hook formula |
| Code / config / JSON | Bukan prose |

## 5. Alur Pakai

1. **Draft dulu** (agent masing-masing: Copyly, Director, Personacth, dll)
2. **Humanizer pass** (Embedded mode otomatis, atau eksplisit)
3. **Output bersih** — cek: nol AI tells, voice konsisten, fakta utuh

## 6. Agent yang Pakai (10)

| Agent | Divisi | Mode |
|-------|--------|------|
| Copyly | Social Media | Embedded (final check copy/Threads) |
| Director | Video | Embedded (final check naskah/hook/VO) |
| Personacth | Branding | Embedded (final check CV/narasi) |
| Telegram Orchestrator | HQ | Embedded (balasan bot) |
| Techlyc | Facilities | Embedded (jawaban teknis) |
| Medlyc | Facilities | Embedded (jawaban medis) |
| Growly | Social Media | Embedded (strategi/copy) |
| Researcher | Tech | Embedded (laporan riset) |
| Chief | Leadership | Embedded (laporan/sinkronisasi) |
| Orchestrator | Tech | Embedded (brief/delegasi) |

## 7. Integrasi OpenBot

- **Skill lokal:** `local-skill-0953a956-57f6-4919-be23-843e810e17e7` (rev 3)
- **Profile lock:** tertulis di `<agent_profile>` agent-agent di atas
- **Kombinasi:** `caveman` + `humanizer` (Embedded) = jawab singkat + natural

## 8. Referensi

- `repo-acuan.md`: [humanizer](https://github.com/blader/humanizer) v4.0.0, rev lokal 2→3
- `matriks-skill-openbot.md`: Pembaruan armada → humanizer v3 dipadatkan 505→167 baris, dwibahasa
- `pstack-unslop`: skill terpisah untuk "cut AI tells from any writing" (lebih agresif)