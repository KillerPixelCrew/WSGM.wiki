# Command-Line Reference

`WSGM.exe`:

| Flag                                                | Effect                                                                                                      |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| _(none)_                                            | Settings window (portable copies show the welcome dialog first)                                             |
| `--boot`                                            | Game-mode boot takeover — what the logon service starts at sign-in                                          |
| `--shell`                                           | Force game mode without the boot takeover                                                                   |
| `--settings`                                        | Force the settings window                                                                                   |
| `--overlay-test`                                    | Show the panel and taskbar without starting anything else (development/testing)                             |
| `--restore-shell`                                   | Recovery: turn off game mode at sign-in, start Explorer, exit (needs no working GUI)                        |
| `--install`                                         | Headless: install/update app files only                                                                     |
| `--setup`                                           | Headless: install app files, migrate off any legacy shell registration, write the boot file                 |
| `--uninstall-app`                                   | Headless: restore machine settings, remove shortcut/registration/files                                      |
| `--uninstall-restore`                               | Restore machine settings (display scale, UAC, lock-on-wake) from their snapshots (used by the uninstaller)  |
| `--unregister-shell`                                | Quiet restore of a legacy shell registration — no Explorer start, no UI (used by the uninstaller)           |
| `--set-uac-silent` / `--restore-uac`                | Elevated one-shot: silence/restore the UAC prompt for admins (WSGM relaunches itself elevated to run these) |
| `--disable-lock-on-wake` / `--restore-lock-on-wake` | Elevated one-shot: disable/restore the sign-in requirement on wake                                          |

`WSGM.LogonService.exe` (installed to `Program Files\WSGM`, normally driven by the setup):

| Flag          | Effect                                                               |
| ------------- | -------------------------------------------------------------------- |
| `--install`   | Create or reconfigure the WSGM Logon Service and start it (elevated) |
| `--uninstall` | Stop and delete the service (elevated)                               |

## Launch-option helpers

Both commands can be copied ready-made from the quick access panel's **Tools** tab.

Block Steam Input for one game that reads the controller itself (the `--` is required):

```
"%LOCALAPPDATA%\WSGM\bin\steam-input-lease.exe" -- %command%
```

De-elevate one game that refuses to run elevated (no `--` here):

```
"%LOCALAPPDATA%\WSGM\bin\WSGM.Deelevate.exe" %command%
```

## Logs

WSGM logs to `%LOCALAPPDATA%\WSGM\wsgm.log` (Settings → System → "Open log location");
the service logs to `%ProgramData%\WSGM\wsgm-service.log`; the de-elevation helper to
`%LOCALAPPDATA%\WSGM\deelevate.log`.
