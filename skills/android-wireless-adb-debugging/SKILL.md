---
name: android-wireless-adb-debugging
description: Diagnose and use Android Debug Bridge (ADB) with real Android devices over Wi-Fi during mobile app development. Use for pairing, reconnecting, deploying, log capture, or keeping a wireless device available across long or isolated tool runs.
example-prompt: My Android phone keeps disconnecting from wireless ADB while I debug the app. Diagnose the connection and get it stable.
---

# Android Wireless ADB Debugging

Keep a real Android test device reachable over Wi-Fi, diagnose drops with evidence, and deploy or inspect the intended device without disturbing other devices or weakening its security by default.

## Workflow

1. **Identify host and target.** Determine the OS/shell that runs `adb`, the Android version, Platform-Tools version, device name, and whether the device is USB-connected, already paired over Wi-Fi, or using legacy TCP mode. Do not assume the agent's shell is the developer's PC shell. Ask for a missing device-side action only when it is necessary.
2. **Inspect before changing state.** Run `adb devices -l`; inspect `adb server-status` when available. If several devices appear, select the intended serial and pass `-s <serial>` to every device-specific command. Keep current server and connection state intact; do not run `adb kill-server`, revoke authorizations, reboot, unpair, or toggle debugging as a first diagnostic step.
3. **Pair only when needed.** For Android 11+ phones, prefer the device's **Wireless debugging** pairing flow on the same trusted Wi-Fi network. Use the pairing port/code only with `adb pair`; then discover the separate connect endpoint and use `adb connect <ip>:<connect-port>` only if automatic mDNS connection did not happen. Pairing and connect ports are different. Never guess a port or reuse one from an old screenshot/session.
4. **Diagnose discovery.** Check `adb server-status` for mDNS status and, when supported by this Platform-Tools version, `adb mdns services` or `adb mdns track-services --proto-text`. Check that both hosts are on the same network and that client isolation/VPN/firewall is not blocking local discovery. If mDNS is absent, use the currently displayed connect endpoint or resolve the network issue; do not repeatedly re-pair a device that is already paired.
5. **Use current version facts.** Check the installed Platform-Tools release before applying old environment-variable advice. `ADB_MDNS_OPENSCREEN` was removed and has no effect in Platform-Tools 37.0.1; do not recommend it as a current fix. Older local notes about that variable are version-specific history. Follow the current Android Developers ADB guide and Platform-Tools release notes for version-dependent behavior.
6. **Handle process boundaries.** If a tool runner destroys child processes when a subshell/job ends, keep `adb connect` and the dependent `adb shell`/`logcat` command in the same invocation, or use the user's persistent terminal/session. This is a runner-lifecycle issue, not proof that the phone lost pairing. Do not try to keep a daemon alive by repeatedly starting servers or spawning hidden loops.
7. **Deploy and verify.** Confirm the selected serial is `device` (not `offline`/`unauthorized`), perform only the requested build/install/run action, and verify the app or command on that same serial. For a disconnect, collect the exact error, timestamp, device state, server status, and relevant logcat before escalating.

## Stability choices

- Prefer modern Wireless debugging pairing and auto-reconnect on a trusted network. Pairing normally persists until the user forgets the workstation or revokes ADB authorizations; network changes, toggles, sleep, vendor power management, or reboot can still interrupt the transport.
- Treat USB followed by `adb -s <usb-serial> tcpip 5555` and `adb connect <device-ip>:5555` as a **legacy fallback**, not the default. Classic TCP ADB does not encrypt the transport. Use it only on a trusted, isolated network with the user's explicit intent, explain that reboot or device policy can end it, and do not expose it to public/shared networks. Never promise a fixed IP or port lifetime.
- A keepalive loop is not a general fix. Use one only when evidence shows the particular device or tool runner needs it, make it bounded and visible, and provide a stop method. Do not enable Developer Options that extend ADB authorization or weaken device security without a clear user request.

## Shell and command discipline

- Use the shell syntax for the actual host: PowerShell variables use `$env:NAME`; POSIX shells use `NAME=value command` or `export NAME=value`. Do not copy shell syntax across platforms.
- Keep pairing codes, IPs, serials, and logs scoped to the task. Never echo pairing codes or collect unrelated device data.
- If the device reports `unauthorized`, ask the user to unlock it and accept the computer's RSA prompt. If `offline`, inspect transport and logs before reconnecting. If not listed, confirm the correct ADB executable, host network, device Wireless debugging setting, and currently shown endpoint.
- Prefer small, reversible diagnostics. Confirm with the user before actions that revoke trust, reboot the device, change persistent Developer Options, or open a legacy TCP listener.

## Completion check

Report the device model/serial suffix, transport mode, state from `adb devices -l`, the action performed, and remaining fragility (for example, reboot, network, or runner boundaries). Say the connection is stable only after the intended device stays reachable through the requested deploy/debug step.

## References

- [Android Developers: Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
- [Android Developers: SDK Platform-Tools release notes](https://developer.android.com/tools/releases/platform-tools)
