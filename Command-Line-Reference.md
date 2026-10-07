# Command-Line Reference

These are the current entry points in WSGM 2.1. Application binaries live in
`%ProgramFiles%\WSGM\App`; per-user state remains in `%LOCALAPPDATA%\WSGM`. The parser and fixed
one-shots are in
[StartupOptions.cs](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM/StartupOptions.cs)
and [Program.cs](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM/Program.cs).

## WSGM.exe

| Flag                                                      | Effect                                                                                                                                   |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| _(none)_ or `--settings`                                  | Open Settings, or activate the resident process's Settings window.                                                                       |
| `--boot`                                                  | Run the Game Mode boot takeover. The service chooses this flag only for a Game start.                                                    |
| `--shell`                                                 | Start the resident shell session.                                                                                                        |
| `--shell --desktop-resident`                              | Start a Desktop session without Explorer takeover.                                                                                       |
| `--activate`                                              | With `--shell` or `--boot`, open the overlay in the existing/new session. Alone it still selects Settings.                               |
| `--overlay-test`                                          | Open the development sheet with preview state, without a normal shell or live device lifecycle.                                          |
| `--cef-plugins-off`                                       | Suppress common-plugin Steam CEF frontend injection for this run. Combine with a session mode.                                           |
| `--verbose`                                               | Enable debug logging for this run.                                                                                                       |
| `--restore-shell`                                         | Early desktop recovery, before logging or Avalonia; attempt to disarm sign-in start and restore Explorer before optional state recovery. |
| `--unregister-shell`                                      | Quietly restore a legacy shell-registration snapshot.                                                                                    |
| `--uninstall-restore`                                     | Restore owned HidHide changes and machine/user takeovers; a nonzero result retains unsettled recovery state.                             |
| `--setup [--answers=<file>]`                              | Setup-owned configuration and installation initialization. Answers preserve explicit setup choices.                                      |
| `--export-setup-answers=<file>`                           | Export current/default setup choices for the setup program.                                                                              |
| `--set-uac-silent` / `--restore-uac`                      | Apply or restore the saved Windows administrator prompt policy.                                                                          |
| `--disable-lock-on-wake` / `--restore-lock-on-wake`       | Apply or restore the recorded Windows wake-lock/sign-in policy.                                                                          |
| `--disable-steam-autostart` / `--restore-steam-autostart` | Rescan and disable, or restore, owned Steam autostart entries. Accepts no arbitrary entry name.                                          |
| `--disable-other-managers`                                | Detect and apply the accepted takeover of other handheld managers. Uninstall restores its recorded changes.                              |
| `--apply-steam-input-shim` / `--remove-steam-input-shim`  | Deploy or retire the owned Steam Input proxy file.                                                                                       |
| `--restore-steam-chord-template`                          | Restore Valve's guide-chord template from the owned backup.                                                                              |
| `--restore-steam-content`                                 | Restore the owned movie override and theme link.                                                                                         |

Shell/boot selection takes precedence over Settings, then overlay-test, then default Settings.
Machine-maintenance one-shots are handled earlier. `--desktop-shell-probe`, the shell-anchor process
mode and `--open-link=<url>` are fixed internal integration paths, not general command execution.
The retired `--profile=`, `--radio-probe` and device-slot install/remove flags are not current user
commands. Install or remove a `.wsgmpkg` through Settings or setup, with a restart when required.

To recover from a failing Steam plugin frontend, exit the existing WSGM resident before starting
this command. A second instance does not change the running owner's startup flags:

```text
"C:\Program Files\WSGM\App\WSGM.exe" --shell --desktop-resident --cef-plugins-off
```

