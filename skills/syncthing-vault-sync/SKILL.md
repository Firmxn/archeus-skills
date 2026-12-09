---
name: syncthing-vault-sync
description: Set up and troubleshoot two-way Syncthing folder synchronization for Markdown/Obsidian vaults across Linux (systemd) and Windows/desktop nodes using CLI v2+, .stignore hygiene, and Simple File Versioning. Use when adding a new device or rebuilding vault sync.
---

# Syncthing Vault Sync (Two-Way)

Standardized, repeatable setup for two-way (`sendreceive`) vault synchronization between a server/VPS (Linux `systemd`) and desktop/mobile nodes without exposing GUI ports publicly.

## 1. Pre-Flight & Hygiene (Before `folders add`)

Create `.stignore` (UTF-8 without BOM) at the vault root on **every** node **before** adding the folder to Syncthing. Note that Syncthing does **not** sync `.stignore` automatically; keep patterns identical on all nodes.

Recommended baseline `.stignore` (do **not** ignore `*.sync-conflict-*` so conflicts stay visible):

```gitignore
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.claude/settings.local.json
__pycache__
*.pyc
.pytest_cache
.DS_Store
Thumbs.db
desktop.ini
*.tmp
*.swp
*.swo
```

## 2. Node Setup

- **Linux (`systemd`):**
  - Run as the target user service: `syncthing@<user>.service` (Web GUI bound to `127.0.0.1:8384` only).
  - Read local device ID: `syncthing cli show system | grep myID` (or `syncthing --device-id`).
- **Windows / Desktop:**
  - Launch `syncthing.exe serve --no-console` (for background shortcut without a console window; add `--no-browser --no-restart` for scheduled autostart).
  - Keep Web GUI on loopback `127.0.0.1:8384`.
- **Network / Firewall:**
  - If opening `22000/tcp+udp` is undesired, rely on Syncthing Global Discovery + public Relays (`addresses = ["dynamic"]`); traffic remains end-to-end encrypted via TLS 1.3.

## 3. CLI Configuration (`Syncthing v2+`)

Syncthing `v2+` (e.g., `v2.1.7`, SQLite `index-v2`) changed several CLI flags from `v1`:

1. **Add peer device** (run on both sides with each other's Device ID):
   ```bash
   syncthing cli config devices add --device-id <PEER_DEVICE_ID> --name "<PEER_NAME>"
   ```
2. **Add shared folder** (`--fswatcher-enabled` + `--rescan-intervals` with trailing `s`):
   ```bash
   syncthing cli config folders add --id "<FOLDER_ID>" --label "<FOLDER_LABEL>" --path "<VAULT_PATH>" --type sendreceive --fswatcher-enabled --rescan-intervals 3600
   ```
3. **Attach peer device to folder** (separate command in `v2+`):
   ```bash
   syncthing cli config folders "<FOLDER_ID>" devices add --device-id <PEER_DEVICE_ID>
   ```
4. **Enable Simple File Versioning (`keep = 5`)** on primary desktop/backup node:
   ```bash
   syncthing cli config folders "<FOLDER_ID>" versioning type set simple
   syncthing cli config folders "<FOLDER_ID>" versioning params set keep 5
   ```

## 4. Verification Checklist

1. Confirm TLS 1.3 peer connection is active (`connected: true`).
2. Wait until both nodes reach `state: idle` with `0` sync errors and matching global/local file counts.
3. Verify ignored local files (e.g., `.obsidian/workspace.json`, `.claude/settings.local.json`) are **absent** on the remote node.
