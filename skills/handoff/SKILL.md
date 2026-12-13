---
name: handoff
description: Compact the current conversation into a handoff document for another agent or fresh coordinator session to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

# Handoff (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (`skills/productivity/handoff`)

Merangkum percakapan saat ini menjadi dokumen handoff ringkas agar sesi/agen baru (termasuk Ghostex `Chief Coordinator` saat context penuh) bisa langsung melanjutkan pekerjaan tanpa kehilangan konteks.

## 1. Kapan Dipakai

- Sesi `Chief Coordinator` / koordinator sudah panjang atau mendekati batas context window
- Perlu oper estafet pekerjaan antar sesi atau ke agen lain (`Documenter`, `Chief`)
- Pergantian shift/sesi dengan beberapa work item yang masih berjalan

## 2. Aturan Utama

1. **Simpan ke temp directory OS** (`$TMPDIR` atau `/tmp` di Linux; `%TEMP%` di Windows) — **bukan** ke workspace project saat ini.
2. **Sertakan bagian `Suggested Skills`** — sebutkan eksplisit skill apa yang harus dimuat sesi berikutnya.
3. **Jangan duplikasi artefak** — spec, plan, ADR, issue, commit, atau diff cukup direferensikan lewat path atau URL.
4. **Redaksi data sensitif** — hapus API key, token, password, atau PII sebelum menulis dokumen.
5. **Fokus argumen user** — jika user menyebut tujuan sesi berikutnya, arahkan isi handoff ke fokus tersebut.

## 3. Struktur Dokumen Handoff

```markdown
# Handoff: <Topik / Task>

## Context & Goal
<Ringkasan singkat tujuan & status terakhir>

## Active Work / Next Steps
- [ ] <Langkah berikutnya + path/URL artefak>

## Decisions & Constraints
- <Keputusan yang sudah dikunci>

## Suggested Skills
- `<skill-name>` — <alasan singkat>

## References
- `<path/or/url>`
```

## 4. Integrasi OpenBot & Ghostex

| Platform | Peran | Konteks |
|---|---|---|
| **Ghostex** | `Chief Coordinator` (`C`) | Situasional — estafet antar-sesi koordinator saat context penuh |
| **Ghostex** | `Documenter` (`D`) | Situasional — membuat dokumen handoff saat sesi dialihkan |
| **OpenBot** | `Chief`, `Documenter` | Lokal skill aktif untuk ringkasan estafet lintas sesi |

## 5. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) (`productivity/handoff`)
- `matriks-skill-ghostex.md`: `Chief Coordinator (C)` (Situasional) & `Documenter (D)` (Situasional)
