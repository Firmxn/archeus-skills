---
name: triage
description: Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs.
disable-model-invocation: true
---

# Triage (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (`skills/engineering/triage`)

Memindahkan issue atau external PR melewati state machine triage secara terstruktur: kategorisasi, cek duplikasi/out-of-scope, verifikasi klaim, grill jika masih kabur, lalu keluarkan brief siap-eksekusi.

## 1. Kategori & State Roles

| Jenis | Role | Makna |
|---|---|---|
| **Category** | `bug` | Sesuatu rusak / regresi |
| **Category** | `enhancement` | Fitur baru atau peningkatan |
| **State** | `needs-triage` | Perlu evaluasi maintainer/koordinator |
| **State** | `needs-info` | Menunggu info tambahan dari pelapor |
| **State** | `ready-for-agent` | Spesifikasi lengkap, siap diambil agen |
| **State** | `ready-for-human` | Butuh keputusan/akses/implementasi manusia |
| **State** | `wontfix` | Ditolak / sudah terimplementasi / out-of-scope |

## 2. Alur Triage Issue / PR

1. **Gather context** — baca isi issue/PR penuh, cek apakah sudah ada implementasi serupa di codebase (redundancy) atau pernah ditolak di `.out-of-scope/`.
2. **Recommend** — beri rekomendasi category + state beserta alasan singkat.
3. **Verify the claim** — reproduksi bug atau jalankan test pada diff PR sebelum diskusi lebih lanjut.
4. **Grill (jika perlu)** — pakai `grilling` untuk memperjelas kebutuhan yang masih ambigu.
5. **Apply outcome** — tulis agent brief untuk `ready-for-agent`, atau jelaskan kenapa butuh manusia (`ready-for-human`).

## 3. Integrasi OpenBot & Ghostex

| Platform | Peran | Konteks |
|---|---|---|
| **OpenBot** | `Orchestrator`, `Chief` | Klasifikasi & prioritas laporan/bug sebelum delegasi |
| **Ghostex** | `Chief Coordinator` (`C`) | Rekomendasi saat memilah & memprioritaskan laporan/bug |

## 4. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) (`engineering/triage`)
- `matriks-skill-ghostex.md` & `matriks-skill-openbot.md`
