---
name: figcraft-mcp-connect
description: Fast connection, port 7979 verification, control channel recovery, and active document selection for FigCraft MCP (--attach). Use when connecting, diagnosing, or running batches in FigCraft MCP to avoid netstat false negatives or breaking the listener.
---

# FigCraft MCP Connect

Quick guide to connect directly to the FigCraft control channel (`127.0.0.1:7979`) without wasting time on false diagnostics, subshell process exits, or `-32602` errors.

## 0. Default Binary & Shortcut Paths (Windows)

Do not rely on `PATH` (`Get-Command figcraft-cli` can fail). Use these default fallback paths:
- **GUI app:** `C:\Program Files\ArtCraft\FigCraft\figcraft.exe`
- **MCP CLI:** `C:\Program Files\ArtCraft\FigCraft\figcraft-cli.exe`
- **Agent Mode shortcut:** `FigCraft Agent Mode.lnk` in the user's Start Menu (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\...`)

## 1. Quick Preflight & Launching the App

Run these two checks before concluding connection status:

1. **Check process & `--control` argument:**
   ```powershell
   Get-CimInstance Win32_Process -Filter "Name='figcraft.exe'" |
     Select-Object ProcessId, CommandLine
   ```
   - Must be running and include `--control 7979`.
   - If not running (*actively refused*) or running without `--control 7979`, close the plain instance and relaunch with `--control 7979`.
   - **Launching from an agent:** `figcraft.exe` is a Windows GUI app that immediately returns control to the shell — running a plain `Start-Process` inside a temporary subshell kills the process when the subshell exits (`connection timed out` on `--attach`). Launch it as a **persistent daemon** with `-Wait`:
     ```powershell
     Start-Process "C:\Program Files\ArtCraft\FigCraft\figcraft.exe" -ArgumentList "--control","7979" -Wait
     ```
     Or ask the user to open the **`FigCraft Agent Mode`** shortcut manually.
2. **Direct TCP connection test (definitive):**
   ```powershell
   $c = New-Object System.Net.Sockets.TcpClient
   $c.Connect("127.0.0.1", 7979)
   $c.Close()
   ```
   - Does not throw = control channel is **ALIVE**.

## 2. Hard Prohibitions (Causes of Slowdowns & Dead Channels)

- **DO NOT check the port with** `netstat -an | findstr 7979`, `Get-NetTCPConnection -State Listen`, or `Where-Object {$_.State -eq 'Listen'}` — all three produce *false negatives* on Windows/PowerShell 5.1 because `State` is reported empty.
- **DO NOT run `opencode mcp list`** or force-kill probe processes (`Stop-Process`): forcibly killing a client permanently kills the `--control 7979` listener until the app is restarted.
- **Ignore `FinWait1` / `TIME_WAIT`:** these transient TCP states are normal during old connection teardown; proceed directly with the `figcraft-cli.exe mcp --attach 7979` handshake.

## 3. Execution Pattern & Minimal MCP Handshake

- Use **one persistent client process** (`"C:\Program Files\ArtCraft\FigCraft\figcraft-cli.exe" mcp --attach 7979`) for the entire batch.
- **Mandatory stdio handshake order:**
  1. Send `initialize`
  2. Send `notifications/initialized`
  3. Only then call `tools/list` / `tools/call`
  4. Close `stdin` cleanly when finished so the control channel stays healthy.
- Ensure a **fresh harness session** is created after `figcraft.exe --control 7979` starts (older sessions do not automatically load new MCP tools).

## 4. Lock Active Document & Separate Top-Level Tools vs Internal Commands

- A new `--control 7979` instance always opens an `Untitled` tab. Always verify the active target document before modifying layers.
- **Distinguish the two invocation layers:**
  - **Top-level MCP tools** (invoke via `tools/call`, check availability via `tools/list`): e.g. `inspect_document`, `open_file` (when listed in `tools/list`), `list_commands`, `run_command`.
  - **Internal commands for `run_command`** (check list via `list_commands`): e.g. `doc.list`, `doc.nextTab`. **Never** call `doc.list` directly as a `tools/call` MCP tool, as it fails with `-32602: unknown tool 'doc.list'`.
- A successful `open_file` via MCP does not automatically prove the file is visible in the user's UI window; verify the visible window separately when the task requires it.
- `.figcraft` uses *last-writer-wins* without locking: always follow edit turns, back up first, and do not force `overwrite: true` if the file changed on disk.
