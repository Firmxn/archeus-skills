---
name: wayfinder
description: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the way to the destination is clear.
disable-model-invocation: true
---

# Wayfinder (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (`skills/engineering/wayfinder`)

Memetakan pekerjaan besar (terlalu besar untuk satu sesi agen) sebagai **shared map** (`wayfinder:map`) berisi **decision tickets** di issue tracker, lalu menyelesaikannya satu per satu sampai jalur menuju destinasi jelas.

## 1. Prinsip Inti

- **Plan, don't do** — setiap tiket menyelesaikan satu *keputusan*, bukan implementasi produk akhir.
- **Refer by name** — sebut judul tiket/map dalam narasi, bukan ID mentah (`#42`).
- **Map sebagai indeks** — map hanya merangkum destinasi, catatan, keputusan yang sudah ditutup (`Decisions so far`), `Not yet specified`, dan `Out of scope`; detail tetap di tiket masing-masing.

## 2. Tipe Tiket (`wayfinder:<type>`)

| Tipe | Mode | Fungsi |
|---|---|---|
| `research` | AFK | Baca dokumentasi/API/codebase untuk fakta yang memblokir keputusan |
| `prototype` | HITL | Buat artefak kasar/murah untuk divalidasi user |
| `grilling` | HITL | Diskusi interaktif (`grilling`) untuk mengunci keputusan |
| `task` | HITL / AFK | Pekerjaan manual prasyarat yang membuka blokir keputusan |

## 3. Integrasi OpenBot & Ghostex

| Platform | Peran | Konteks |
|---|---|---|
| **OpenBot** | `Orchestrator` | Memetakan program/migrasi besar lintas sesi |
| **Ghostex** | `Planner` (`P`) | Rekomendasi saat program lintas sesi perlu dipetakan sebagai tiket keputusan |

## 4. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) (`engineering/wayfinder`)
- `matriks-skill-ghostex.md` & `matriks-skill-openbot.md`
