# How it Works

WSGM rebuilds the SteamOS Game Mode experience on Windows 11. You sign in, you land in Steam Big
Picture, you drive everything with the pad and the touchscreen, and you only see the desktop when
you ask for it.

This page follows the WSGM 2.1 source and explains how its parts work together. The reference
handheld is an MSI Claw 8 AI+ A2VM, and the reference Desktop-first machine is a desktop PC behind
an HDMI switch. A dated hardware result below belongs to that machine and build; this documentation
update is a source review, not a new hardware pass.

Source paths such as `Core/` and `Shell/` are relative to
[src/WSGM](https://github.com/KillerPixelCrew/WSGM/tree/master/src/WSGM). Reusable libraries are
pinned under `external/`; there is no current `native/SteamInput` project. The
[documentation index](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/README.md),
[architecture](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/architecture.md) and
[complete source map](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/source-map.md)
connect every project to its contracts, implementation and tests. Public C# declarations carry XML
documentation beside the code, emitted for IntelliSense; the detailed documents add lifecycle,
ownership, failure behavior and evidence.

The boundaries are deliberate:

| Owner                        | Responsibility                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------- |
| WSGM session                 | Startup and recovery, configuration, user policy, service lifetime and shared state.                    |
| Overlay and Steam pages      | Render that state and send user intent to the same services.                                            |
| SteamUiToolkit               | Steam discovery, CDP transport, patch lifecycle, bridge, reusable native surfaces and client API calls. |
| WindowsDeviceControl         | Windows API calls and their native results, without WSGM policy.                                        |
| Device and common plugins    | Hardware protocols and optional integrations behind the MIT SDK contracts.                              |
| Setup, service and launchers | Install and restore the product, enter the user's session, and supervise the correct game lifetime.     |

A control follows this path in either UI: a user edit reaches its session service, the service
validates current identity and policy, a library or plugin performs the operation, and a new
observation is published to both surfaces. Configuration stores the intended policy; an observed
state or a completed task alone is never treated as a durable preference.

The page starts at sign-in, follows the session and input lifetimes, then covers performance, power,
Steam integration, plugins and the two libraries. Exact interfaces and source locations live in the
linked references rather than a second copy of every member signature.

---

## Starting at sign-in: the logon service

Explorer stays your registered Windows shell. Earlier versions replaced the per-user
`Winlogon\Shell` value, and it turns out a session where Explorer never initializes has broken touch
features, most obviously the touch keyboard. Letting Explorer start normally and then ending it is
what works. 2.0 deleted the registration path entirely; `Core/ShellRegistration.cs` now only
restores a snapshotted value for recovery and uninstall.

A SYSTEM service, `WSGMLogonService` (`src/WSGM.LogonService/`, raw SCM API), listens for
`WTS_SESSION_LOGON`. It ignores console connect, so a fast-user-switch reconnect leaves whatever is
running alone. A startup sweep catches autologons that beat the service: a session logged on less
than 60 seconds ago counts as fresh.

On logon the service reads `%LOCALAPPDATA%\WSGM\boot.json`, which WSGM writes out from `config.json`
on `--setup`, on every Settings save and on every shell start (`Core/BootManifestWriter.cs`). Two
settings feed it, `StartAtSignIn` and `StartMode` (`Desktop` or `Game`). Starting with Windows and
taking the screen over are separate choices, so a desktop PC can have the first without the second.
They become `GameModeBoot` and `DesktopResident`, and both are false when the sign-in start is off.
The old `GameModeBootEnabled` switch is migrated on load by `Core/ConfigRepair.cs`.

The user-writable manifest records an executable path and boot policy. `BootManifest.TryParse`
validates its schema and a nonempty `ExePath`; `SessionLauncher` checks that the named file exists,
then launches that path with fixed `--boot` or `--shell --desktop-resident` arguments as the same
session user. The policy can request that user's linked elevated token. This is not a canonical-path
enforcement check: the current service reads `manifest.ExePath`. A pending setup transaction
independently blocks service startup.

Two timing traps, both found on hardware:

- The logon notification fires before Winlogon has started Explorer. Gating the takeover on "is
  Explorer running" left Explorer alive behind Big Picture, so `--boot` now runs the takeover
  unconditionally and waiting for Explorer is part of it.
- It also fires while LogonUI still owns the screen, and `WTS_SESSION_DESKTOP_READY` never arrives
  at all on the Claw. `Core/InputDesktop.cs` polls `OpenInputDesktop` until the input desktop is
  `winsta0\Default`. Without that wait, Steam audio leaks out behind the Welcome screen.

The service keeps the launched pid as a watchdog. If WSGM exits dirty in an active session with no
Explorer, it gives the session's shell anchor (below) five seconds to restore a proper Explorer,
then starts Explorer itself with the unlinked token, once per logon. It never relaunches WSGM.

The crash-loop breaker counts shell starts: three inside two minutes disarms the sign-in start.
`boot.json` gets both flags off, `StartAtSignIn` is cleared, the shell snapshot is restored and
Explorer is started if none is running. `StartMode` is left alone, so re-enabling in Settings brings
back the mode you chose. A shell session reaching normal return without `StartupFailed` resets the
counter, even if a cleanup step reported failure; dirty process deaths and failed starts retain it.
`--restore-shell` disarms the same way by hand.

`StartupOptions.Parse` picks one mode from the command line: `--boot`, `--shell`,
`--shell --desktop-resident`, `--settings` (or nothing) and `--overlay-test`. Double-clicking the
exe always lands on Settings. The service logs to `%ProgramData%\WSGM\wsgm-service.log`, because
SYSTEM must not write into user profiles, and WSGM's own
`Run mode: Shell (service boot, elevated=…, session N)` line keeps `wsgm.log` the main surface.

## Game Mode boot

`ShellSession.StartBootTakeover` (`Shell/ShellSession.cs`) runs in this order: show the splash (it
re-covers on display change, since posture is applied later), wait for the input desktop, wait for
Explorer to be ready, exit Explorer with a 30 second budget, apply posture, create the tray host and
start the startup apps while skipping anything Explorer already autostarted, then start Steam,
strictly after Explorer is gone.

Explorer readiness (`Shell/ExplorerReadiness.cs`) means `GetShellWindow()` plus `Shell_TrayWnd`,
then a settle period (`ExplorerLogonSettleMs`, 5 seconds by default) for Run-key and Startup-folder
processing, with a 60 second hard cap. If a Big Picture window shows up under the cover, the wait
ends immediately.

### Ending Explorer

Explorer is the registered shell, so Winlogon's `AutoRestartShell` brings it back when it dies.
`ExplorerDesktopHost.ExitExplorerAndWaitAsync` (`Core/ExplorerDesktopHost.cs`) posts `0x5B4`
(`WM_USER+436`, the Ctrl+Shift taskbar "Exit Explorer" command) to a pid-verified `Shell_TrayWnd`.
That deliberate shutdown is the only exit Winlogon does not respawn. Two other approaches failed on
the device: `Process.Kill` respawned within a second, and Restart Manager's `RmShutdown` wedged a
fresh Explorer for about 30 seconds with error 351 and then respawned it anyway.

Explorer pids get snapshotted first. A pid outside the snapshot is a Winlogon replacement and is
never killed, because fighting `AutoRestartShell` loops forever. The orderly exit is retried once
against the fresh shell under the same deadline. If the replacement persists, the exit fails open:
desktop mode is kept and you see `Couldn't exit Windows Explorer safely`.

A shell extension can hold Explorer open after its taskbar has gone. The current code never
terminates a lingering Explorer process. It requests the orderly exit, can post `WM_CLOSE` to
windows owned by the retired shell, and waits within its deadline for the shell to settle. A
Winlogon replacement is not a process to kill. If the shell does not settle, the transition fails
open to the desktop. The earlier termination/grace behavior is not the current recovery contract.

### What the splash taught me

Big Picture's Chromium UI stops rendering while it is fully occluded, so an intro video that
initializes under an opaque cover just stays black. `Shell/BootSplash.cs` polls for the Big Picture
window every 250 ms and starts fading the moment it appears, and the first tick drops the layered
alpha below 255, which lifts the occlusion. A no-activate splash did not help. After the splash
closes, leave Steam alone: a `steam://open/bigpicture` re-activation during the intro kills the
video.

The detection poll must not throw. Narrowing the blanket catch in `WindowFinder.FindProcessIds` let
an exception escape, so Big Picture was never detected and the cover sat over a black intro on every
single boot.

`Shell/SplashPolicy.cs` holds two rules. The splash always shows on Game Mode entry, because it is
the cancel surface. Its 120 second Big Picture timeout starts when Steam is actually asked, not when
the cover goes up, because my reference machine waits for a TV behind an HDMI switch and a timeout
measured from the cover would fire in the middle of exactly the wait the cover exists for.

The "Switch to desktop" button cancels the waits while Explorer is still up. Once Explorer's exit
has been requested it cannot be undone, so the button skips every game-mode side effect and
completes an ordinary desktop transition without letting Big Picture start.

### The splash is yours

The cover is rendered from the `Splash` section of `config.json`, and WSGM puts no branding on it.
Text, spinner, background, logo and placement are all configurable, and a look exports as a
`.wsgmsplash` zip.

That archive arrives from strangers, so `Core/SplashTheme.cs` treats it as hostile. Entry names must
equal their own file name: a drive-relative `D:logo.png` has no separator yet is rooted, and
`Path.Combine` throws the directory away in front of it. Decompression is bounded by a counted copy,
not by the sizes the archive claims. Image paths in the JSON are replaced by whatever the import
actually extracted, so a theme cannot point the Settings thumbnailer at a remote share.
`Core/ImageHeader.cs` checks declared pixel dimensions before anything decodes, because a few
kilobytes of PNG can declare a multi-gigabyte bitmap.

Saving picked images happens in two phases (`Core/SplashAssets.cs`): stage GUID-named sidecars,
write the config pointing at them, then promote with same-directory moves. A failed config write can
never leave the config naming an image that was already overwritten.

## Desktop Mode

Desktop Mode is a full resident session, not a cut-down agent. Plugins, overlay, hotkey, chord,
application monitor, performance services, permitted Steam integration and config watching all run.
Explorer stays the shell, so there is no takeover, no replacement tray host, no Game display
posture, no startup-app sequence and no Big Picture request.

WSGM starts the windowed Steam client itself after the input-desktop barrier, so Steam inherits
WSGM's integrity rather than the user's own autostart. `Shell/SteamExitPolicy.cs` decides what an
observed Steam exit means. Game mode needs Steam on screen, so it relaunches Big Picture or shows
the overlay. A desktop session has Explorer, so it restarts the windowed client or does nothing, and
it never interrupts you with the overlay. A deliberate "Close Steam" sets `SteamClosedByUser`,
otherwise the session would immediately start Steam back up.

A notification icon (`Shell/DesktopTray.cs`) offers Open WSGM, Enter Game Mode, Settings and Exit
WSGM. It is hidden in Game Mode and is separate from Game Mode's `TrayHost`. Exit leaves the logon
service installed. The Start Menu shortcut runs `WSGM.exe --shell --activate`: with Explorer running
that starts the Desktop session, and running it again tells the existing instance to open the
overlay.

This mode exists because gaming PCs and DIY Steam Machines want WSGM's overlay, plugins and Steam
ownership without giving up the desktop at sign-in. Game Mode is launched from it.

## Entering and leaving Game Mode from the desktop

Entry is one cancellable transaction, `Shell/GameModeEntryTransaction.cs`. The order: record what to
return to, run the entry actions, wait for every required display, persist the pending return
layout, prepare the Explorer anchor, re-check the displays, exit Explorer, apply the layout, request
Big Picture, commit.

Everything before Explorer leaves is undoable, so the splash offers Cancel and a failure puts the
desktop back exactly as it was. The Explorer exit is the boundary. After it there is no cheap
desktop to go back to, the button becomes "Switch to desktop", and later failures compensate
forwards. If Explorer refuses to exit, desktop mode is kept.

Big Picture is requested after the exit and after the layout, which reverses the old order.
Requesting it first was a latency optimisation for a Steam that was not running yet. In a resident
session Steam is already up, the splash covers the whole transaction, and a Big Picture window
created before the layout lands on the wrong display at the wrong scaling.

The display wait has no deadline, only cancellation. My reference setup puts a TV behind an HDMI
switch, and how long that takes is up to a person and some consumer hardware, so a timeout would
only ever fire on the honest case. `Shell/DisplayArrivalWaiter.cs` requires two identical
observations a settle apart, because a monitor behind a switch enumerates, disappears and
re-enumerates while the sink negotiates. `Interop/DisplayChangeWindow.cs` is a hidden top-level
window that hears `WM_DISPLAYCHANGE`, which a message-only window never does. It only shortens the
wait, and a five-second backstop poll keeps things correct when no broadcast arrives.

Leaving: pause the Steam monitor, close Big Picture, restore the layout the session owes the
desktop, start Explorer through the anchor, run the leave actions, resume monitoring and supply the
windowed client. The layout goes back before Explorer, because Explorer sizes its taskbar and icons
to whatever the displays say when it starts. Leave actions run only after Explorer recovery
succeeds.

`AppConfig.GameModeLaunch` holds four ordered lists of plugin action steps, run on entering Game
Mode, leaving it, desktop startup and desktop wake (`Shell/PluginActionSequence.cs`). Entry stops at
the first step that did not succeed; the other three run every step and report failures. Nothing is
ever retried, because a `Dispatched` or `Unconfirmed` outcome means the command may already be on
the wire. Compensation before the boundary runs the leave actions whenever an entry step was
dispatched or uncertain, but a `Rejected` step changed nothing and earns none. An IR burst there
would move a switch nobody asked to move. Desktop startup and wake are coalesced by
`Shell/DesktopActionAdmission.cs`: one run at a time, a five-second cooldown, and never while Game
Mode is active or a transition is in flight, because the notifications around a sleep overlap.

## Restoring Explorer

An Explorer started by the de-elevating scheduled task inherits the Task Scheduler's job, and
desktop launchers like Mod Organizer 2 then fail `CREATE_BREAKAWAY_FROM_JOB` with error 5. So the
task is recovery, not the normal path.

Immediately before an orderly exit, WSGM resolves the canonical current-session, medium-integrity
Explorer taskbar owner. The normal route captures it as the parent of one medium, jobless anchor
(`Core/ExplorerShellAnchor.cs`, installed as `WSGM.ShellAnchor.exe`). The anchor accepts only its
authenticated per-session request for the fixed Explorer path. A shell already in a job can supply
its verified token through the repair route; the anchor is permitted to remain job-bound only when
its source Explorer was job-bound too. That supported degraded path is logged, not presented as a
normal jobless desktop. Unknown job membership or failed verification preserves the existing shell.

Owner loss is judged strictly. Pipe EOF alone is not loss; the anchor keeps its role until the
retained owner process exits or the stop event fires. On abnormal WSGM loss it waits briefly for
another recovery actor, checks the session is still active, and only then restores Explorer.

Success is the observed taskbar owner, not the created pid. The transition completes when
`GetShellWindow` and `Shell_TrayWnd` share one owner for a stable 500 ms and that owner passes the
same checks again. A medium Explorer in a job is a degraded desktop, and a wrong-image, elevated or
unsettled taskbar is a failure. Once an anchor request may have crossed the pipe, WSGM never
dispatches the scheduled task as a second creator and never recreates `TrayHost` while a late shell
may still appear.

The scheduled task is the last resort when no anchor request was dispatched, and its result is
always reported as degraded even when the Explorer it produced happens to be jobless. Shutdown keeps
the anchor alive until the desktop is verified.

## Steam autostart takeover

A Steam that Windows started first does not have WSGM's integrity, and Steam Input then silently
loses its reach over elevated windows. Owning how Steam starts is WSGM's own behaviour, so this is
the recorded exception to "Settings configures WSGM itself only".

`Core/SteamAutostart.cs` scans `Run` values in HKCU and HKLM including the 32-bit view, shortcuts in
either Startup folder, and scheduled tasks with a logon trigger. Tasks are read as XML from
`schtasks /Query /XML`, because the table output is localized. Matching compares the resolved
executable against Steam's own path, and an unquoted command is resolved the way Windows does it, by
successive prefixes rather than at the first space.

`Core/SteamAutostartTakeover.cs` disables an entry the same way Task Manager's Startup tab does, by
writing Windows' own `StartupApproved` bytes or disabling the task. Nothing is deleted. The previous
state is recorded in `SteamAutostartDisabled` before the write, so an interrupted takeover is still
undoable, the disable operation trusts the accepted task result or exact approval-byte write; it
performs no confirming read. Recording or write failures stay pending. Restore only undoes an entry
that still carries WSGM's own value, so a decision you made afterwards wins.

HKLM and task changes need elevation and go through the `--disable-steam-autostart` one-shot, which
rescans and takes no name from its command line. A sign-in never prompts: an unelevated re-check
disables user-scope entries and warns about the rest. The elevated route is taken by setup after
consent or by Settings > System "Take over again". `--restore-steam-autostart` runs from the
elevated uninstall restore.

## Elevation and de-elevation

UIPI is the reason. A medium-integrity process cannot send input to, inject into, or take foreground
from a high-integrity one, so an unelevated Steam goes dead against elevated games. Steam has no
"run elevated" switch, but children inherit elevation, so an elevated WSGM gives you an elevated
Steam. WSGM's own overlay and edge swipes ride the same chain.

`Core/ElevationPolicy.cs` is one rule for both callers. WSGM wants elevation when Steam is already
elevated (including a `RUNASADMIN` compat flag), when an enabled startup app is marked elevated,
when device integration is on, or when WSGM starts Steam at its own integrity, which is the default.
`SteamLaunchUnelevated` removes that last reason and sends the cold start through the de-elevating
task. `Core/SelfElevation.cs` relaunches on the rule and `BootManifestWriter` projects it, so a
shortcut start and a sign-in start land at the same integrity. The logon service elevates through
the linked token silently; otherwise `SelfElevation` does a `runas` relaunch, which is one UAC
prompt.

Getting back down is harder. The textbook `TokenLinkedToken` route fails with error 1346 from user
land, because it needs `SeTcbPrivilege`. What works is a one-shot scheduled task with
`InteractiveToken` logon and no `RunLevel` (`Core/UnelevatedLauncher.cs`). The task XML must be
UTF-16, and `/NoUACCheck` is never shipped because EDRs flag it. Normal desktop returns use the
authenticated anchor and `ExplorerDesktopHost` verification. Terminal recovery uses
`ExplorerLauncher` under a bounded 30-second deadline with repeated taskbar observations.

### The per-game wrapper

`WSGM.Launch.exe` is the single wrapper for games that reject elevation or need a Steam Input lease:

```
"...\WSGM.Launch.exe" [--deelevate] [--input-lease | --input-lease-inject] -- %command%
```

`--input-lease` holds the lease through the resident shim and never injects; `--input-lease-inject`
is the only route that injects. The wrapper stays alive for the target's lifetime, preserves
arguments and working directory, and stops the target tree if Steam terminates it. It waits on a job
object, never on the process, because a game behind a launcher exits its root process seconds in and
waiting on that released the lease mid-session.

Four things have to hold when Steam is elevated, each one a separate failure I hit:

- The wrapper is a console executable. Steam treats a windowless `WinExe` as a game and hooks Steam
  Input into it, and the wrapper died before it could even log.
- The handshake pipe grants `WindowsIdentity.User` explicitly. `PipeOptions.CurrentUserOnly` on an
  elevated server grants `BUILTIN\Administrators`, which is deny-only in the child's filtered token,
  so the connect fails with "Access is denied".
- The medium child launches with `__COMPAT_LAYER=RunAsInvoker`. Without it, a `RUNASADMIN` target
  fails a medium `CreateProcess` with error 740.
- Non-Steam shortcuts take the wrapper as Target and the real program as Launch Arguments, because
  Steam ignores an exe-replacing launch option there. `Core/SteamLaunchConfig.cs` writes that layout
  into the running client.

Every controlled child environment removes `SDL_GAMECONTROLLER_IGNORE_DEVICES`. Steam sets it to
hide direct controllers from SDL, and that also suppresses WSGM's VIIPER virtual pad regardless of
whether the lease worked.

The lease is the outer layer. The elevated parent acquires it before the de-elevation hand-off and
releases it after the medium child reports exit, because a medium process cannot inject into
elevated Steam. A lease failure logs, tells you, and launches anyway. An impossible de-elevation
(UAC off, no limited token) also fails open, but only when the parent's own token says so; a forged
failure tag from another same-user process is refused. `launch.log` records the variable's
disposition, the target filename and the lease outcome under the wrapper pid, never the environment
block.

## Configuration and publication

`Core/ConfigStore.cs` owns serialized reads and explicit writer transactions for one user. A read
reports Loaded, Absent, Corrupt or Unreadable; only absence supplies normal writable defaults.
Writes acquire the same user mutex, read fresh state, change the caller's fields and replace the
file atomically. A nested writer is refused. A corrupt original remains intact with a
content-addressed backup; a schema upgrade preserves the previous bytes before its first
replacement.

`ShellSession.Config.ApplyReloadedConfig` owns live reload. It debounces file changes for 500 ms,
reads on a worker, checks the reload generation and fans out on the UI dispatcher with failures
isolated per consumer. A surface does not overwrite a whole stale configuration just because it
changed one setting. Services publish detached observations, while controls retain drafts until the
explicit commit route appropriate to that control. The
[configuration guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/configuration.md)
maps the store, repair, setup answers and reload flow.

## Machine settings: change exactly, restore exactly

Snapshot before the first write, restore the snapshot exactly, survive crashes. Snapshots live in
`config.json` so a recovery process can undo what a crashed session changed.

- UAC prompts (optional): `ConsentPromptBehaviorAdmin` and `PromptOnSecureDesktop` set to 0 through
  the elevated `--set-uac-silent` and `--restore-uac` one-shots (`Core/UacSettings.cs`). `EnableLUA`
  is read for display and never written, so UAC stays on.
- Lock-on-wake (optional): `Core/LockScreenSettings.cs` snapshots every power scheme's console-lock
  AC and DC values, the policy override and `NoLockScreen`, persists them, then writes, through the
  `--disable-lock-on-wake` and `--restore-lock-on-wake` one-shots.
- Display scaling (`Core/DisplayScale.cs`): the Default posture captures every per-display scale,
  persists it, and only then drops to 100%. Capture-then-set means a crash between the two cannot
  strand you. A Custom layout is a separate subject.
- `StartupToGamingHome = 0` (`Core/ShellRegistration.cs`, HKCU): with Explorer as the boot shell,
  the Xbox Full Screen Experience would otherwise compete at sign-in. Snapshotted and restored like
  everything else.
- Device posture: hands off. Current WSGM does not read or write `ConvertibleSlateMode` or
  `TouchKeyboardTapInvoke`. Windows owns posture.

## Install, update, uninstall

`src/WSGM.Setup` builds the current Avalonia setup executable. The installed product is under
`%ProgramFiles%/WSGM`: `App` contains application binaries, `Plugins` contains `.wsgmpkg` files, and
`Setup` holds the cached setup and bundled packages for offline repair. Per-user configuration and
recovery remain in `%LOCALAPPDATA%/WSGM`; machine component and bundle records live under
`%ProgramData%/WSGM`. The former Inno installer and local-app-data binary layout are historical.

Setup requires the elevated account to match the interactive session user. It holds
`Global\WSGM.SetupOwner`, recovers any unfinished file transaction, detects matching device and
graphics package offers, then presents Profile followed by Customize. A fresh installation defaults
to Full with a selected device package and Minimal without one until the user changes it.
Steam-first/Desktop-first and start-at-sign-in are separate choices. Updates and repairs start from
exported current answers, so they preserve configured behavior. `--setup --answers=<file>` applies
the result; Quick Setup and `--profile=` are retired.

The update sequence is one recovery-aware transaction:

1. Stop the logon service before asking WSGM to exit, so the watchdog cannot race setup.
2. Signal `Local\WSGM.ExitForUpdate`. WSGM gives Steam and launch wrappers a ten-second pre-stop,
   then has its own ten-second cleanup budget. Setup polls for 22 seconds before ending only its own
   WSGM images; it never force-kills Steam or the game-wrapper trees.
3. Retire the shell anchor only after its `RecoverySettled` signal. Ask Steam to exit gracefully and
   refuse replacement while Steam or a launch wrapper still maps the payload.
4. Acquire the device-owner reservation, journal the app/setup/package changes, stage the
   replacement and retain the prior version until the transaction settles.
5. Apply setup answers, register the service, check controller prerequisites, install selected
   ancillary components, and update owned shortcuts and registration.

Normal setup runs USB/IP with `-CheckOnly`. A missing or outdated driver disables the sign-in
service and records the `/finishdrivers` RunOnce phase for the next boot. Until then setup starts no
WSGM session; quiet setup reports exit code 6. The second phase installs the driver on that fresh
boot and installs the service. Quiet completion starts no application; the interactive RunOnce
completion can offer Start WSGM afterwards. Runtime controller initialization never installs a
driver. HidHide and the bundled WebView2 runtime have their own setup steps. RTSS is downloaded only
when explicitly selected and missing; that independent optional step can fail while the rest of
setup completes.

`setup-transaction.json` records recovery obligations across application, package, setup and
registration changes. An unfinished transaction blocks ordinary shell and service launches rather
than mixing versions. Repair recovers the transaction before doing new work.

Uninstall closes the same owners, restores the owned Steam Input proxy, guide-chord template and
content overrides, unregisters the service and any legacy shell setting, and restores HidHide plus
machine/user takeovers. It removes only drivers setup recorded as owned and selected for removal.
Optional user-data deletion preserves unresolved recovery ledgers; packaged-game lifetime exemptions
must be settled first. Its final self-delete is deferred until setup no longer maps its own files.

The [setup guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/setup.md) records exact
paths, flags, exit codes, transaction phases and failure handling. The overlay's prerequisite banner
can enable Device Integration, but a missing driver sends the user back to setup.

## Recovery: every way out restores everything

You must always be able to get the desktop back, and no crash may leave a machine-level change
behind. From the outside in:

- The service watchdog: a dirty exit with no Explorer gets the anchor's five-second grace, then
  Explorer from the unlinked token.
- The shell anchor: restores Explorer on abnormal WSGM loss using its verified owner, with degraded
  job-bound recovery reported when applicable.
- Fail-open transitions: Explorer refusing to exit never yields half a game mode.
- The crash-loop breaker: three shell starts in two minutes disarms the sign-in start.
- `Panic()` on any unhandled exception in shell mode: restore the shell snapshot, destroy the tray
  host, delegate to the anchor when one owns recovery (otherwise start Explorer), restore display
  scales, release the lease.
- `--restore-shell`: runs before logging and Avalonia, attempts to disarm the sign-in start,
  restores the shell snapshot and starts and verifies Explorer before optional layout/audio
  recovery. It acquired no Steam Input lease; a crashed owner's pipe closes with that process.
- The Steam Input lease is pipe-backed and dies with the process.
- A corrupt `config.json` stays in place and is copied to `config.bad.<SHA256>.json`; unreadable and
  corrupt files do not become writable defaults. Recovery snapshots are preserved rather than
  overwritten by a fresh configuration.

Underneath all of it, the log file is the test harness. Real testing happens through pasted
`wsgm.log` and `wsgm-service.log`. Every decision path logs a distinctive line, poll loops go
through `Log.Change` so a steady state does not drown the file, and `Warn` means behaviour changed,
not "something did not happen". If a behaviour cannot be diagnosed from a pasted log, it cannot be
maintained.

### A note on the runtime

WSGM is a self-contained CoreCLR application on .NET 10, not NativeAOT. The runtime ships beside the
exe, so nobody needs a .NET install. COM interop and WinRT projections work in-process now: volume
goes through Core Audio in `external/windows-device-control`, radios use `Windows.Devices.Radios`
and `Windows.Devices.Bluetooth` directly, and plugins load dynamically against the shared SDK. The
native helpers `WSGM.VolumeControl.dll`, `WSGM.Radio.dll` and `WSGM.RadioProbe.exe` are gone, and
the installer deletes them on update. What is still native is the Steam Input lease payload and
VIIPER. Memory is covered further down.

---

## The Steam Input Lease

When Steam Input's desktop profile activates, Steam takes the controller away from every API on the
system, in every process, the moment a non-game window has focus.

The things that do not work have not changed. Reading the APIs directly returns the profile's
output. HidHide hides the pad from Steam too. And `steam://forceinputappid/480`, which 1.x shipped,
could leave Big Picture deaf, survived WSGM crashes, and only ever emitted a plain Xbox pad.

What ships instead is the Steam Input Lease
([external/steam-input-lease](https://github.com/KillerPixelCrew/steam-input-lease), Rust with a C
ABI). While a lease is held, a gate inside `steam.exe` denies HID and XInput access in that one
process. SDL in WSGM reads the pad directly and Steam's layout is untouched.

### Getting the gate into Steam

The gate is a search-order proxy DLL that Steam loads by itself. `Core/SteamInputShim.cs` copies
`steam_input_gate.dll` into Steam's directory as `XInput1_4.dll`, or as `dinput8.dll` when that name
is taken, and Steam maps it on its next cold start. The ordinary UI host connects through
`SteamInputPipeLease.Connector` and the managed `SteamInterop` client with `AllowInjection=false`;
the separate launch wrapper has an explicitly requested injection route. I checked against the live
client that Steam does not harden its search order and that nothing in its directory statically
imports XInput or DirectInput.

Three deployer rules carry weight. Ownership is proven by finding the `WsgmSteamInputGateProxy`
export in the file's own bytes, because ValvePlug and Special K claim the same file names. Disabling
parks the file as `.dlld`, because a rename succeeds while Steam has the DLL mapped and a replace
does not. And inside the gate, the real module is resolved by its full System32 path, because a
bare-name load would just return the gate's own image.

### Doing nothing at load

MinHook's `MH_ApplyQueued` suspends every thread in the process. Doing that while the proxy was
mapped during Steam's own startup hung Steam on the first cold boot after an install. So hook
installation now waits for the first lease.

The second hang was a livelock. The gate's self-identity guard fails closed while its own module
handle is unknown, and that handle was being recorded on a worker thread that could not run until
the loader lock was released. In that window every XInput call reloaded the real DLL and cached
nothing, while SDL probed four controller slots and retried. The fix was one line: record the handle
in `DllMain` from the `HINSTANCE` the loader already hands you. Ten clean boots in a row followed.
Every proxy export now also starts blocked until the worker has cached the forwarding table.

A later hang got traced and cleared the proxy: it finished in 2 ms, identical to a good boot. That
one turned out to be CEF touching Steam's front end before a Big Picture window existed
(`docs/steam-cef-system.md`).

### The rules

`Core/SteamInputBlocker.cs` keeps four rules. The lease is scoped to a focused WSGM surface. The
owner is claimed before presentation and native acquisition follows asynchronously; claiming does
not prove the pipe has already answered. It is released after the last owner drops its claim. It is
an open named-pipe connection, so a WSGM crash releases it. A normal release asks Steam to
rediscover its controllers. Failures fail open: no resident payload means the surface opens
unblocked.

The per-game sibling is still there. `WSGM.Launch.exe --input-lease -- %command%` holds a lease for
as long as a game's process tree lives, and `--input-lease-inject` is the only shipped route that
injects. The wrapper also strips Steam's inherited `SDL_GAMECONTROLLER_IGNORE_DEVICES` from the
child, which was otherwise hiding the direct controller from the game's own SDL.

### Steam menus and keyboard

OEM menu actions keep the physical controller managed. `ShellSession.ToggleSteamSurfaceAsync` asks
the virtual target to press Steam's own button for 200 ms: Guide for the menu, and the Deck's Quick
Access button or Guide+A for QAM. The release happens even on cancellation. When an active target
cannot supply the press, the fallback is Big Picture's shortcut and works only while Big Picture is
visible. The action changes neither HidHide nor the lease.

The external keyboard action closes the sheet first. In Game Mode it invokes
`SteamNativeSurfaceCommands.ReplayAsync` on the exact observed game-overlay or main-window identity
and CEF generation, refusing ambiguity. In Desktop Mode it uses Windows' touch keyboard. Internal
text and credentials stay in `KeyboardPanel` inside the overlay.

### Owner claims

`SteamInputBlocker.NewOwner` gives each top-level surface its identity. `Hold` and `Drop` change the
owner set and queue a serialized reconciliation; they never wait for native acquisition on the UI
thread. A detached lease releases on its own serialized task, so a newly opening surface need not
wait for controller rediscovery. Every deactivate/close drops its owner even if acquisition failed.

Settings claims while it is open, not minimized, and active or driving a child surface. An existing
resident session receives Settings activation before a second UI runtime is created, keeping
Settings at the integrity of the session's Steam. During the overlay-to-Settings handoff, the
sheet's 150 ms close grace overlaps the new Settings owner, so the set does not empty between them.
Normal process shutdown and panic release the process-root blocker; recovery one-shots never owned
it.

### Keeping guide-chord edits

`SteamGuideChordMirror` watches the Neptune chord autosave while the managed Steam Deck target and
the preference are active. The Windows client reloads `controller_base/chord_neptune.vdf` in its
guide-chord editor, so autosave alone does not preserve edits. The mirror writes the layout at
Valve's original byte length, keeps the original beside it and restores that original on disable,
target retirement, shutdown or uninstall. A layout that cannot fit is refused rather than breaking
Steam's startup size verification. The reset gate restores Valve's template before Steam performs
Reset to defaults. The source and dated evidence are in the
[Steam input guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/steam-input.md).

### What it costs

Measured on the development machine on 2026-08-12 with `steam-input-lease.exe` and a real Steam
Controller: acquire took the pad from Steam, and Steam rediscovered it within 700 ms of release. A
warm acquire plus release costs 41 to 42 ms and one pipe reply 12 to 16 ms. The old injection-era
cold path cost 492 ms.

---

## The quick access sheet

The overlay is one fullscreen Avalonia window on the display of the application that summoned it.
`OverlayWindow` keeps one `Avalonia.LiveBackdrop` attachment while open: a native companion behind
it draws the desktop through DirectComposition, with a configurable 0–60 physical-pixel blur, 8 by
default. If the attachment is unavailable, the canvas is opaque. On 2026-09-24 the maintainer
checked readability and frame-time behavior over Steam and a game on the Claw; that evidence does
not establish battery-saver or physical-touch behavior on other machines.

The fixed header contains status and utility controls. Quick access, Steam, Device, Tools and Power
each retain their controls and selected section. A section rail occupies one third of the workspace
and its controls two thirds, with independent scrolling and a 980 × 640 DIP floor. The bottom rail
holds open applications and tray icons. Device and GPU sections follow the descriptors that are
actually available; Windows power, performance and profiles remain usable without a device plugin.

Quick access holds pinned actions, complete capability sections and plugin widgets. A pin names a
stable action or section and uses its existing renderer and command handler. Value publications
update retained controls, preserving an editor's draft and the controller's focus. Device, GPU and
common-plugin groups fold independently; their expansion survives overlay reopen within the resident
session. An unavailable pinned group stays removable.

### Focus and navigation

The sheet takes focus deliberately so the game stops receiving UI input. The Steam Input lease and
the managed-controller capture remain owned while its temporary surfaces are open. When the sheet
closes in Game Mode, `OverlayController` restores the previous foreground window unless an action
deliberately selected another application. The 150 ms deferred close absorbs touch-promoted mouse
messages, including a close followed immediately by a re-show.

LB/RB and LT/RT switch destinations with wrap. Right from a selected rail row enters its controls.
B, Escape and the header Back button return from controls to the rail, from the rail to Quick
access, and from home dismiss the sheet. A deeper editor pops one level and restores its invoker.
`OverlayNavigation` owns the routes and `OverlayWindow.SubViews` declares each host, parent and
teardown.

### One window for temporary controls

Audio, radio, eject, brightness, text entry and the power menu are controls inside the same window.
`OverlayWindow.Surfaces.cs` owns their lifetime; one `GamepadNavigation` confines input to the
active surface. A transparent shield blocks pointer input to the deck underneath. A utility panel
takes no separate native window, navigation owner or input lease. Closing it restores the invoking
control.

Internal text editing uses `KeyboardService.Request` and `KeyboardPanel`. The draft is accepted once
or cancelled without changing the original. Wi-Fi passwords and Bluetooth PINs use the same masked
editor while the underlying radio ceremony stays alive. Function keys and modifiers act on the local
editor and issue no system shortcut. Tools > Keyboard is a different action: it closes the sheet and
asks Steam's native keyboard in Game Mode or the Windows touch keyboard in Desktop Mode. It does not
release the managed physical controller to Steam.

The power menu projects the Power page's existing actions. Restart, shutdown and sign-out keep their
second-press confirmation, and closing the menu clears it. Preview and `--overlay-test` surfaces
dismiss without executing a machine action. No physical power-button hook is installed by this menu.

### Touch, scaling and appearance

The retired exposed strip and global tap-outside observer are gone. The fixed Close control and Back
are the dismissal routes. Edge swipes still observe raw HID digitizer contacts without consuming
another application's input. The synthesized-mouse filter and deferred close remain necessary
because Windows may promote a touch that closed the sheet into a click.

Game Mode's 100% display posture and the overlay's logical scaling are separate. The UI derives its
scale from the saved desktop posture, capped so the workspace remains usable.
`Themes/AccentPalette.cs` updates FluentAvalonia and WSGM tokens together; the accent is opaque and
its foreground is chosen by contrast.

Settings uses persistent pages and the same controller navigation. It configures WSGM's own
behavior; external Windows controls belong to the overlay or Steam. Configuration changes flow
through the session's reload owner, not a private copy held by an individual page.

## Open apps and the tray host

`Overlay/AppSwitcherViewModel.cs` reconciles application chips in place from a worker-thread process
and window snapshot. Y cycles applications and X on a tray icon opens its context menu. Tray icons
share the bottom rail rather than the old header-pill layout.

Game Mode's `Shell/TrayHost.cs` supplies `Shell_TrayWnd` and its `TrayNotifyWnd` child, accepts the
bounded `WM_COPYDATA` tray protocol, and broadcasts `TaskbarCreated` so applications register again.
Its UIPI allowance is necessary for unelevated applications to reach an elevated WSGM. Icon
callbacks are relayed only in the application-defined message range. The host refuses to coexist
with Explorer's taskbar and is destroyed before Explorer recovery starts.

`Shell/SystemStatus.cs` supplies detached status observations. Unknown or absent battery values hide
the battery indicator rather than inventing a percentage. Radio scanning is tied to an attached
radio surface; it does not keep enumerating Bluetooth while the overlay is closed.

## Touch, controller and hardware keys

`Input/SdlGamepads.cs` owns the process-wide SDL3 event pump, so opening Settings does not steal
another surface's hotplug events. `GamepadService` turns samples into button edges, directional
repeat and per-pad chord state. `GamepadNavigation` reconciles keyboard, SDL and managed-controller
navigation while containing duplicate directions.

A visible WSGM surface registers a named UI-capture claim. The managed virtual target is neutral
while captured, and forwarding resumes only after controls used by the UI have been released.
Complete canonical device samples take over navigation when available; SDL remains the fallback.
High-rate controller and motion paths neither allocate nor log per sample.

Explorer handles physical volume buttons on the desktop. Game Mode registers the shell-hook receiver
in `Shell/VolumeButtonService.cs` and deregisters it before Explorer starts, avoiding a double step.
Volume changes still happen when the non-activating OSD is suppressed by a confirmed
exclusive-fullscreen notification; Big Picture and borderless fullscreen alone do not suppress it.

The
[overlay and input guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/overlay-and-input.md)
and [UI guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/ui.md) hold the renderer,
navigation and validation details.

## Radios, audio and Safe Eject

Audio, radios and eject are in-window utility surfaces on the overlay. The Windows mechanisms moved
into `external/windows-device-control`, a managed library, since WSGM is self-contained CoreCLR now
and the 1.x native helper DLLs are gone. Radios are covered further down.

`Shell/AudioManager.cs` owns render and capture endpoint state over the library's `CoreAudio`.
Default switching uses the library's hand-declared `IPolicyConfig`. Push watches drive ordinary
endpoint and volume updates; a ten-second safety poll supplies a fallback, with endpoint enumeration
every sixth safety tick, once a minute. Revision tokens stop an older snapshot from overwriting a
newer user edit. A default-output change reopens the feedback stream because `waveOut` stays tied to
the endpoint it opened against.

Safe Eject (`Shell/RemovableDriveManager.cs`, `Interop/NativeStorage.cs`, cfgmgr32 and kernel32
only) exists because Explorer's "Safely Remove Hardware" does not, and card switchers pull game
libraries. The classification comes from `IOCTL_STORAGE_GET_HOTPLUG_INFO`:

- A hot-pluggable device (USB stick or drive) gets a PnP eject via `CM_Request_Device_EjectW`, aimed
  at the first ancestor with `CM_DEVCAP_REMOVABLE`. For USB storage that is the USB device above the
  USBSTOR disk, since ejecting the disk node itself commonly fails. One row per device, because the
  eject takes every partition.
- Removable media in a non-removable device (a microSD in a built-in reader) gets
  `FSCTL_LOCK_VOLUME`, `FSCTL_DISMOUNT_VOLUME`, then a best-effort eject-media IOCTL, one row per
  volume. The lock is the open-files check. A device-level eject here would disable the reader until
  reboot, which is the whole reason the classification exists.

PnP eject has up to three attempts, 500 ms apart, for transient vetoes, and a persistent veto is
named. WSGM's own card watcher stands down before eject and format so its handles cannot veto the
operation. Discovery uses volume notifications with a three-second settle and a ten-second full
fallback snapshot. Windows' disk and WSGM's own disk are excluded by disk identity before
classification. Unlettered removable media follows a stricter path: revalidate identity, lock and
dismount every same-disk volume, and require a successful media-eject request rather than reporting
a best-effort attempt as success.

## Performance through RTSS

RTSS is an optional external application. Setup can download and install it only when its explicit
integration choice is enabled and no usable registration exists; the running WSGM application uses
the verified installed profile API. The product ships no RTSS SDK, headers or profile DLL. Runtime
controls remain unavailable when discovery cannot establish the installed API boundary.

`Core/RtssDiscovery.cs` accepts exactly one machine-wide RTSS 7.3-or-newer registration whose
publisher, protected Program Files location, `RTSS.exe` identity, required profile-API exports and
running process path all agree. It reads the export table as data rather than loading the DLL, and a
process merely named `RTSS` is never enough. `RtssNativeAdapter` loads only that signed,
architecture-matched `RTSSHooks.dll` by absolute path. My reference is 7.3.7 on the Claw.

One session-owned `Core/PerformanceService.cs` feeds both the sheet and the native Steam QAM. RTSS
is independent of Device Integration, and its absence disables only the performance controls.

`RunningApplicationMonitor` is the only detector. A Steam AppID wins when exactly one game is
running; more than one is ambiguous and uses global policy. A bare foreground name is never enough,
because `WindowsTerminal.exe` once became HITMAN 3's frame-limit target for an entire run. Two
proofs pair a process with an AppID: it runs inside Steam's `strInstallFolder`, or RTSS lists it as
rendering in `RTSSSharedMemoryV2`, matched on process id. The second exists because Skyrim SE
through Mod Organizer reports an empty install folder. Per-application profiles are written only on
opt-in or when RTSS already has one, because writing on every transition sprayed profiles onto every
executable that took focus.

`PerformanceService` polls every five seconds and compares available RTSS readback with the user's
desired frame limit and overlay level. When they differ, its watchdog queues the effective desired
values again, following HC's RTSS watchdog rule. A control with no desired value or no readback is
left alone. There is no current two-disagreement cutoff; each later observed drift can trigger
another repair. Commands and target transitions publish what was written, while polling supplies
independent drift and availability evidence. Outcomes retain their origin (`overlay`, `native-qam`,
`drift-repair`).

The frame limit uses `Core/FrameLimitPairing.cs`: a continuous range starting at 30 FPS and ending
at the highest rate available under the selected strategy. Native-modes strategy uses the panel's
advertised set; the other strategies use driver-accepted rates. The current method has no fixed 280
FPS ceiling. Pairing chooses a refresh mode for the cap, rather than restricting the cap to a
handful of cadence stops. The overlay and QAM share these bookends.

The OSD control offers Steam's five notches. Levels 1 to 3 are fixed presets in `Core/RtssOsd.cs`, 4
is the custom layout from Settings > Integration, and 0 renders nothing. Text goes into one claimed
RTSS OSD slot, with offsets checked against RTSS 2.21 on the Claw. Every nonzero apply sets
`EnableOSD=1`, and level 0 never writes `EnableOSD=0`, because a build that did turned off every
overlay on the device.

`Core/AutoTdp.cs` is a pure controller; `Shell/AutoTdpService.cs` admits it, serializes paired power
writes, handles a manual pause and retains the original limits for restore. Fresh RTSS window
identities prevent judging the same frames twice. Sustained misses raise power, comfortable delivery
permits a downward probe, and a rejected probe returns to the preceding limit. Settling separates
writes from evidence. A present hiatus or loading stall enters Quarantine rather than automatically
earning more power; GPU and CPU load have specific supporting roles, while frame delivery decides
whether a limit works.

There is no learned floor and no cross-session learned limit. The previous floor controller was
replaced after the Claw traces of 2026-09-26 and the Cult of the Lamb trials on 2026-09-27. Probe
backoff is bounded to the current operating point. Control requires a verified active RTSS cap, and
an uncertain device write is not repeated blindly. The
[AutoTDP guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/autotdp-controller.md)
records the exact thresholds, states, step sizing, trace schema and those historical trials.

## Global and per-game profiles

`Shell/ProfileService.cs` owns one `ProfileSnapshot` for the application chosen by
`RunningApplicationCoordinator`. A game's profile starts empty. Each value resolves independently
from the enabled game profile, then Global, then no desired value; opting in never copies Global
into the game. No desired value means the owner leaves external state alone. The same snapshot
drives RTSS, manual power, CPU boost, VRR, presets, fan profiles, controller target and device or
graphics capabilities.

`ProfileFanOut` applies a snapshot to RTSS, the device, graphics publishers, then power and refresh.
A new application cancels an older pass. Changes use fresh configuration transactions, so a stale UI
cannot silently redirect an edit for a deleted game profile into Global. Use global removes one
override; disabling a game profile keeps its values for the next opt-in.

Device and GPU descriptors also name their profile scope. `Switched` values follow the active layer.
`GlobalOnly` values always write Global. `NativePerApplication` values are stored per game and
synchronized into the graphics driver's own application profiles, with their declared application
timing shown to the user. The complete desired application set lets a plugin remove values it
previously owned when a game is disabled or removed.
[Profiles](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/profiles.md) records the
settings, identities, precedence, restore rules and both UI markers.

## Display

`AppConfig.GameModeLaunch` has two kinds, not the four modes of 1.x. Default is the scaling posture
in `Core/DisplayScale.cs`: capture every display's scaling, drop to 100% so DPI-unaware games render
1:1, restore on the way back. Off, DPI-only and automatic all collapse into it, because Off left
desktop scaling inside Big Picture and automatic capture could learn an exclusive-fullscreen game's
temporary mode as the saved preference.

Custom applies a saved `DisplayLayout` (displays on, primary, position, resolution, refresh,
scaling, advanced colour), captured with Snapshot from a desktop you already arranged. Layouts are
keyed by `DisplayTargetIdentity` (device-interface path with EDID fallback), so they survive GDI
renumbering and hotplug. `WindowsDeviceControl.DisplayLayouts` validates and captures the preceding
arrangement, then applies once. Windows accepting the write is the result; the library does not read
it back or prove that the picture is visible. A refused topology application gets one rollback
attempt, with failures reported. Scaling and advanced-color refusals after an accepted topology are
warnings, and an already-active topology can still need those per-display writes.

`GameModeLaunch.KnownDisplays` remembers every display WSGM has ever seen, which is what lets a TV
behind an HDMI switch be configured while unplugged: my reference desktop's TV exposes no EDID until
the switch selects the PC. Choosing a primary normalizes the arrangement so it sits at 0,0. Layouts
migrated from the retired per-monitor profiles keep their values but have no resolvable identity, so
Settings marks them as needing confirmation and entry refuses them. HDR uses DisplayConfig
advanced-colour packets against the path target, and a persisted flag is neither shown nor applied
when the target reports no support. The layout a running session owes the desktop lives in
`AppConfig.GameModeLaunchRecovery`, separate from the scaling snapshot.

What a panel advertises is not what a driver accepts. On the Claw, `EnumDisplaySettings` reports
30/48/60/75/100/120 Hz and `CDS_TEST` accepts all six, but the EDID advertises only 60 and 120; the
rest are synthesized inside the panel's adaptive-sync range. Applying 48 Hz moved DWM's refresh to
47.997 while Windows Settings kept showing 120, because the change is made without
`CDS_UPDATEREGISTRY`. The mode is transient rather than saved to the registry, but process exit does
not automatically undo it. `RefreshRatePairingService` keeps each target's original mode in memory
and must explicitly restore it successfully; a crash can lose that obligation.
`Core/RefreshRatePairingService.cs` prefers the lowest mode at least twice the cap under frame
doubling, the lowest exact multiple otherwise, falling back to the lowest eligible rate at or above
the cap when no exact cadence exists. Cap-only is the default wherever variable refresh covers the
range, since a mode change can hitch an exclusive-fullscreen title.

Intel variable refresh goes over IGCL through the independent `wsgm.gpu.intel` common plugin,
available with Device Integration off. Four facts that cost me real time: enumerations are two-call;
the panel is chosen by which output answers (twelve enumerate, one is real); IGCL's `bool` is one
byte; and every struct passes its own size, where a mismatch is indistinguishable from "no variable
refresh". Driver VSync is a presentation mode rather than a toggle: IGCL names the offered modes,
but the value lives in the adapter's `Global_AsyncFlipMode` registry value and needs elevation to
write. The GPU memory share is a registry percentage under the adapter's `GMM` key, default 57,
effective after restart, and it is never journalled because it is your choice.

Tools > Display offers driver-validated resolution and refresh pickers. A dropdown commits on close,
or immediately when its closed selection changes; it has no separate Apply button. The brightness
slider shares the session's brightness service with Steam QAM, with serialized writes. A successful
brightness command publishes the requested percentage immediately as observed; the ordinary
two-second poll can later correct it, and the setter does no confirming readback.

## Power

Windows power schemes live on the sheet's Device > Power page, even with Device Integration off.
`Core/PowerSchemes.cs` reads fresh Windows state and identifies a scheme by GUID. The overlay stages
a selection until Apply; the native row submits its selected GUID. Both reach the session's shared
mutation gate and issue one `SetActive` call. A native failure is reported, while an accepted
selection needs no confirming read and is not later enforced or restored by this picker. CPU boost,
core preference and other active-scheme writers use the same gate so a concurrent scheme change
cannot redirect their writes.

Device power presets and AC/battery assignments appear when the plugin declares them. The Claw
supplies Super Battery, Balanced, Extreme Performance and Full Power, each one a PL1/PL2 pair, a
Windows power mode and an EC scenario. Both UIs derive the current preset from observed values and
show Custom on any mismatch; changing a value inside an applied preset saves the observed profile as
Custom for that source, and per-game overrides change only that game. Nothing is retried. The TDP
selector offers Unified, where the boost row is read-only and the plugin coordinates both limits, or
Advanced with independent edits.

`Core/HybridCores.cs` exposes the Intel P-core/E-core preference beside the energy plan and on
Steam's Performance tab, and both drive one policy. WSGM writes only the thread scheduling policies
Windows names, and never chooses a heterogeneous-policy value, because `powercfg /qh` publishes no
meaning for it.

`Shell/ModernStandbyGuard.cs` (off by default, Settings > System > Power) puts the machine back to
sleep after an unexplained wake. It changes no power settings;
`ModernStandby.WasLastResumeUnattended` is the whole basis, and it refuses on a lit display, on any
input, inside a settle period, or after three attempts. Anything it cannot read leaves the machine
awake. The report under the toggle states whether the machine does S0 idle, how long the last
standby was, and which devices may wake it. It never names what woke it, because Windows exposes no
call that says. I have not measured a drain comparison.

### Keep-awake

Downloads during real Modern Standby sleep are impossible for a Win32 application, because DAM
suspends every desktop process. So the feature is "don't fall asleep", which is SteamOS's
Display-Off Downloads model. `Core/WakeLock.cs` holds a system request; the display still times out,
and Wi-Fi and Steam keep running. Windows limits apply: indefinite on AC, force-terminated about
five minutes after the sleep timeout on battery, and the power button always wins. Checked on the
Claw.

Two independent features use three kernel request owners: manual standby, manual display and
automatic download. `powercfg /requests` attributes them separately. The manual toggle cycles Off,
Standby lock and Standby+Display lock, acquiring before releasing. `Shell/KeepAwakeService.cs` polls
Steam's download overview every 30 seconds. The automatic hold releases after two inactive or
unreachable samples, so an unavailable client does not pin the device awake forever. The separately
published `DownloadActive` value preserves its last good answer while Steam is still alive and a
query is unavailable; confirmed Steam exit clears it. While startup readiness deliberately holds CEF
closed, polling waits instead of inventing an inactive sample.

The row's dot uses WakeWatch's colours: green free, yellow standby-blocked, red display-pinned, grey
unknown. "What's keeping this awake" (`Overlay/WakeLockHoldersView.cs`) lists every requester,
collapsed so thirty Steam requests read as `steam.exe ×30`, and it does not hide WSGM's own. It
reads `NtPowerInformation(GetPowerRequestList)` on ntdll directly because the documented wrapper
rejects the class. It needs elevation, and any structural surprise yields grey, never a false
all-clear.

Four idle-timeout rows cycle presets through the library's policy-value API, never `powercfg /q`,
whose output is localized. The screen-off rows never go below Steam's Big Picture screensaver
timeout (`Shell/DisplayTimeouts.cs`).

### Mute during screen-off downloads

Steam plays a sound for every finished download into a dark room. `Shell/DisplayOffMuteService.cs`
(off by default) mutes when the setting is on, this session's display is off, and Steam is actively
downloading. Screen-off on its own never mutes.

The signal is `RegisterPowerSettingNotification` for `GUID_SESSION_DISPLAY_STATUS`, the one
Microsoft documents for interactive applications. `GUID_CONSOLE_DISPLAY_STATE` is for services and
`GUID_MONITOR_POWER_ON` is legacy. Dimmed is not off. It does fire when the Claw's screen times out
under Modern Standby. Because no user-mode API reports display power, WSGM registers all three
settings plus session unlock, with one asymmetry: only the session setting may report dark, since
console state would mute the wrong session after a fast user switch, while every source may report
the screen coming back. Only state 0 mutes, and every other value restores, including anything
Windows adds later.

Three rules, each one a bug that actually happened. The "we muted this" claim clears only after an
accepted endpoint-specific unmute write, because clearing it first let one transient endpoint
failure strand the mute forever. A failed unmute retries on a 2 second timer that runs only while
the claim is outstanding. And that timer watches `GetLastInputInfo` against a mute-time baseline, so
keyboard, mouse or touch lifts the mute even without the display-on notification. It does not see
gamepads or the power button. Only a mute WSGM applied is undone, the service restores on process
exit, and a hard kill can still leave the device muted, which is why the setting defaults off.

## Memory behavior

WSGM is self-contained CoreCLR on .NET 10. It configures workstation collection, concurrent GC off
and `System.GC.ConserveMemory=9`. The old `Core/MemoryTrim.cs`, forced compacting collection and
working-set trim are not present in the current source. The 1.x NativeAOT working-set number is not
a measurement of this build.

The [performance record](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/perf/README.md)
separates dated measurements from budgets and pending scenarios. Its Claw desktop captures from
2026-09-26 identified sensor polling, Bluetooth enumeration, controller completion and timer costs.
Later changes include event-driven Sensor API delivery with a polling fallback and an
allocation-free VIIPER completion path. The attempted 64 ms idle controller repeat was reverted
after gyro stutter; shipping USB completions remain paced at the controller interval. An old capture
does not measure those later changes. No live performance capture was taken for this documentation
refresh.

---

## The Steam CEF bridge

Steam's UI is Chromium. When `<SteamDir>\.cef-enable-remote-debugging` exists at a cold start, the
client opens a CDP endpoint on `127.0.0.1:8080`, and `Runtime.evaluate` against the right target
lets WSGM call Steam's own client API.

The reusable half lives in `external/steam-ui-toolkit` (SteamUiToolkit, MIT): transport, patch
lifecycle, in-page bridge, ownership primitives and every revived Valve surface. WSGM keeps the data
behind them, the policy about which patches are on when, and its own features: library tabs,
download sorting, glyph delivery. `Shell/SteamUiSessionHost.cs` owns the bridge, patch manager,
modules and runtime.

Two targets, as before. `SharedJSContext` is the headless brain: stores, webpack modules, React,
empty DOM. The visible Big Picture window is where the DOM lives, matched by its creation URL
(`about:blank?` with `createflags` and `minwidth`, without `browserviewpopup` or `openerid`), never
by its localized title.

The port is a trust boundary. The toolkit reads the TCP listener table through `GetExtendedTcpTable`
and refuses port 8080 unless the owner is `steam` or `steamwebhelper`, loopback rows first so a
squatter cannot hide behind Steam's wildcard row. The 1.x `netstat` parser is gone for the reason it
failed: `LISTENING` never matched on a German Windows. The `webSocketDebuggerUrl` must be `ws` or
`wss` on loopback port 8080. The flag file is never deleted, because CSSLoader-Desktop and
Millennium depend on it too.

Values are JSON-encoded into JavaScript, always (`SteamCef.JsString`), because a raw Windows path
loses its backslashes and Steam rejects it as `NotWritableFolder`. Results keep unreachable, Steam
threw, and a value apart (`CefEvalResult.Reachable`), so a renamed API is never diagnosed as a
closed client.

The transport gate is the big 2.0 rule. Two cold boots on the Claw never produced a Big Picture
window, and in both, WSGM had touched CEF seconds before the window existed; the one boot that
succeeded had connected 80 ms after it appeared. A running Steam process and a reachable
`SharedJSContext` are not proof the UI may be touched. So `ShellSession` closes the transport
whenever game mode has no Big Picture window, and in both modes discovery must find exactly one
shaped main window before attaching to anything (`requireMainWindow: true`); a login popup does not
count. Every patch, probe and one-shot evaluator shares that choke point. Before a Big Picture
request the session host retracts everything and closes the transport under a 5 second budget,
because Steam rebuilds its front end against whatever `SteamClient.System.*` says exists. Turning
`Cef.Enabled` off retracts first and closes second, since a closed transport fails even WSGM's own
removal calls.

Patches declare what they own, probe read-only, apply, verify, and get removed when they cannot
verify. An unverified mutation is never left in the client. A Steam restart is detected by the
socket closing and a new browser id advancing every generation. The injected asset
(`Core/SteamUiAssets/NativeQamBootstrap.js`) is compiled by `eng/build-steam-assets.mjs` from the
toolkit's TypeScript fragments. Its SHA-256 lives in `Core/SteamUiAssetCatalog.cs`, is re-hashed at
runtime so a hand edit cannot ship, and travels into the page, because otherwise a new WSGM build
kept running the old script until Steam restarted.

The Steam Client Beta of 2026-09-09 renumbered the whole webpack registry. Four gates that had named
module ids refused on first start, and every Quick Access row refused because the localizer had been
chosen by parameter names the new minifier changed. Nothing names a module id or a minified export
any more: a module is found by a source fingerprint that matches it alone, an export by its shape.
`eng/check-steam-fingerprints.mjs` parses an installed client's bundle without executing it and
reports each fingerprint's match count. The registry is never swept, because a probe that called
every factory once restarted the machine and signed Steam out.

The current readiness decision is
`master && !exitPending && ((!inGameMode && !transitionPending) || bigPictureReady)`
(`SteamUiReadiness`). Leaving Big Picture sets the exit hold before retraction and
`CloseBigPicture`, and keeps it until the desktop return settles. `PrepareSteamUiForDesktopAsync`
gives retraction a two-second budget, then the session closes the window and restores the desktop.
The entry hold has a five-second retraction budget. Neither side reopens transport just because a
headless target exists.

### Attended CEF debugging

Connect a debugger only after the current Steam logs confirm that Steam and Big Picture have fully
finished starting. Inspect the current run's Steam logs, including `logs/cef_log.txt` and
`logs/webhelper_js.txt` as applicable, before opening a CDP session or evaluating anything. A
running process, reachable port, `SharedJSContext` target or newly created window is not enough. If
readiness is ambiguous, do not attach; wait for affirmative startup evidence. No universal
log-marker string is assumed here.

Connecting while Steam was still starting has hung the entire UI and required force-closing Steam.
This is an attended-debugging prerequisite, separate from the application's implemented transport
policy: runtime gating currently uses window and transition state, with its Desktop branch described
above, and does not implement log-based readiness. Once safe to attach, inspect only the
specifically requested known modules; do not sweep webpack factories, instantiate unknown exports or
evaluate arbitrary code as a discovery shortcut.

### The toolkit boundary

WSGM holds one process-long transport and composes a `SteamClient` over it for app details, launch
options, artwork, folders, downloads, collections, library reads, running apps, current-page
identity and startup-movie choice. Reads distinguish an unreachable client from an answered failure.
Writes distinguish work not sent, refused, accepted and an unknown outcome after possible dispatch.
That distinction is why a timeout is not an invitation to retry.

The transport tracks six generations: `Browser`, `Target`, `Session`, `Frame`, `ExecutionContext`
and `Document`. A stale command or publication cannot silently become work against a new page.
Before readiness it turns off pause-on-exceptions and disables the debugger, then enables the
runtime, page and DOM domains it uses. Patch ownership is declared before application; probe, apply,
verify and remove share an operation budget and leave diagnostic evidence.

Bridge schema 1 has separate lanes. Page requests use registered command identities, monotonic
sequencing and current generations; a command's payload is still checked by its backend. The page
permits 32 pending requests, the host 64 in-flight slots, and the request timeout is five seconds.
CDP drops notifications above 1 MiB. Host-to-page state delivery uses chunks of 256 × 1024 UTF-16
characters and no aggregate host-state size cap, reassembling a whole publication before a consumer
sees it. A failed or superseded transfer never becomes a half-state.

`HostSurfaces` follows the CEF master switch. Pages, menu entries, the Extensions tab, native
Settings, themes, sounds and opted-in plugin frontends can remain active while native Quick Access
rows are off. This is separate from a toolkit manifest-only extension package loader; WSGM uses its
own common plugin host and does not use that loader.

The toolkit's
[code map](https://github.com/KillerPixelCrew/steam-ui-toolkit/blob/main/docs/code-map.md),
[reference](https://github.com/KillerPixelCrew/steam-ui-toolkit/blob/main/docs/reference.md) and
[frontend contract](https://github.com/KillerPixelCrew/steam-ui-toolkit/blob/main/docs/plugin-frontends.md)
describe its code from transport through TypeScript gates. WSGM's
[CEF system guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/steam-cef-system.md)
maps those modules to session services.

## Reviving Steam's own Quick Access Menu

Valve's performance, audio, Bluetooth and network surfaces ship in the Windows client and are inert
only because nothing answers behind them. `SystemPerfStore`'s constructor calls
`SteamClient.System.Perf?.RegisterForStateChanges`; the namespace does not exist on Windows, the
optional chaining no-ops, and every control renders null.

Decision D16 allows four responses and forbids one. An absent namespace is supplied (`Perf`,
`Audio`). An absent RPC response is supplied. A stub with no backend has its methods replaced
(`BluetoothManagerService`). A Deck-only store getter is overridden narrowly
(`networkManagementAvailable`, literally `return TS.IS_STEAMOS`). The global platform constant is
never set, because it gives the same Wi-Fi row and changes unrelated client behaviour everywhere.
`force_deck_perf_tab`, Valve's persisted gate override, is never touched either, since it
force-shows rows WSGM cannot back.

Filling a store is not enough. The audio store computes
`m_bAvailable = null != SteamClient.System.Audio` once, in its constructor, before the namespace
existed, so the running store is written directly. Rows behind constants that no data reaches (night
mode is `IN_GAMESCOPE`) become WSGM-owned controls or nothing.

A row calls `request(patchId, command, payload)`; the host authorizes the envelope (schema,
allowlisted command, registered payload limits, monotonic sequences, current generations) and the
handler reads the payload strictly. State flows the other way: every service raises `StateChanged`,
the host coalesces one publication, and the bridge replays the latest state to new subscribers. A
failed or uncertain command is shown without a retry. A perf delta equal to the desired value is
dropped as an echo, which is what ended a 4/0 overlay-level ping-pong.

Without a device coordinator, TDP, AutoTDP, device controls and controller target publish
unavailable and refuse writes with the reason. A control is hidden by omitting its field. When a row
vanishes, look for `state received but rejected by validation`: three frame-limit disappearances had
that as the only evidence, the last because a `Deferred` progress term was missing from the injected
row's vocabulary. A test now reads that vocabulary out of the built asset.

Performance state mirrors Valve's `CMsgSystemPerfState` (`Core/NativeQamPerfProjection.cs`). Valve's
"no game" is pseudo-app 769, not 0, and publishing 0 made the header look up a blank name while a
game was running. The header is driven by Steam's AppID as soon as Steam names a game, not by RTSS
discovery. TDP is two sliders, Sustained (PL1) and Boost (PL2), bound to observed device values and
writing only on a completed edit; Steam's saved TDP setting is never replayed.

Brightness (`Shell/NativeQamBrightnessService.cs`) polls every two seconds and stamps observations
with revisions. A successful setter publishes the requested percentage immediately as observed,
without a command-time readback; a later ordinary observation can replace it. Revision handling
keeps an older poll from undoing a newer accepted user edit. The same service feeds both surfaces.

Rows are mounted through the component host in the toolkit's `components.ts`. It resolves Valve's
primitives by localization token and source shape, wraps `React.useMemo` once, and when the Quick
Access tab array passes through, replaces two panels with wrappers built from Valve's own
`PanelSection`, slider, dropdown and toggle. Nothing enters the DOM and no CSS is injected. No glyph
is used twice, because the panel is navigated by shape before the label is read.

## Steam's Storage and Screensaver pages

Big Picture ships a complete storage UI that never appears on Windows. It hangs off one question,
`StorageDeviceManager.IsServiceAvailable`, asked over the WebUI service transport. Nothing answers,
so the pages stay inert. `SteamStorageSurface` claims `SendMsg` on the transport and answers
`StorageDeviceManager.*` from WSGM's state; every other message passes through untouched.

`Shell/SteamStorageBridge.cs` feeds it and reimplements nothing: eject goes to
`RemovableDriveManager`, format and registration to `SdFormatManager`. The two managers know a card
differently, by disk number versus device instance path, so the bridge joins them through what
Windows reports about mounted volumes. Before that, Steam saw a reader with no volume and offered to
format a card holding a library. `has_steam_library` is read from the card's own marker rather than
Steam's registration, because a blank card showed true on the strength of the previous card's entry.
Library paths travel in `mount_paths`, because Steam's eject looks up the block device whose mounts
contain the folder path.

Steam's page never sends Format. Its Format Drive modal sends Adopt, because on SteamOS adopting a
drive with no filesystem is what erases it. The bridge decides by the disk: no mountable filesystem
means erase and register, behind a switch that defaults off; a filesystem present means register
what is there. Trim is offered whenever a volume is mounted and refused with its reason when the
reader does not pass it. An empty state after the first scan is still published, because "no
removable drives" is a truthful answer and refusing to answer leaves Steam's spinner up. Both eject
surfaces reach `Shell/LibraryPolicy.cs`.

The September 2026 beta brought Big Picture's screensaver to Windows, on its own idle timeout and
holding no power request. WSGM leaves it Steam's and adds two rows, "Turn display off after (on
battery)" and "(plugged in)", to the Screensaver section of Customization through
`SteamScreensaverSurface`. They edit the active scheme's display timeouts through
`Shell/DisplayTimeouts.cs`, the same owner behind the overlay's Power page; nothing caches, and both
read Windows each time. The gate reports Steam's screensaver timeouts, and
`Core/DisplayTimeoutPolicy.cs` bounds each display timeout by the one Steam pairs with it, so the
display cannot go dark before the screensaver starts. A timeout under its bound is raised once, and
a refused write is logged rather than retried. On the beta, the screensaver reported 5 minutes
plugged in and the display timeout was raised from 1 to 5. The report is dropped whenever the patch
does not hold, because the bound once outlived a switch to the Stable client, which has no
screensaver.

## Libraries

Adding a library to the running client is `SteamClient.InstallFolder.AddInstallFolder(path)` in
`SharedJSContext` (through the toolkit's `SteamClient.InstallFolders`), and Steam adopts, persists,
mounts and scans on its own thread. The in-process route through
`CApplicationManager::AddLibraryFolder` destroyed the library list and is abandoned. With Steam
closed, `Core/SteamLibraryVdf.cs` splices `config\libraryfolders.vdf` byte-exactly in Steam's own
dialect.

The identity rule stands: a library is its `contentid`, never its path or letter. Steam keys install
folders by path and never dedupes. Pull a card and its registration stays behind, unmounted, with
its app list and capacity; add the new card at the same path and Steam appends a second entry. That
is what "the new card shows the previous card's games at the right capacity" actually is.
`RefreshFolders()` does not dedupe. A second add at a mounted path is refused with
`NotWritableFolder`, which here means "already registered". A registration stays mounted with zero
capacity when its folder is deleted, so mounted proves nothing. The toolkit keeps a mounted
registration by default, removes stale siblings at that normalized path and reuses the live entry.
An explicit `replaceExisting` request after creating a new library treats even that entry as stale.
Relabelling prefers the mounted entry. WSGM's content-id selection refuses a path shared by several
identities rather than choosing a card by letter. `nFolderIndex` is a stable id, not an array
position, so removals iterate one snapshot in order.

Two rules are new since 1.x. A card is named by its own `libraryfolder.vdf` marker, never by Steam's
config label, which belongs to a path registration and survives a swap onto the next card's id; two
cards flipped names on every swap, and the old two-way `LastSteamLabel` sync is gone. And a drive
letter is a mount point Windows re-points on its own, so a rename resolves the letter to a volume
GUID path once, validates the marker through it, and addresses every write to the volume.
`AddInstallFolder` is the one call that needs a letter path, and its marker re-read sits immediately
before it. An unmounted library cannot be renamed.

`Shell/LibraryPolicy.cs` owns every transition, because a media-level eject remounts the card within
seconds and the monitor used to put back the registration the user had just ejected. An eject is now
an intent recorded against the volume and its identity, cleared only by the media leaving, a
different card in the slot, or an explicit adopt.

Formatting (`Shell/SdFormatManager.cs`) is three destructive stages: clean and create the partition;
wait for the volume to appear, then format with up to three reverified attempts; assign a letter
only when one is still needed. They are separate because `format` straight after `create partition`
fails with "no volume selected" whenever the volume manager is slower than diskpart. A 512 GB card
lost that race every time while a 256 GB card in the same reader won it. Before every destructive
step the disk is reopened and its identity compared. The script is written under a GUID name, raised
to high integrity, and consumed by an elevated diskpart. The card's existing registration is removed
by contentid first, a fresh contentid goes into marker and config alike, and TRIM follows,
best-effort. The card keeps its drive letter, because emulator front-ends store absolute paths. Any
writable folder or network share can be registered through the same add flow.

## Library tabs

User-defined tabs render inside Steam's tab strip. They are an in-memory tab mechanism, separate
from the Steam collections the Game Library importer can maintain. Collection reads and writes use
the toolkit's `SteamClient.Collections`; the retired `Core/SteamCollections.cs` is not the current
client API.

`Core/SteamLibraryTabs.cs` is the one remaining legacy resident script, outside the patch manager
until an attended migration. It resolves React through the toolkit and registers its `patchTabs`
transform through the shared memo gate. The toolkit owns the dispatcher interception and its
removal; this feature publishes its own tab definitions. The library's tab array is recognized by a
tab with `id === 'AllGames'`, and WSGM's tabs are appended as fake in-memory collections that
Steam's own grid renders. Nothing is persisted in Steam. WSGM supplies only `window.__wsgm.tabs`,
`tabOrder` and `hiddenTabs`; hiding is omission, and a hidden native tab reappears untouched.

Membership is computed by WSGM: each filter tree in `Core/LibraryFilter.cs` compiles to a pure
JavaScript predicate over `appStore`. User regexes pass a gate first: at most 64 characters, no `(?`
groups or backreferences, no nested quantifiers, then a 25 ms timeout probe across several alphabets
plus one built from the pattern's own literals, because `([0-9]+)+x` passes an all-`a` probe
instantly and would hang V8 on a real title.

The audit removed the old walk of the require cache, which could poison exports for the session; the
script now matches source without executing anything. The accepted fragility is the dispatcher slot
name and the `Library_FilteredByHeader` marker. Kill switch is `window.__wsgm.disableTabs()`, and a
Steam restart also recovers. The boot sync waits for the Big Picture window plus
`webpackChunksteamui`, `collectionStore` and `appStore`.

## Memory cards

A card is its contentid. `Shell/LibraryTabManager.cs` scans external volumes for
`<X>:\SteamLibrary\libraryfolder.vdf` and reconciles a tracked-card list in `config.json`. Games are
remembered while the card is ejected, so its tab survives unplugging. Fixed and Removable drives
both count, classified by hotplug info, and the physical disk is opened with query access only,
because `GENERIC_READ` needs elevation.

Rename sync is one-way now: the marker is written first, and only when the medium reads back the new
name do the cache, Steam's label and the volume label follow.

The badge is a toolkit surface, `SteamLibraryBadgeSurface`, fed by `Shell/LibraryBadges.cs`. The
beta broke the old in-page script, which anchored under a game page's hero art by pixel measurement.
The beta's tile is one exported `React.memo`, so the toolkit claims its `type` and finds Valve's
Steam Input badge in the rendered tree by identity; the badge sits immediately left of it and shows
exactly when Valve shows that row. It is tile-relative, so Big Art Mode (`library_home_big_art`)
changes nothing and is only logged. The text is the library name alone; green means installed and
grey not, which is what a disconnected card amounts to. A game on no listed card is `Internal` while
installed, and one installed nowhere gets no badge.

The game page names its library too, as a stat after Last Played and Play Time. The play bar is mobx
observer classes whose instances pin a non-writable `render`, so no claim reaches the row; the stat
is a transform on the toolkit's shared JSX-runtime claim. Offline checks pass on Stable and the
beta, and I confirmed the page on Stable.

Home's carousel lists the attached libraries (`SteamHomeCarouselSurface`, fed by
`Shell/HomeCarousel.cs`). Steam builds one array of app ids from four collections, capped at 20, and
hands it to the carousel and its background; the gate replaces that array, so Steam's own components
draw the result. Games on a pulled card leave, uninstalled games are greyed when you want them, and
when nothing qualifies Steam's own list stands in. Home passes `overscan: games.length`, which
mounts every tile, harmless at 20 and a flood at a whole library, so the gate resets it to the
default of 3.

`Shell/CardAcfWatcher.cs` watches each card's `steamapps` for `appmanifest_*.acf` name events only:
an install creates the file, an uninstall deletes it, and a download merely rewrites contents. Its
directory handles would veto WSGM's own Safe Eject (`FSCTL_LOCK_VOLUME` needs the volume otherwise
unopened), so eject suspends it.

`Shell/CardVolumeMonitor.cs` reconciles Steam's registrations on `GUID_DEVINTERFACE_VOLUME`
notifications, which reach a message-only window where the broadcast `DBT_DEVTYP_VOLUME` never
would. The notification arrives before the volume is lettered, so it settles 3 seconds and rescans.
It considers Removable volumes only, purges only paths it saw as card libraries while mounted, and
re-reads the marker immediately before acting because a pass can be seconds old. It runs in both
modes now, after Big Picture on the desktop kept showing a pulled card's library. It detects
immediately while the live add waits for the window. It reports; `LibraryPolicy` decides.

## Header Wi-Fi indicator

Big Picture's header Wi-Fi icon is empty on Windows because Steam's backend sends device reports
with an empty `wireless.aps` list, so `SystemNetworkStore` never sees a connected access point.
WSGM's network gate merges the connected network from `WindowsRadio.GetWifiStatus` into the store
through its own `SetDeviceInfo` ingestion. Wrapping `OnNetworkDevicesChanged` does not work, because
the backend holds the callback it bound at init. The synthetic entry gets a no-op `MarkAsNotPresent`
so periodic reports do not clear it, and removal deletes it and calls `ForceRefresh`. The indicator
follows `Cef.WifiIndicator` in both modes, since game-mode-only left the header empty next to
Explorer until Steam's network page started a scan. Any access point seen in a live probe may be
WSGM's own.

## Artwork

`Core/Artwork/` is shared by Tools > Steam Artwork Changer, the native Steam artwork page and the
Library Importer. `ArtworkSearch` asks every ready provider concurrently and merges candidates in
declaration order. Provider gates own pacing and quota responses; a provider that is unavailable
says why. SteamGridDB title identity and Screenscraper credentials are WSGM policy, not toolkit
state. Shortcuts are matched by their names or a saved provider link because a generated Steam
shortcut id is not a store title.

`SteamArtwork` downloads through the selected provider, recognizes PNG, JPEG, WEBP or ICO from the
bytes, and applies each slot serially through `SteamClient.Apps`. Portrait, wide, hero and logo use
Steam's live custom-artwork operations. Icons are supported too: ordinary games use the app icon
operation and shortcuts use the shortcut icon route. The old statement that icons are refused is no
longer true. Clearing and replacement retain the toolkit's ordering and typed outcomes. Local files
under `userdata/<account>/config/grid` supply the current preview, not a second writer of Steam's
shortcut database.

### Importing other launchers' games

`Shell/GameLibraryService.cs` presents one review plan to the native `/wsgm/library-import` page and
the overlay's Tools > Library Importer. Sources discover Xbox packages, Epic, GOG, Ubisoft,
Battle.net, itch, Amazon, Prism Launcher, ATLauncher and explicitly configured shortcut folders. A
title's identity is its source plus source key, never its label. Each source reports failure
separately so an unreadable launcher database cannot look like every game was uninstalled.

The pipeline is discover, plan, select routes and artwork, then explicitly Save to Steam. Choices
and records retain what WSGM created, what the user excluded, a fixed artwork match and the previous
shortcut identity. A second run reconciles those records with Steam's live shortcuts. Disabling a
source removes it from the next scan and never offers its earlier titles for removal. Optional
source collections use Steam's collection API. Additions, removals, possible duplicates and
user-deleted shortcuts retain distinct review states rather than being bulk-selected together.

Artwork candidates are gathered without writing. The user can edit one title or a grid of titles and
artwork slots, and an imported title's artwork can change without rewriting its shortcut. The
[Game Library guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/game-library.md) maps
discovery, identities, planning, choices, source evidence, apply outcomes and recovery to their
code.

### Keeping packaged and launcher-started games alive

`src/WSGM.PackagedLaunch` is separate from the small de-elevation/input-lease wrapper. Steam starts
it for imported Xbox, UWP and MSIX games, then Windows activates the actual game outside Steam's
original tree. The wrapper supervises that lifetime so Steam's running state persists. Runtime
classification is based on the activated process and current package evidence, not a stale
command-line assertion.

Controller-only never injects. It uses an ordinary per-game profile to select Xbox 360 while Steam
reports that shortcut running. The Steam-overlay route is experimental: packaged Win32/GDK sets up
Steam in `gamelaunchhelper.exe` and uses Steam's own child handoff; native UWP uses the object
broker and input bridge with foreground correction. Unknown full-trust runtimes have no validated
injecting route. Multiplayer overlay mode requires the explicit acknowledgement carried by the
shortcut, and compatibility with anti-cheat is unverified.

`--follow` supervises games started through other launchers without injecting. It identifies a
process by a validated install-directory boundary or, for Minecraft, a Java command line naming the
instance directory, contains only the recognized game in a kill-on-close job, and tolerates a short
bootstrap handoff. The launcher program itself stays out of that game lifetime. A package-lifetime
exemption is journalled before use; startup and uninstall recovery retain any unsettled obligation
rather than deleting its only record. The
[packaged-game launcher guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/packaged-game-launcher.md)
carries route-specific mechanisms, budgets, command syntax and dated title evidence.

## Applying per-game launch fixes

`Core/SteamLaunchConfig.cs` writes the de-elevation and Input Block wrappers into the running
client. A real title takes `SetAppLaunchOptions`. A non-Steam shortcut ignores an exe-replacement
option, so its wrapper goes into the Target with `SetShortcutExe` and the real program into
`SetShortcutLaunchOptions`. With `Cef.Enabled` off, every button falls back to the clipboard.

Four facts hold. Steam stores values verbatim, so WSGM supplies the quotes and never uses
`JSON.stringify(path)`, which doubles backslashes. The change is live and durable within a second,
written by Steam; `shortcuts.vdf` and `localconfig.vdf` are never hand-edited. Reading back is
`RegisterForAppDetails`, a subscription with a 3 second timeout and unregister on both paths.
`StartDir` is never written.

Existing launch options are composed, not replaced, so `%command%` keeps expanding. A user prefix
ahead of it is preserved byte for byte and only logged. A shortcut's original values are snapshotted
into `LaunchWrappers` before the write, unwrapping an already-wrapped command so WSGM's own wrapper
is never recorded as the original.

## Download-queue sorting

Name, Size and Type buttons in the "Up Next" header reorder the queue through `SetQueueIndex`
(`Core/SteamDownloadSort.cs`). The buttons are built from Steam's `Focusable`, because a plain DOM
injection is invisible to the gamepad focus tree. The lookup is tight: a plain function under 1500
characters destructuring the quoted `"flow-children"` key with `onActivate:`, `focusClassName` and
`focusWithinClassName`. A looser match once rendered a text area into the header.

The sorter no longer wraps `jsx`/`jsxs` itself. The library stat on the game page needs the same
runtime, and two wrappers hand each other's originals back on removal, so the toolkit owns one claim
and the sorter registers its header transform through the bridge's `elements` gate. It therefore
needs the bridge and keeps it up on its own. The resident went to version 3 and unwinds a version 2
wrapper if it finds one.

Size means bytes left to download. A restarted client reports zero total for unplanned apps, which
is unknown rather than smallest, so those are parked at the end in both directions. The scope is the
entire pending list renumbered from zero, which empties "Scheduled" by design and resumes a paused
queue, the same as dragging to the top does. One `SetQueueIndex` per item at 120 ms. It follows
`Cef.DownloadQueueSort` in both modes.

## Coexistence and what the beta brought

Steam's CEF allows concurrent CDP clients, and CSSLoader-Desktop only appends and removes `<style>`
nodes in `document.head`. WSGM's resident scripts live under `window.__wsgm`, its glyph stylesheet
is one `<style class="wsgm-glyph-style">` removed by that class only, nothing named
`css-loader-style` is ever touched, and the flag and port are never disabled. Glyph replacement
copies CSSLoader's Handheld Controller Glyphs theme: `content:` rules on Valve's glyph images, with
the plugin supplying artwork and WSGM the selectors. The probe reads the parsed stylesheets rather
than the DOM, because the glyph nodes only exist while a controller screen is open.

The beta also brought per-source idle settings, which are not revived because dim and sleep there
are SteamOS backends, and Big Art Mode, which is read and logged with nothing to revive.

---

## Themes, videos and Steam sounds

These features have session-owned services with two renderers where offered: native Steam pages and
the overlay. Their content libraries and preferences remain WSGM-owned; enabling an unrelated device
package is not a prerequisite.

`Core/Themes/` reads CSSLoader-compatible manifests, dependencies, patches, components, profiles and
class translations. `Shell/ThemeService.cs` publishes the ordered cascade through
`SteamThemeStyleSurface`, whose gate keeps owned style nodes in matching Steam popup documents as
windows appear. Theme state stays in CSSLoader's `config_USER.json`; WSGM owns the library path and
its `themes_custom` link. An update stages the folder and retains a recovery journal until promotion
settles. Removing WSGM's link never removes another tool's folder. Tools > CSS Loader and
`/wsgm/themes` share commands with separate browse contexts. Compatibility still depends on a
current class-translation table.

`Core/Animations/` keeps downloaded and imported WebM movies apart from the selected choice.
`AnimationService` writes the startup override Steam reads under `config/uioverrides`; a marker
identifies WSGM's exact copy, and a preexisting movie is set aside and restored. Steam's own
selected startup movie can override that file, so its choice is recorded before being temporarily
cleared and restored only if the user has not changed it since. A new choice made while Steam runs
may need the next Steam start. Tools > Video Switcher and `/wsgm/animations` expose the same
library, selection and shuffle. Suspend movies are not driven by WSGM's Windows suspend path.

`Core/Sounds/SoundPackLibrary.cs` reads Audio Loader-compatible packs and discovers exact current
Steam sound resources. `SoundPackService` owns install, choice, preview and publication. Preview
uses `WindowsDeviceControl.AudioFilePreview` and stops when the user leaves the page.
`SteamSoundOverrideSurface` claims only the Gamepad audio manager's `PlayAudioURLWithRepeats`
member, decodes candidates before using them, and restores the original property on removal. It
changes no Steam audio files and leaves voice and chat managers alone. Missing assets and failed
variants leave the stock event available; restoring defaults publishes an empty map.

Sound packs accept manifest versions through 3. The archive expansion limit is 64 MiB; the old
per-pack sound count or aggregate transfer caps are not present. Steam receives state in parts and
gets a complete replacement map. The read-only client inspection of 2026-10-06 established 42 sound
resources and the playback shape, not live audio acceptance. The
[sound guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/steam-sounds.md) lists the
attended Stable/Beta, reload, restart, removal and controller-navigation checks that remain. Themes
and movies are detailed in the
[CEF system guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/steam-cef-system.md).

## Device integration

A device plugin supplies the machine-specific power, fans, charge, lighting, controller, motion and
OEM-button protocols. WSGM supplies session policy and renders semantic capability descriptors.
Device Integration off means no device lifecycle, controller target, device writes or AutoTDP; the
shell, overlay, libraries, RTSS and independent GPU packages keep working.

### One package and one runtime owner

Device and common packages are `.wsgmpkg` files directly under `%ProgramFiles%/WSGM/Plugins`.
Metadata-only discovery selects the highest version of each id and reports other versions as
superseded without deleting them. One valid device id can start; several device ids leave Device
Integration passive and explain the ambiguity while WSGM itself starts normally. The archive carries
managed code and must match the application release and SDK contract. Loaded files stay open
read-only while their code may run, so replacement applies after WSGM closes. There is no
package-slot lock. Detection is read-only and matching a supported machine is the plugin's
responsibility.

`DeviceCoordinator` directly owns `DevicePluginRuntime`. The common `PluginHost` refuses the device
category; there is no `DevicePluginCompatibilityAdapter`. The coordinator holds the machine-owner
reservation, serializes lifecycle and command admission, and loads the package into a collectible,
host-first `AssemblyLoadContext`. That isolates dependencies, not crashes or authority. The SDK and
WinRT runtime come from the host; a second process-wide CsWinRT wrapper registration once broke
radio queries on the Claw.

Device SDK API 12 names lifecycle, service descriptors, capabilities and states, commands,
controller frames, motion, haptics, recovery and profile scope. A cycle generation changes across
resume/restart, so old publications and commands are rejected. The source and
[SDK reference](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Device.Sdk/docs/reference.md)
define each public member. The
[runtime guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/device-plugin-system.md)
maps admission, dependencies, publications, commands and stop ordering.

### Writes, observed state and recovery

A write accepted by the device can return `AppliedUnverified` and publish the written value as
`Observed`. Missing or mismatched readback does not revoke the control, roll back that accepted
write or turn it into a failure. Matching independent evidence upgrades it to `AppliedVerified`.
`TimedOut` and `Indeterminate` mean uncertain execution and block a blind repeat of that same
desired value. A new user action, a distinct desired value or qualifying fresh evidence follows the
owner's admission rules.

Profiles select device capabilities by machine identity. Descriptors define bounds, grouping,
pairing and profile scope; the host revalidates a command against the current descriptor. Fan and
color editors stage drafts, and applying resolves the current declaration rather than trusting an
old form. Temporary hardware state belongs to the plugin's recovery journal. Persistent user choices
such as charge limits and lighting are not automatically undone as if they were temporary session
state.

### Controller management

`ControllerManager` owns the virtual target, WSGM's HidHide delta and UI capture. VIIPER provides
the Steam Deck, Xbox 360 or DualShock 4 target through usbip-win2. The Deck carries rear controls,
stick touch and raw motion counts; target choice resolves through the shared profile owner. WSGM
allowlists itself before acquiring a physical controller so its own HidHide settings cannot conceal
the source from the package or SDL.

Cleanup first closes input admission and asks the package to release the physical controller.
Release is best effort: it stops readers and restores what it can, with failures reported. The host
then removes the virtual target and restores only its own HidHide entries even when plugin cleanup
failed. There is no release-readback gate that could strand the target and cloak. The runtime never
installs the USB driver; setup owns that action because installation re-enumerates USB hubs.

The SDK supplies shared sampling, reconnect, motion conversion and haptic mechanisms. The current
Claw and Ally service sets acquire motion for their device cycle and stop it for suspend/stop; there
is no host motion-demand API. Raw frames and telemetry remain allocation-free and do not log per
sample. A disappeared controller is handled as a reconnectable degraded service, leaving unrelated
hardware services active.

### OEM buttons and Steam surfaces

Packages publish physical controls; `DeviceOemActionRouter` resolves them to the allowed host
actions and saved assignments. Guide and Quick Access use the active virtual target's button press,
with a visible Big Picture shortcut fallback. The keyboard's native Steam invocation targets the
exact observed app window and CEF generation. Opening Steam's keyboard does not grant the physical
controller to Steam. Normal managed-controller forwarding, UI capture and any explicit ownership
transition keep separate owners and cleanup obligations. The
[Steam input guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/steam-input.md) records
the routing and historical handoff findings.

## The MSI Claw family package

`src/WSGM.Device.Msi.Claw` covers five baseboards: Claw A1M (`MS-1T41`), Claw 7 AI+ A2VM
(`MS-1T42`), Claw 8 AI+ A2VM (`MS-1T52`), Claw A8 BZ2EM (`MS-1T8K`) and Claw 8 EX AI+ CG3EM
(`MS-1T91`). Only the Claw 8 AI+ A2VM has the recorded WSGM hardware pass. Detection matches
manufacturer and board; SKU, BIOS, EC and MCU revisions are logged, not used as the old fixed
firmware gate. `ClawModels.cs` holds model-specific power, scenario, lighting, motion and rumble
facts derived from Handheld Companion 1.3.1.6.

Four power presets supply model-specific PL1/PL2 pairs, Windows power mode and EC scenario. On the
reference A2VM they remain Super Battery 8/9 W, Balanced 17/18 W, Extreme Performance 30/31 W and
Full Power 37/37 W. The scenario is set before the watt pair. PL1 then PL2 are written in HC's
order, 200 ms apart; AutoTDP supplies one target for both. A successful write is trusted, with
readback only upgrading verification. The package restores captured temporary scenario and watts on
stop and retains failed recovery work. Its observation watchdog follows HC when the EC later reports
different limits; that is separate from retrying an uncertain command.

The measured fixed-offset DirectInput report applies only to the reference board. Other models use
their HID descriptor. A missing or disconnected pad becomes Degraded and reconnects when it returns;
its mode and paddle setup run once for that arrival. A setup failure waits for an explicit
controller-management reset instead of writing in a loop.

Motion uses the SDK's Sensor API stream for the declared sensors and one model-specific axis
conversion. Event delivery is preferred, with polling only where the event sink cannot be
registered. `MotionSampleBuilder` retains the measured zero-rate offset across stream restart. Two
historical eight-minute stationary captures on the reference unit measured +0.75, −0.37 and −0.14
degrees/second in sensor space; subtracting that bias avoids drift without imposing a dead zone.
Event-delivery acceptance remains distinct from that older bias measurement.

Graphics controls no longer live in this device package. Intel's variable refresh, Endurance Gaming,
VSync and shared-memory controls belong to the independent Intel GPU plugin. The
[Claw README](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Device.Msi.Claw/README.md)
is the model, protocol and hardware-evidence reference.

## The ASUS ROG Ally family and scaffold

`src/WSGM.Device.Asus.RogAlly` defines the ROG Ally, Ally X, Xbox Ally and Xbox Ally X from HC
1.3.1.6 with HHD cross-checks. It supplies ASUS power modes and limits, fan curves, charge, Aura
lighting, XInput controller acquisition, OEM buttons, haptics and motion. Per-model tables hold the
differences. It is a curated bundled package marked blind: tester observations and upstream protocol
evidence do not constitute a completed WSGM hardware pass. Its
[README](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Device.Asus.RogAlly/README.md)
and `PROVENANCE.md` separate those sources from untested behavior.

`src/WSGM.Device.HandheldCompanion` is a scaffold, not a generic runtime that imports arbitrary
Handheld Companion devices. The
[authoring guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/device-plugin-authoring.md)
explains how a supported package is implemented, validated, packed and installed. Device packages
link the MIT SDK rather than the GPL application, so outside authors can reuse the contract.

## Device Lab

`src/WSGM.DeviceLab` supplies the MIT `wsgm-device` GUI and CLI for device authors and attended
validation. Its tester wizard writes a `.wsgmlab` report that can be inspected offline; the
read-only discovery and report paths are distinct from an explicitly attended hardware action.
Package validation and deterministic packing use the same SDK package layout as WSGM, so a package
that passes a different invented format never reaches runtime.

Inventory, captures and comparison establish what a device actually reports. A source-derived device
definition or a successful fake-transport test remains separate from a hardware pass. A returned
report should be folded into the model data and provenance, not used to ask an ordinary remote user
to run ad hoc probes. The
[Device Lab README](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.DeviceLab/README.md)
is the current command, report and attended-operation reference; the
[authoring guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/device-plugin-authoring.md)
connects it to implementation and packaging.

## Common plugins

`src/WSGM.Plugin.Sdk` is the MIT common-plugin contract, currently API 4. `IPlugin` receives a
host-owned instance and generation, Desktop/Game and suspend/resume transitions, then stop and
disposal. The host catalog validates package metadata before loading. Enabled instances are explicit
configuration, and dependency planning rejects missing, incompatible, duplicate or cyclic
dependencies. Categories are stable strings with host-owned multiplicity; the device category is
reserved for its separate runtime.

State and configuration stay separate. `PublishState` supplies effective observations for the
current generation and sequence; it cannot write preferences. Configuration edits carry the revision
the form read. Actions have an operation identity, origin and deadline and report dispatch, refusal,
uncertainty or independently verified application. No generic host retry turns an uncertain action
into a second execution.

Declarative contributions let the host render forms, actions, settings, widgets, Steam extension
sections, menus and pages. Capability plugins implement the typed device-style contract while
remaining common packages. `GpuCoordinator` owns graphics capability publishers, so multiple vendors
and adapters can coexist and run with Device Integration off.

### Graphics packages

[Intel](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.IntelGpu/README.md),
[NVIDIA](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.NvidiaGpu/README.md)
and [AMD](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.AmdGpu/README.md) have
separate packages and native adapters. Intel uses IGCL and the documented adapter-specific registry
paths where IGCL does not expose a feature; NVIDIA uses NVAPI including native DRS application
profiles; AMD uses ADLX. Discovery admits the controls and application timing each API actually
supports. Hardware, adapter and display identity belong to each publication rather than a single
assumed GPU.

WSGM stores their values beside device profile values under distinct publisher keys. Global-only
settings, switched settings and native per-application settings keep their different ownership
rules. The row shows when a value takes effect. The package readmes and provenance files state the
actual driver and hardware acceptance; simply compiling one of these integrations does not verify
its setters.

### Unrestricted Steam CEF frontends

A common package can declare `steamCef: true` with package-local JavaScript/CSS `frontendModules`.
This is unrestricted in-process Steam code, not the bounded declarative UI model and not a sandbox.
The package, initial trust warning, enabled instance and that instance's saved CEF opt-in must all
permit it before it runs. A signature establishes origin and integrity, not review.

The frontend receives `api` and returns a teardown callback, synchronously or asynchronously.
Toolkit adapters register pages, menu entries, Quick Access tabs and rows, library/game-page
additions, styles and arbitrary owned patches. `IPluginSteamFrontend` optionally handles JSON
backend calls and state subscriptions. Generation and replay checks protect transport correctness,
not authority.

A load, readiness, render, callback, asynchronous, backend or verification failure disables the
complete owning instance, retracts its sibling modules and records the reason. Unrelated packages
and WSGM surfaces remain. An explicit reload clears the persisted failure; an ordinary stale
Settings save cannot erase it. `steam-ui-plugin://` source identities and render boundaries
attribute failures. A renderer loop or crash cannot be caught this way. Exit the existing WSGM
resident first, then `WSGM.exe --shell --desktop-resident --cef-plugins-off` starts a recovery
session without package frontends. A second process does not change the running owner's startup
flags. Restart a stuck Steam renderer while that recovery mode is active.

The [plugin guide](https://github.com/KillerPixelCrew/WSGM/blob/master/docs/plugin-system.md),
[SDK reference](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.Sdk/docs/reference.md)
and
[SteamCefPlugin example](https://github.com/KillerPixelCrew/WSGM/tree/master/examples/SteamCefPlugin)
contain packaging, lifecycle, trust, contribution and cleanup contracts.

## The IR plugin and XIAO IR Mate firmware

`src/WSGM.Plugin.Ir` is an independent `wsgm.infrared` common plugin for the Seeed XIAO IR Mate. It
owns endpoint identity, learned signals, commands and scenes, the USB/network transport and
firmware. It uses the common lifecycle and Device SDK text validation, and can run beside a device
package.

Current source requires firmware 0.5.0 and protocol 2. Each bounded UTF-8 JSON frame carries `v: 2`,
request `id` and operation; only a matching response completes it. USB runs at 115200; paired LAN
communication uses plain TCP on port 7521. Built-in catalogs are read in ordered chunks and
published only after the complete response validates. Protocol-1 endpoints are refused before setup
or emission.

Wi-Fi pairing and web-credential changes require USB. The host creates a pairing token, stores
credentials on the endpoint and keeps only its token, hostname and last address in the private
endpoint state. The network token is unencrypted on the LAN. Loading, connecting, identifying or
changing session mode never emits IR. Missing identity or unsupported arguments are refusals; a
transport failure after an emitting request may have been sent is `Unconfirmed`, and is never
retried.

A learned signal contains mark/space timings and explicit carrier evidence; this hardware path
assumes 38 kHz rather than claiming to measure it. Commands and scenes are saved by stable identity
in `library.json`, and invalid state is preserved for repair. `Dispatched` proves that the endpoint
acknowledged transmission, not that the appliance changed state. Session automation sends the same
named actions at configured entry, leave, desktop-start and wake boundaries.

The hardware trial on 2026-09-11 used firmware 0.2.0 and protocol 1. It paired over USB, refused an
unpaired LAN client, learned a 71-timing NEC HDMI-switch command and replayed it twice successfully.
That remains evidence for those operations on that firmware; it does not validate the current
protocol-2 catalog, persistence or firmware 0.5.0. The
[IR README](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.Ir/README.md) and
[protocol](https://github.com/KillerPixelCrew/WSGM/blob/master/src/WSGM.Plugin.Ir/protocol.md) keep
the current contract and the acceptance gap explicit.

## Windows Device Control

[WindowsDeviceControl](https://github.com/KillerPixelCrew/windows-device-control) is the MIT managed
library under `external/windows-device-control`. It targets `net8.0-windows10.0.19041.0` and
`net10.0-windows10.0.19041.0`. It calls Windows directly; the retired WSGM radio/volume helper
binaries are not its architecture. WSGM owns scheduling, preferences, UI wording, retries where
permitted, snapshots on disk and consent presentation.

| API family                                                      | Mechanism and boundary                                                                                                                                                                                                  |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `WindowsRadio`, `WifiProfile`                                   | WinRT radio/Bluetooth and native WLAN discovery, watches, connect, pair and unpair; exact SSID-byte/security identity and native refusal codes.                                                                         |
| `CoreAudio`                                                     | Endpoint discovery, defaults, volume/mute, watches, formats, spatial audio and Bluetooth endpoint commands. Some operations read outputs after an accepted write, so a later read failure cannot prove nothing changed. |
| `AudioFilePreview`, `WaveOutFeedback`, `Backlight`              | Owned local Media Foundation preview, feedback playback and internal-panel brightness; no host content or UX policy.                                                                                                    |
| `DisplayTopology`, `DisplayLayouts`                             | Read-only topology capture, editable layouts, pure description, Windows validation, one topology apply and at most one rollback. `DisplayTopology` has no public replay operation.                                      |
| `DisplayModes`, `DisplayEdid`, `DisplayScaling`, `DisplayColor` | Driver-validated active modes, EDID candidates, per-display scaling and advanced color using stable identity plus the current route.                                                                                    |
| `WindowsPower`                                                  | Schemes, AC/DC settings, overlays and hybrid scheduling policy, asynchronous power actions and disposable window notifications.                                                                                         |
| `WindowsPowerRequest`, `PowerRequestList`                       | Owned display/system holds and typed diagnostic enumeration; a non-`Read` result has no entry list.                                                                                                                     |
| `WindowsWakeSecurity`, `ModernStandby`                          | Exact wake-policy recovery values, standby support/timing, programmable versus fixed wake devices and unattended-resume attribution.                                                                                    |
| `WindowsStorage`                                                | Read-only mounted drive-letter volume snapshots with disk-number evidence; an unknown disk is retained as `-1`.                                                                                                         |

Most Windows calls are synchronous and belong on a worker thread. Async pairing and power actions
are explicit exceptions; cancelling a dispatched power action does not undo it. Watchers, pairing
callbacks and preview failures arrive on Windows callback threads, so a UI must marshal them.
Registrations own their unsubscribe and cleanup; a new caller does not take over a previous caller's
watch.

Display identity is a device-interface path, with EDID fallback only when paths are unavailable.
LUID/target pairs describe the current route and must be refreshed after hotplug. The observation
fingerprint covers identity, availability/active state, position, dimensions and refresh. It
excludes adapter/source/target route ids, rotation, scaling and HDR. Equal fingerprints therefore do
not prove equal full presentation state.

Layout `Validate` asks whether Windows would accept the topology; it does not test later scaling/HDR
steps. `Apply` treats Windows acceptance as its result and performs no readback. `AlreadyActive` can
still apply scaling and HDR. A refused topology gets at most one rollback; that result reports
topology restoration, while scaling/HDR restoration is best effort and its failures are not
individually surfaced. Driver acceptance is not proof of a visible picture. `DisplayEdid` is
read-only candidate discovery, including connected inactive monitors, not the driver's complete
supported-mode list.

Native error codes are preserved rather than flattened into generic text. Radio policy refusals,
WLAN error 5 from the location gate, HRESULTs, Win32 errors and power-list NTSTATUS have different
meanings. `PowerRequestList` distinguishes access denial, unsupported process width, query failure
and an unrecognized undocumented layout. `ModernStandby.ReadStandbyTiming` reads related marks
sequentially, not as an atomic machine snapshot. It does not identify which device woke the machine.

The library's
[how it works](https://github.com/KillerPixelCrew/windows-device-control/blob/main/docs/how-it-works.md)
and
[API/source reference](https://github.com/KillerPixelCrew/windows-device-control/blob/main/docs/api-reference.md)
cover every implementation area and its public types. XML documentation is generated with the
package for exact signatures, outcomes, thread behavior and ownership. Fake/pure validation and
historical hardware findings remain separate from live acceptance.

### What still holds for radios

`WindowsRadio` uses WinRT for radio power and Bluetooth and native `wlanapi` for Wi-Fi. The
radio-enumeration failure documented for an AnyCPU build was an x86 process on x64 Windows, not a
claim that every x86 Windows process fails. Radio writes require the owning API's consent;
privacy-store values are diagnostic and cannot replace `RequestAccessAsync`. WinRT `WiFiAdapter`
requires a capability an unpackaged application cannot declare, while native WLAN remains the Wi-Fi
route.

Bluetooth pairing retains each deferral until the answer is applied and completes it at most once,
including cancellation racing a late answer. Cancellation belongs to that attempt. The optional
DisplayPin fallback happens only after `RequiredHandlerNotRegistered` and remains inside the
original 90-second deadline. Other failures do not authorize an arbitrary repeat. Discovery uses
watcher notifications, and state aggregates the radios of a kind.

A Wi-Fi identity uses exact SSID bytes plus security class. WSGM supplies the preference and
credential flow; the library authors an all-user profile and registers the verdict callback before
`WlanConnect`. Acceptance of `WlanConnect` is not connection success. Generated names avoid
collisions, but these are not disposable temporary profiles: Joined or Pending keeps the authored
profile. A failed authored profile is removed selectively, and overwritten XML is restored once
where the operation owns that restore.

On Windows 11 24H2, WLAN error 5 can indicate the location-consent gate, which elevation or retrying
does not fix. The recorded 25H2 machine reported `radios = Deny` in the diagnostic store while
`RequestAccessAsync` returned Allowed. That is why callers report the owning API's outcome instead
of inventing authority from a cached registry value. The
[radio guide](https://github.com/KillerPixelCrew/windows-device-control/blob/main/docs/radios.md)
preserves the platform constraints and the evidence behind them.
