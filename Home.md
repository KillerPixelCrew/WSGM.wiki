# WSGM — Windows Steam Game Mode

WSGM reconstructs the SteamOS Game Mode experience on Windows 11 — on gaming
handhelds, gaming PCs, and DIY Steam Machines alike: sign in, land directly in
Steam Big Picture, control everything with the pad and the touchscreen, and only
see the desktop when you ask for it.

- **[How it Works](How-it-Works)** — the full technical deep-dive: the SYSTEM logon
  service that boots game mode while Explorer stays the registered Windows shell, the
  Steam Input Lease and the proxy DLL that delivers it without ever writing into a
  running process, the quick-access panel's tabs and focus model, the game-mode
  taskbar, the boot splash as a customization engine (and why shared splash themes are
  treated as hostile input), per-monitor display profiles with separate Desktop and Game
  values including HDR, keeping the device awake for downloads while the screen goes
  dark, Wi-Fi/Bluetooth control from an unpackaged shell, audio endpoints and Safe
  Eject, the Steam CEF bridge and everything built on it — live library add, drive
  formatting, library tabs injected into Steam's own tab strip, the card badge, the
  SteamGridDB artwork changer, download-queue sorting, and per-game launch fixes written
  straight into the running client — plus card identity across a reader that reuses one
  drive letter, touch observation, elevation and de-elevation, exact-restore of machine
  settings, updates, memory, and recovery. The hard-won mechanisms are marked
  device-verified and documented so others can build on them, including the ones that
  only revealed themselves as a livelock on a cold boot.
- **[Command-Line Reference](Command-Line-Reference)** — every `WSGM.exe`, service and
  launch-wrapper flag, how the per-game launch fixes are applied, and where the logs live.
- [Releases](https://github.com/NightHammer1000/WSGM/releases) — installer downloads.
- [README](https://github.com/NightHammer1000/WSGM#readme) — install and usage.
