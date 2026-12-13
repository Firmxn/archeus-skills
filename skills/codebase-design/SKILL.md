---
name: codebase-design
description: Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes, make code more testable or AI-navigable, or when another skill needs the deep-module vocabulary.
---

# Codebase Design (`mattpocock/skills`)

**Source repo:** https://github.com/mattpocock/skills (paket 39 skill, 25 aktif di OpenBot)

Vocabulary bersama untuk desain **deep module**: interface, seam, testability, AI-navigability. Dipakai saat merancang/perbaiki arsitektur modul, bukan sekadar implementasi.

## 1. Konsep Inti

| Konsep | Deskripsi |
|--------|-----------|
| **Deep Module** | Module dengan interface kecil tapi implementasi kaya (hiding complexity) |
| **Seam** | Batas di mana dua modul bertemu; tempat injeksi dependency, mocking, testing |
| **Interface** | Kontrak eksplisit (types, function signatures) yang memisahkan *what* dari *how* |
| **AI-Navigable** | Kode mudah ditelusuri LLM: naming jelas, struktur hierarkis, minimal indirection |

## 2. Kapan Dipakai

- User: "design this", "architect this", "where should this live", "which package owns this"
- Sebelum implementasi non-trivial (hindari *lock in wrong shape*)
- Refactor besar, migrasi, boundary baru
- Skill lain butuh vocab desain (mis. `implement-spec`, `surgical-patch`)

## 3. Alur Kerja (Playbook)

1. **Sketch dulu** — types, signatures, module structure (di markdown/ASCII)
2. **Tanya user** — validasi asumsi sebelum koding
3. **Implement** — isi body, stay in loop dengan reviewer
4. **Verifikasi** — `verification-before-completion` + `verify-and-stop`

## 4. Prinsip Desain (dari `pstack-principle-foundational-thinking`)

- **Get data structures right** → downstream code jadi obvious
- **Make illegal states unrepresentable** — brand semantic primitives, exhaust variants
- **Parse at boundaries** — external data jadi internal types di edge
- **Derive from authoritative schemas** — jangan duplikasi definisi

## 5. Output Biasa

- **Type definitions** (TypeScript/Rust/Go)
- **Module diagram** (ASCII/Mermaid)
- **Seam table** — module A ↔ module B, kontrak apa
- **Decision log** — keputusan arsitektur + rationale

## 6. Agent yang Pakai

| Agent | Divisi | Konteks |
|-------|--------|---------|
| Orchestrator | Tech | Tech Lead, delegasi ke spesialis |
| Researcher | Tech | Riset arsitektur, `codebase-design` read-only |
| Reviewer | Tech | Audit Standards & Spec, butuh vocab deep module |
| Remotioner | Video | Desain proyek Remotion (React/TS) |

## 7. Integrasi OpenBot

- **Skill lokal:** `local-skill-bbf90b43-0a71-48f8-aa7a-458b506f6d66` (dari `mattpocock/skills`)
- **Kunci di profil:** `Orchestrator`, `Researcher`, `Reviewer`, `Remotioner` wajib sebut eksplisit di brief
- **Pairing di Divisi Tech:** `grilling` / `to-spec` (Orchestrator) → `implement-spec` (Executor) → `code-review` (Reviewer)

## 8. Referensi

- `repo-acuan.md`: [mattpocock/skills](https://github.com/mattpocock/skills) — 39 skill, 25 aktif
- `matriks-skill-openbot.md`: Divisi Tech → Orchestrator, Researcher, Reviewer wajib
- `pstack-principle-foundational-thinking`: prinsip "get data structures right"