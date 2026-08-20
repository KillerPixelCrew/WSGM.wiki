# Command-Line Reference

`WSGM.exe`:

| Flag                                                     | Effect                                                                                                                                                                             |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _(none)_                                                 | Settings window (first run shows Quick Setup first)                                                                                                                                |
| `--boot`                                                 | Game-mode boot takeover — what the logon service starts at sign-in                                                                                                                 |
| `--shell`                                                | Force game mode without the boot takeover                                                                                                                                          |
| `--settings`                                             | Force the settings window                                                                                                                                                          |
| `--overlay-test`                                         | Show the panel and taskbar without starting anything else (development/testing)                                                                                                    |
| `--restore-shell`                                        | Recovery: turn off game mode at sign-in, start Explorer, exit (needs no working GUI)                                                                                               |
| `--install`                                              | Headless: install/update app files only                                                                                                                                            |
| `--setup`                                                | Headless: install app files, migrate off any legacy shell registration, write the boot file                                                                                        |
| `--uninstall-app`                                        | Headless: restore machine settings, remove shortcut/registration/files                                                                                                             |
| `--uninstall-restore`                                    | Restore machine settings (display scale, UAC, lock-on-wake) from their snapshots (used by the uninstaller)                                                                         |
| `--unregister-shell`                                     | Quiet restore of a legacy shell registration — no Explorer start, no UI (used by the uninstaller)                                                                                  |
| `--set-uac-silent` / `--restore-uac`                     | Elevated one-shot: silence/restore the UAC prompt for admins (WSGM relaunches itself elevated to run these)                                                                        |
| `--disable-lock-on-wake` / `--restore-lock-on-wake`      | Elevated one-shot: disable/restore the sign-in requirement on wake                                                                                                                 |
| `--apply-steam-input-shim` / `--remove-steam-input-shim` | Elevated one-shot: place or remove the Steam Input file in Steam's directory (Steam usually lives under Program Files, so an unelevated Settings save re-runs itself through this) |
| `--radio-probe` / `--pair-probe`                         | Diagnostics for Wi-Fi/Bluetooth control and pairing from a shell-less session                                                                                                      |

`WSGM.LogonService.exe` (installed to `Program Files\WSGM`, normally driven by the setup):

| Flag          | Effect                                                               |
| ------------- | -------------------------------------------------------------------- |
| `--install`   | Create or reconfigure the WSGM Logon Service and start it (elevated) |
| `--uninstall` | Stop and delete the service (elevated)                               |

`WSGM.Launch.exe` — the per-game launch wrapper. You normally never type this: the quick access
panel's **Tools** tab writes it into the game's Steam settings for you. It is documented because it
is what ends up there, and because it is a usable diagnostic tool.

| Flag                   | Effect                                                                                         |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| `--deelevate`          | Run the game at medium integrity, for titles that refuse to start elevated                     |
| `--input-lease`        | Block Steam Input for the game's lifetime, via the file Steam already loaded — never injects   |
| `--input-lease-inject` | Same block, delivered by injection instead. The only route in the shipped product that injects |
| `--`                   | Everything after this is the game's own command — required                                     |
| `--status`             | Report the Steam Input gate's lease and handle counts                                          |
| `--rescan`             | Ask Steam to rediscover controllers                                                            |
| `--target-name <exe>`  | Process the Steam Input gate is injected into (default `steam.exe`)                            |
| `--payload <dll>`      | Override the path to `steam_input_gate.dll`                                                    |

At least one of `--deelevate` / `--input-lease` / `--input-lease-inject` is required, and de-elevation
combines with either lease mode. **The two lease modes are mutually exclusive** and differ only in how
the block is delivered; the Tools tab picks between them from your Steam Input management setting at
the moment you apply the fix, so the value a game carries always names the route it will take. The wrapper shows
a small console window while the game runs — that is deliberate and cannot be removed: a windowless
build is treated by Steam as a game, gets Steam Input hooked into it, and dies before it starts
anything.

> **Upgrading from an earlier version:** `WSGM.Launch.exe` replaces `WSGM.Deelevate.exe` and
> `steam-input-lease.exe`, and the installer removes both. Any game you had set up with one of the
> old commands needs the fix applied again — its launch option now points at an executable that no
> longer exists, so Steam would start nothing. Re-apply it from the Tools tab (below); it takes one
> press per game.
>
> Every launch option written before the lease split says `--input-lease`, which now means
> shim-only. With Steam Input management **on** — the default — those games keep working unchanged.
> If you turn it **off**, re-apply the fix for any game that needs the block, or it will silently
> stop blocking.

## Per-game launch fixes

Open the quick access panel while you are on a game's page in Steam, go to **Tools**, and pick the
fix. WSGM writes it into the running Steam client — no pasting, no restart — and **Remove launch
fixes** puts the original settings back. If the panel cannot tell which game you are looking at, it
asks.

If you have turned the Steam integration off (Settings → Steam), the same buttons copy the command
to the clipboard instead and you apply it yourself. For a normal Steam title that means pasting into
the game's **Launch Options**:

```
"%LOCALAPPDATA%\WSGM\bin\WSGM.Launch.exe" --deelevate --input-lease -- %command%
```

For a **non-Steam shortcut** that does not work — Steam ignores an exe-replacement launch option
there and runs the original target anyway. Put the wrapper in the shortcut's **Target** and the real
program in **Launch Arguments**:

```
Target:           "%LOCALAPPDATA%\WSGM\bin\WSGM.Launch.exe"
Launch Arguments: --deelevate -- "C:\Games\YourGame\game.exe"
```

## Logs

WSGM logs to `%LOCALAPPDATA%\WSGM\wsgm.log` (Settings → System → "Open log location");
the service logs to `%ProgramData%\WSGM\wsgm-service.log`; the launch wrapper to
`%LOCALAPPDATA%\WSGM\launch.log`.