If the renderer is already stuck, restart Steam while WSGM is in this recovery mode. Manual CEF
debugging must wait until the current Steam logs confirm that Steam and Big Picture have fully
finished starting; a process, port or newly created window alone is not sufficient. See
[How it Works](How-it-Works#attended-cef-debugging).

## WSGM.Setup.exe

Setup is elevated and requires the elevated account to match the interactive session user. Its
parser refuses unknown arguments. The full transaction and exit-code table is in
[setup.md](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/setup.md).

| Flag                               | Effect                                                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------- |
| _(none)_                           | Choose install, update or the same-version repair/uninstall flow from installed state. |
| `/quiet` or `/silent`              | Run without the setup pages; report through exit code and setup log.                   |
| `/update`, `/repair`, `/uninstall` | Select that setup operation.                                                           |
| `/finishdrivers`                   | Setup's scheduled post-restart USB/IP phase, followed by service installation.         |
| `/answers=<file>`                  | Quiet setup: use an explicit setup-answers file.                                       |
| `/plugin=<id>` or `/plugin=none`   | Select the device package or no device package for quiet setup.                        |
| `/removedata`                      | Uninstall: request user-data removal while preserving unsettled recovery obligations.  |
| `/keepcomponents`                  | Uninstall: keep USB/IP and HidHide.                                                    |
| `/payload=<directory>`             | Development: use that payload directory instead of the embedded payload.               |

Quiet setup never restarts Windows itself. Exit code `6` means the driver update needs a restart,
sign-in startup is disabled and WSGM has not been restarted. The `/finishdrivers` phase completes
the driver and service work on the next boot.

`WSGM.LogonService.exe --install` creates/reconfigures and starts the service; `--uninstall` stops
and removes it. Setup owns both operations.

## WSGM.Launch.exe

This wrapper de-elevates an ordinary game and/or holds a Steam Input lease for its process tree. The
overlay's Steam > Per-game launch fixes normally composes the command.

| Flag                          | Effect                                                                                                                  |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `--deelevate`                 | Start the target at medium integrity.                                                                                   |
| `--input-lease`               | Hold an input block through the resident Steam proxy; never inject. Failure to acquire is reported and launch proceeds. |
| `--input-lease-inject`        | Acquire the input block through explicit injection into Steam.                                                          |
| `--`                          | End wrapper options; the following command belongs to the game.                                                         |
| `--status`                    | Report the gate's lease/handle status.                                                                                  |
| `--rescan`                    | Ask Steam to rediscover controllers.                                                                                    |
| `--target-name <process.exe>` | Override the gate's target process name.                                                                                |
| `--payload <dll>`             | Override the input-gate payload path.                                                                                   |

A launch needs at least one behavior. The two lease modes are mutually exclusive and either can
combine with de-elevation; standalone diagnostics do not require a game command. Child environments
remove `SDL_GAMECONTROLLER_IGNORE_DEVICES`, which would otherwise also hide WSGM's virtual pad. The
wrapper waits on the contained process tree so a launcher exiting does not release the lease while
its game still runs.

For a Steam title, Launch Options:

```text
"C:\Program Files\WSGM\App\WSGM.Launch.exe" --deelevate --input-lease -- %command%
```

A non-Steam shortcut needs the wrapper as Target because Steam ignores an executable-replacing
launch option there:

```text
Target:           "C:\Program Files\WSGM\App\WSGM.Launch.exe"
Launch Arguments: --deelevate -- "C:\Games\YourGame\game.exe"
```

WSGM composes existing options and records the shortcut's original values before changing them. With
CEF disabled, the launch-fix controls provide the command for manual use.

## WSGM.PackagedLaunch.exe

The Library Importer writes these commands for Xbox/UWP/MSIX titles. This launcher is separate from
`WSGM.Launch`; it does not compose with that wrapper's de-elevation mode.

```text
WSGM.PackagedLaunch.exe --aumid <family!app> --mode steam-overlay|controller-only
                       [--multiplayer] [--acknowledge-ban-risk] [--args <text>]
                       [--diagnostics] [--report-privileges]
WSGM.PackagedLaunch.exe --recover
WSGM.PackagedLaunch.exe --help
WSGM.PackagedLaunch.exe --follow [--dir <install-folder>] [--marker <instance-folder>]
                       -- "<launcher-program>" <arguments>
```

`controller-only` never injects. The experimental `steam-overlay` route requires the explicit
acknowledgement when combined with `--multiplayer`; compatibility with anti-cheat is unverified.
Runtime classification comes from the activated process, not a `--runtime` option. `--diagnostics`
is for attended investigation. `--recover` releases abandoned package-lifetime exemptions and
reports failure if any remain recorded.

Follow mode requires at least one non-root directory or marker path, starts the launcher and
supervises only its recognized game. A marker is for the Java process naming that Minecraft
instance. Arguments after `--` are preserved from the raw Windows command line. It injects nothing.
See
[the launcher guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/packaged-game-launcher.md)
for process identity, job ownership, recovery, refusal outcomes and dated hardware evidence.

## Logs

| Owner                  | Path                                      |
| ---------------------- | ----------------------------------------- |
| WSGM                   | `%LOCALAPPDATA%\WSGM\wsgm.log`            |
| Game wrapper           | `%LOCALAPPDATA%\WSGM\launch.log`          |
| Packaged-game launcher | `%LOCALAPPDATA%\WSGM\packaged-launch.log` |
| Logon service          | `%ProgramData%\WSGM\wsgm-service.log`     |
| Setup                  | `%ProgramData%\WSGM\setup.log`            |

Report the relevant log and the action that preceded the failure. Dated captures and older
successful runs do not establish the current Steam startup's readiness or a new hardware pass.
