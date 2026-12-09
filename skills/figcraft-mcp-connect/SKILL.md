---
name: FigCraft MCP Connect
description: Prosedur cepat koneksi, verifikasi port 7979, pemulihan control channel, dan pemilihan dokumen aktif pada FigCraft MCP (--attach). Gunakan saat menghubungkan, mendiagnosis, atau mengeksekusi batch di FigCraft MCP agar tidak kena false negative netstat atau merusak listener.
---

# FigCraft MCP Connect

Panduan cepat untuk langsung terhubung ke control channel FigCraft (`127.0.0.1:7979`) tanpa membuang waktu pada diagnosis palsu, proses mati di subshell, atau error `-32602`.

## 0. Path Default Binary & Shortcut (Windows)

Jangan mengandalkan `PATH` (`Get-Command figcraft-cli` bisa gagal). Gunakan fallback path default berikut:
- **GUI app:** `C:\Program Files\ArtCraft\FigCraft\figcraft.exe`
- **CLI MCP:** `C:\Program Files\ArtCraft\FigCraft\figcraft-cli.exe`
- **Shortcut Agent Mode:** `FigCraft Agent Mode.lnk` di Start Menu user (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\...`)

## 1. Preflight Cepat & Cara Menjalankan App

Jalankan dua cek ini sebelum menyimpulkan status koneksi:

1. **Cek proses & argumen `--control`:**
   ```powershell
   Get-CimInstance Win32_Process -Filter "Name='figcraft.exe'" |
     Select-Object ProcessId, CommandLine
   ```
   - Harus aktif dan memuat `--control 7979`.
   - Jika belum jalan (*actively refused*) atau berjalan polos tanpa `--control 7979`, tutup instance polos lalu jalankan ulang dengan `--control 7979`.
   - **Cara meluncurkan dari agent:** `figcraft.exe` adalah aplikasi GUI Windows yang langsung mengembalikan kontrol ke shell — menjalankan `Start-Process` biasa di subshell sementara akan membuat proses ikut mati saat subshell keluar (`connection timed out` saat `--attach`). Jalankan sebagai **daemon persisten** dengan `-Wait`:
     ```powershell
     Start-Process "C:\Program Files\ArtCraft\FigCraft\figcraft.exe" -ArgumentList "--control","7979" -Wait
     ```
     Atau minta user membuka shortcut **`FigCraft Agent Mode`** secara manual.
2. **Tes koneksi TCP langsung (definitif):**
   ```powershell
   $c = New-Object System.Net.Sockets.TcpClient
   $c.Connect("127.0.0.1", 7979)
   $c.Close()
   ```
   - Tidak throw = control channel **HIDUP**.

## 2. Larangan Keras (Penyebab Lambat & Channel Mati)

- **JANGAN cek port dengan** `netstat -an | findstr 7979`, `Get-NetTCPConnection -State Listen`, atau `Where-Object {$_.State -eq 'Listen'}` — ketiganya memberi *false negative* di Windows/PowerShell 5.1 karena `State` dilaporkan kosong.
- **JANGAN jalankan `opencode mcp list`** atau membunuh paksa proses probe (`Stop-Process`): mematikan client secara paksa membuat listener `--control 7979` mati permanen hingga app harus di-restart.
- **Abaikan `FinWait1` / `TIME_WAIT`:** state TCP sesaat tersebut normal saat teardown koneksi lama; langsung saja lanjut handshake `figcraft-cli.exe mcp --attach 7979`.

## 3. Pola Eksekusi & Handshake MCP Minimal

- Gunakan **satu proses client persisten** (`"C:\Program Files\ArtCraft\FigCraft\figcraft-cli.exe" mcp --attach 7979`) untuk seluruh batch.
- **Urutan handshake stdio wajib:**
  1. Kirim `initialize`
  2. Kirim `notifications/initialized`
  3. Baru jalankan `tools/list` / `tools/call`
  4. Tutup `stdin` dengan rapi saat selesai agar control channel tetap sehat.
- Pastikan **session harness dibuat baru** setelah `figcraft.exe --control 7979` berjalan (session lama tidak otomatis memuat MCP tools baru).

## 4. Kunci Dokumen Aktif & Bedakan Tool vs Command Internal

- Instance `--control 7979` baru selalu membuka tab `Untitled`. Selalu pastikan target dokumen aktif sebelum memodifikasi layer.
- **Bedakan dua lapisan pemanggilan:**
  - **MCP tool top-level** (panggil via `tools/call`, cek ketersediaannya lewat `tools/list`): misalnya `inspect_document`, `open_file` (jika ada di `tools/list`), `list_commands`, `run_command`.
  - **Command internal untuk `run_command`** (cek daftarnya via `list_commands`): misalnya `doc.list`, `doc.nextTab`. **Jangan** memanggil `doc.list` langsung sebagai MCP tool `tools/call` karena akan gagal `-32602: unknown tool 'doc.list'`.
- Keberhasilan `open_file` via MCP tidak otomatis membuktikan file terlihat di window UI user; verifikasi visible window secara terpisah bila tugas membutuhkannya.
- `.figcraft` bersifat *last-writer-wins* tanpa locking: selalu ikuti giliran edit, backup dulu, dan jangan paksa `overwrite: true` jika file di disk berubah.
