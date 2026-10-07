# WSGM, Windows Steam Game Mode

WSGM reconstructs the SteamOS Game Mode experience on Windows 11, on gaming handhelds, gaming PCs
and DIY Steam Machines. Explorer stays the registered Windows shell; WSGM can remain on the desktop
or take over into Steam Big Picture and restore it afterwards.

- **[How it Works](How-it-Works)** follows the current 2.1 source from logon, setup and recovery
  through input ownership, the fullscreen overlay, profiles, RTSS and AutoTDP, display and power,
  Steam's CEF bridge, the library importer and launchers, themes, videos and sounds, device and GPU
  packages, common frontends and Windows Device Control. Historical hardware evidence and pending
  acceptance are marked separately.
- **[Command-Line Reference](Command-Line-Reference)** covers the application, setup, logon service,
  both launchers, recovery flags and log paths.
- **[Documentation index](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/README.md)**
  links the mechanism references, product decisions and dated findings.
- **[Architecture](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/architecture.md)** and
  **[source map](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/source-map.md)** connect
  the full codebase to its owners, contracts and validation.
- **[SteamUiToolkit](https://github.com/KillerPixelCrew/steam-ui-toolkit)** and
  **[WindowsDeviceControl](https://github.com/KillerPixelCrew/windows-device-control)** document the
  reusable Steam and Windows libraries pinned by WSGM.
- [README](https://github.com/KillerPixelCrew/WSGM#readme) describes features, installation and
  recovery; [Releases](https://github.com/KillerPixelCrew/WSGM/releases) holds published downloads.

Before any attended CEF debugging connection, confirm from the current Steam logs that Steam and Big
Picture have fully finished starting. Connecting during startup has hung the entire UI and required
force-closing it. The runtime's window gate and the stronger manual-debugging rule are explained in
[How it Works](How-it-Works#attended-cef-debugging).
