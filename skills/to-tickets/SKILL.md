---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (`skills/engineering/to-tickets`)

Memecah plan, spec, atau hasil diskusi menjadi **tracer-bullet tickets** (vertical slices end-to-end) lengkap dengan **blocking edges** antar tiket.

## 1. Aturan Vertical Slice

- Setiap tiket memotong jalur sempit tapi **lengkap** lintas layer (schema, API, UI, test) — bukan horizontal slice satu layer saja.
- Tiket yang selesai harus bisa didemokan atau diverifikasi mandiri dalam satu context window baru.
- **Pengecualian (Wide Refactor):** perubahan mekanis ber-blast-radius luas diurutkan dengan pola **expand → migrate (per batch) → contract**.

## 2. Proses

1. **Gather context** — baca spec/plan/issue sumber.
2. **Explore codebase (opsional)** — cek peluang prefactoring agar perubahan lebih mudah.
3. **Draft vertical slices** — tentukan judul, `Blocked by`, dan perilaku end-to-end yang dihasilkan.
4. **Quiz the user** — validasi granularitas dan dependency edges sebelum publish.
5. **Publish** — file lokal per tiket (`.scratch/<feature>/issues/<NN>-<slug>.md`) atau issue tracker dengan native blocking links, lalu kerjakan dari *frontier* (tiket tanpa blocker).

## 3. Integrasi OpenBot & Ghostex

| Platform | Peran | Konteks |
|---|---|---|
| **OpenBot** | `Orchestrator` | Memecah spec menjadi tiket eksekusi untuk `Executor` |
| **Ghostex** | `Planner` (`P`) | Wajib untuk memecah rencana besar jadi milestone/tiket terpisah |

## 4. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) (`engineering/to-tickets`)
- `matriks-skill-ghostex.md` & `matriks-skill-openbot.md`
