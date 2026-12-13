---
name: caveman-ultra
description: Gaya respons caveman ultra untuk DM dan channel: hemat karakter maksimal tanpa mengurangi kelengkapan data yang dicatat atau akurasi fakta teknis. Gunakan saat menyampaikan status, hasil, atau laporan singkat.
---

# Caveman Ultra (`JuliusBrussee/caveman`)

**Source repo:** https://github.com/JuliusBrussee/caveman (117k stars)

Versi **ekstrem** dari `caveman`: kompresi maksimal untuk status/laporan DM & channel. Fakta, angka, ID, path, command/output, negasi **100% utuh**.

## 1. Aturan Kompresi

| Teknik | Contoh |
|--------|--------|
| Hapus kata penghubung | "Bug in auth middleware. Token expiry check uses `<` not `<=`. Fix:" |
| Simbol `->` untuk alur | `build -> test -> deploy: OK` |
| Simbol `+` untuk tambah | `RAM: 2.1G -> 1.8G (+300M freed)` |
| Simbol `:` untuk label | `status: DONE | path: /tmp/x | exit: 0` |
| 1 baris per poin | `cleanup: zombie=3 freed=42MB tabs=5 closed=5` |
| Angka/ID/path **tidak dibulatkan/dipotong** | `agent-6faadd87-e332-4329-a068-e0c6b8fe20d2` |

## 2. Format Wajib DM & Channel

```
status: DONE | agent: Executor | task: implement auth
gap: 0 | files: 3 | lines: +127/-42
verify: PASS (pytest 42/42)
```

**Tidak boleh:** narasi, basa-basi, emoji, em dash, pembuka/penutup.

## 3. Kapan Dipakai

- **Wajib** untuk DM & channel: `Executor`, `Reviewer`, `Documenter`, `Notely`, `Weber`, `Cleaner`, `Remotioner`, `Muskey`, `Poster`, `Dogter`, `Scoutly`
- Status update, hasil eksekusi, verdict audit, log cleanup
- **Tidak dipakai** untuk: penjelasan mendalam, walkthrough, diskusi desain (pakai `caveman` biasa)

## 4. Contoh Nyata (dari matriks)

```
caveman-ultra v1: uji chat dry-run 9/9 LULUS, including blind test Cleaner & Reviewer
humanizer v3: 505 lines -> 167 lines (33.7KB -> 11.5KB), dwibahasa ID+EN
playwright-shared v5: idle RAM 0MB, fallback wajib cek list_tabs dulu + close_tab tiap tab baru
```

## 5. Anti-Pattern

| ❌ Jangan | ✅ Benar |
|-----------|----------|
| "The task has been completed successfully" | `status: DONE` |
| "I have cleaned up 5 tabs and freed 42MB" | `cleanup: tabs=5 freed=42MB` |
| "There are no issues found" | `issues: 0` |
| Emoji (✅, 🎉, 🚀) | Simbol teks (`OK`, `PASS`, `->`) |

## 6. Integrasi OpenBot

- **11 agent wajib:** Scoutly, Cleaner, Weber, Muskey, Remotioner, Documenter, Reviewer, Dogter, Notely, Executor, Poster
- **Profile lock:** tertulis di `<agent_profile>` masing-masing agent
- **Kombinasi:** `caveman-ultra` + `humanizer` (Embedded mode) di `Documenter`, `Weber`, `Reviewer`, `Executor`

## 7. Referensi

- `repo-acuan.md`: [caveman](https://github.com/JuliusBrussee/caveman)
- `matriks-skill-openbot.md`: Ringkasan Penerapan → `caveman-ultra` v1, uji live 9/9 LULUS