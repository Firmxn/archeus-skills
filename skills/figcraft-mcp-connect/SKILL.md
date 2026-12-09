---
name: FigCraft MCP Connect
description: Prosedur cepat koneksi, verifikasi port 7979, pemulihan control channel, dan pemilihan dokumen aktif pada FigCraft MCP (--attach). Gunakan saat menghubungkan, mendiagnosis, atau mengeksekusi batch di FigCraft MCP agar tidak kena false negative netstat atau merusak listener.
---

# FigCraft MCP Connect

Panduan cepat untuk langsung terhubung ke control channel FigCraft (`127.0.0.1:7979`) tanpa membuang waktu pada diagnosis palsu atau merusak listener.

## 1. Preflight Cepat (Urutan Wajib)

Jalankan dua cek ini saja sebelum menyimpulkan status koneksi:

1. **Cek proses & argumen `--control`:**
   ```powershell
   Get-CimInstance Win32_Process -Filter "Name='figcraft.exe'" |
     Select-Object ProcessId, CommandLine
   ```
   - Harus memuat `--control 7979`. Jika polos, berarti app dibuka lewat shortcut biasa; tutup lalu buka ulang lewat shortcut **`FigCraft Agent Mode`**.
2. **Tes koneksi TCP langsung (definitif):**
   ```powershell
   (New-Object System.Net.Sockets.TcpClient).Connect("127.0.0.1", 7979)
   ```
   - Tidak throw = control channel **HIDUP**.

## 2. Larangan Keras (Penyebab Lambat & Channel Mati)

- **JANGAN cek port dengan** `netstat -an | findstr 7979`, `Get-NetTCPConnection -State Listen`, atau `Where-Object {$_.State -eq 'Listen'}` — ketiganya memberi *false negative* di Windows/PowerShell 5.1 karena `State` dilaporkan kosong.
- **JANGAN jalankan `opencode mcp list`** atau membunuh paksa proses probe (`Stop-Process`): mematikan client secara paksa membuat listener `--control 7979` mati permanen hingga app harus di-restart.
- **Abaikan `FinWait1` / `TIME_WAIT`:** state TCP sesaat tersebut normal saat teardown koneksi lama; langsung saja lanjut handshake `figcraft-cli mcp --attach 7979`.

## 3. Pola Eksekusi & Koneksi Cepat

- Gunakan **satu proses client persisten** (`figcraft-cli mcp --attach 7979` atau skrip Python/CLI yang menahan satu koneksi stdio) untuk seluruh batch, lalu tutup `stdin` dengan rapi saat selesai agar control channel tetap sehat.
- Pastikan **session harness dibuat baru** setelah `figcraft.exe --control 7979` berjalan (session lama tidak otomatis memuat MCP tools baru).

## 4. Kunci Dokumen Aktif & Keamanan File

- Instance `--control 7979` baru selalu membuka tab `Untitled`. Selalu cek `doc.list` / `inspect_document` dan jalankan `open_file` (atau `doc.nextTab`) ke file target sebelum memodifikasi layer.
- Keberhasilan `open_file` via MCP tidak otomatis membuktikan file terlihat di window UI user; verifikasi visible window secara terpisah bila tugas membutuhkannya.
- `.figcraft` bersifat *last-writer-wins* tanpa locking: selalu ikuti giliran edit, backup dulu, dan jangan paksa `overwrite: true` jika file di disk berubah.
