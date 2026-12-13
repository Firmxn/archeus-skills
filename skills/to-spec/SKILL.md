---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

# To Spec (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (`skills/engineering/to-spec`)

Mengubah hasil diskusi dan pemahaman codebase menjadi dokumen spesifikasi (`spec`) tanpa wawancara ulang — langsung sintesis dari konteks yang sudah disepakati.

## 1. Proses

1. **Pahami state codebase** — pakai istilah domain proyek dan hormati ADR yang berlaku.
2. **Tentukan seam pengujian** — pilih seam yang sudah ada dan setinggi mungkin; konfirmasi ke user bila perlu seam baru.
3. **Tulis spec & publish** — pakai template baku, lalu tandai `ready-for-agent` jika langsung siap dipecah jadi tiket.

## 2. Struktur Spec

- **Problem Statement** — masalah dari sudut pandang user
- **Solution** — solusi yang disepakati dari sudut pandang user
- **User Stories** — daftar bernomor `As an <actor>, I want <feature>, so that <benefit>`
- **Implementation Decisions** — modul, interface, API contract, perubahan skema (tanpa file path/kode mentah yang cepat basi, kecuali cuplikan type/state machine dari prototipe)
- **Testing Decisions** — kriteria test perilaku eksternal (*behavior, not implementation details*), modul target, prior art
- **Out of Scope & Further Notes**

## 3. Integrasi OpenBot & Ghostex

| Platform | Peran | Konteks |
|---|---|---|
| **OpenBot** | `Orchestrator` | Menyusun spec dari hasil riset/grilling sebelum `to-tickets` |
| **Ghostex** | `Planner` (`P`) | Rekomendasi saat temuan investigasi perlu jadi spesifikasi teknis |

## 4. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) (`engineering/to-spec`)
- `matriks-skill-ghostex.md` & `matriks-skill-openbot.md`
