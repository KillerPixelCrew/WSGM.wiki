# How it Works

WSGM (**W**indows **S**team **G**ame **M**ode) reconstructs the SteamOS Game Mode experience on Windows 11 — on gaming handhelds, gaming PCs, and DIY Steam Machines alike: sign in, land directly in Steam Big Picture, control everything with the pad and the touchscreen, and never see the desktop unless you ask for it.

This page explains **everything** WSGM does and — more importantly — *why* it does it that way. Nearly every design decision below was forced by a Windows or Steam behavior we ran into on real hardware (an MSI Claw is the primary test device). Where something is marked *device-verified*, it means the obvious approach was tried and failed, and the shipped approach is what actually works. We're laying this out so the next person building on these APIs doesn't have to rediscover it.

Source references point into the repo (`src/WSGM/...`).

---

## 1. Becoming the shell

WSGM registers itself as the **per-user Windows shell** by writing
`HKCU\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell` (`Core/ShellRegistration.cs`). Per-user, not machine-wide: other accounts on the device keep Explorer, no admin rights are needed, and uninstalling can't strand anyone.

Details that matter:

- **The previous shell value is snapshotted** (value, existence, and registry kind — `REG_SZ` vs `REG_EXPAND_SZ`) into WSGM's config before we overwrite it, so uninstall restores *exactly* what was there, including the "value absent" case.
- We also set **`HKCU\Software\Microsoft\Windows\CurrentVersion\GamingConfiguration` → `StartupToGamingHome` = `0`** (REG_DWORD) while installed, so the Xbox Full Screen Experience doesn't compete for the session — snapshotted and restored the same way, and only reverted if the current value is still the `0` we wrote.
- **Winlogon's `AutoRestartShell`** watches the shell process and respawns it if it dies. This cuts both ways: it's free crash recovery, but it also means any "get me out" path must fix the registry *first* — if you start Explorer while still registered as shell, Winlogon happily resurrects you *next to* the desktop. Every recovery path in `Program.cs` therefore restores the shell registration **before** starting Explorer.
- A **single-instance mutex** (`Local\WSGM.Shell`) is held only in shell mode. AutoRestartShell respawns during our own explorer-kill transitions are harmless: the new instance fails to acquire the mutex and exits immediately.

### The crash-loop breaker

If the shell process keeps dying at logon (broken GPU driver, corrupt config, whatever), the user would be stuck in a black-screen respawn loop. `CrashLoopBreaker` (`Program.cs`) records each shell start in a marker file; on the **3rd start within 2 minutes** it disarms WSGM — restore shell registration, start Explorer, release everything (see §12) — and exits.

*Device-learned refinement:* legitimate rapid restarts (an update restart plus a quick sign-in) look identical to a crash loop from the marker file's perspective, and the breaker once disarmed the shell during normal use. The fix: a **clean exit resets the marker**. Crashes never reach the clean-exit code path, so only dirty deaths accumulate.

### Mode decision

`Program.DecideMode`: explicit `--shell` / `--settings` / `--overlay-test` flags win; otherwise WSGM runs as shell **iff** it is the registered shell *and* no desktop is alive (`GetShellWindow()` + explorer-process check). Double-clicking the exe on a normal desktop always gets you the settings window, never a hijacked session.

A shell start that finds a **live desktop** (only possible after an update restart or an AutoRestartShell resurrection — updates can only be installed from desktop mode) resumes quietly in desktop mode: no splash, no app launches, no Steam start, no display changes. The quick-access panel stays available.

---

## 2. Boot: splash and startup apps

### Boot splash

At logon WSGM shows a fullscreen, borderless, topmost, black **"Please wait"** cover (`Shell/BootSplash.cs`) so the user never sees companion tools' windows flashing up. It polls every 250 ms for the actual **Big Picture window** and then fades out (layered-window alpha via `SetLayeredWindowAttributes` — Avalonia's `Window.Opacity` is not something we were willing to bet a Win32 fade on). A small bottom-right **Switch to desktop** button (touch + controller) is the escape hatch if Steam never comes up, backed by a 120-second hard timeout.

Two hard-won lessons live in this little window:

1. **Big Picture's UI is Chromium (steamwebhelper), and CEF *suspends rendering* while its window is fully occluded.** Our first version kept the opaque splash over BP for a comfortable 1.5 s after detecting it — and the BP intro video initialized under the cover and stayed **black** (audio playing, no picture), exactly like BP behaves when covered by a game. The fix: begin the fade **immediately** on detection. The first fade tick drops the layered alpha below opaque, which lifts CEF's occlusion state.
2. **Don't touch Steam during its intro.** We originally "handed off" by firing `steam://open/bigpicture` as a re-activation after the splash closed — that reliably killed the intro video. Steam takes the foreground by itself when it starts; the splash just needs to get out of the way. (A no-activate `WS_EX_NOACTIVATE` splash variant was also tried against the black-screen symptom and made no difference — the occlusion was the whole story.)

### Startup apps

Handheld companion tools (Handheld Companion, RTSS, etc.) are launched before Steam (`Shell/ShellSession.cs`), each optionally elevated and optionally auto-relaunched if it dies mid-session (`Shell/StartupAppWatcher.cs`, process-name polling with a relaunch delay and a cooldown).

*Device-learned:* apps launched a few hundred milliseconds into the logon session — right after our game-mode display-scale change broadcasts a DPI change to the world — can **hang on startup** (observed with Handheld Companion, intermittently, 2 of 5 boots). There is now a configurable **delay before the first app** (default 3 s) plus a stagger between apps, letting the session and the DPI change settle.

---

## 3. Steam integration: protocol URLs everywhere

WSGM is Steam-exclusive by design and never asks you where Steam is: it reads `HKCU\Software\Valve\Steam` → `SteamExe`, falling back to `HKLM\SOFTWARE\WOW6432Node\Valve\Steam` → `InstallPath` (`Core/Steam.cs`; read-only, never written). All control flows through `steam://` protocol URLs:

| Action | Mechanism |
|---|---|
| Start into Big Picture (cold) | run `steam.exe` with `steam://open/bigpicture` **as a command-line argument** |
| Focus / re-enter Big Picture | `steam://open/bigpicture` as a protocol launch |
| Leave Big Picture (Steam keeps running) | `steam://close/bigpicture` |
| Quit Steam entirely | `steam://exit` |

Why the cold-start special case: fired as a *protocol* against a non-running Steam, the handler brings Steam up in desktop mode first and switches to Big Picture only after login — visibly janky. Passing the URL as an *argument* boots straight into BP.

Why protocols at all: they're **UIPI-proof**. An unelevated WSGM can't `SetForegroundWindow` its way past an elevated window, but a protocol launch reaches Steam regardless of who currently holds the foreground.

"Big Picture is actually on screen" is detected by window class + owning process: a visible `SDL_app`-class window owned by a `steam`/`steamwebhelper` process in the current session (`Core/WindowFinder.cs`). Process-existence alone (which our 5-second Steam monitor tracks) is true long before anything renders.

---

## 4. The Steam Input problem — and the pin

This is the single most important discovery in the project.

**The moment Steam Input's desktop profile activates, it swallows the controller from every API on the system** — XInput, DirectInput, raw HID, everything, for every process. Steam grabs the physical device and re-emits what its active profile dictates. A background app that "just reads the gamepad" stops seeing the real pad the instant a non-game window takes focus, because Steam switches to the desktop profile (which by default emits mouse/keyboard behavior).

Things that do **not** work (all tried):

- Reading XInput/DInput/HID directly while Steam Input is active — you get the profile's output, not the pad.
- HidHide or similar filter drivers — wrong tool; the pad must remain visible to Steam.
- "Just don't take focus" — an overlay you can't focus can't host a usable UI.

What works: **`steam://forceinputappid/480`** — an (undocumented) protocol that pins Steam Input to a specific app's controller configuration *system-wide*, regardless of focus. AppID 480 is *Spacewar*, Valve's test app: every account owns it and its default layout is a plain gamepad passthrough. With the pin applied, the pad stays a pad — in the overlay, on the desktop, everywhere. `steam://forceinputappid/0` releases it.

The pin has sharp edges (all device-verified, encoded in `Core/SteamInputPin.cs` + `Overlay/OverlayController.cs`):

- **Scope it to the overlay's lifetime.** Holding the pin while Steam's own window is foreground makes Big Picture treat the pad as *in-game* input and stop responding to it. Pin on overlay open, release on overlay close — never longer.
- **The pin lives inside Steam and survives your crashes.** If your process dies pinned, Steam stays pinned forever. Therefore *every* exit and recovery path releases it unconditionally — a freshly started recovery process can't know whether a crashed predecessor pinned, so it always fires the release. It's harmless when not pinned.
- Track your own pin state carefully: a "release" attempted while Steam isn't running goes nowhere, and stale internal state that says "still pinned" blocks every future re-pin.
- **The pinned layout limits which buttons exist.** Spacewar's passthrough emits a plain **Xbox 360 gamepad** — so controller hotkeys/chords can only use standard X360 buttons. OEM extra buttons (the paddles and vendor keys on handhelds) don't come through and can't be bound as hotkeys. That's a real tradeoff of the pin approach: you get a reliable pad everywhere, but only the standard pad.

---

## 5. The quick-access overlay

A Steam-QAM-style panel slides in from the right edge (`Overlay/`), leaving the game visible. Opened by gamepad chord, keyboard hotkey, or touch edge-swipe.

### Focus model

The overlay **takes focus deliberately**, Game-Bar-style — the game stops receiving input while the panel is open. This is only viable *because of the Steam Input pin* (§4): with the pin active, the pad remains readable even though a non-game window has focus. Without the pin this design is impossible — that's the dependency chain that makes everything hang together.

On dismissal, focus restore is strictly gated: the overlay calls back the window that was foreground when it opened (exclusive-fullscreen games sit minimized after losing focus) **only** when no overlay action redirected focus elsewhere and only in game mode. App-switching from the overlay depends on the switched-to window *staying* foreground, so every focus-redirecting action suppresses the restore.

### The Avalonia touch-promotion bug (ghost clicks)

Root-caused in Avalonia's source: Avalonia never marks touch raw input as handled, so `WM_POINTER` falls through to `DefWindowProc`, which **promotes the tap into a synthesized mouse click delivered *after* the tap**. If the tap closed the overlay, the ghost click lands on whatever was underneath — pressing buttons in your game.

Two defenses, both mandatory:

1. Every touch-facing window installs a WndProc hook that eats mouse messages tagged with the touch-synthesis signature (`GetMessageExtraInfo() & 0xFFFFFF00 == 0xFF515700`, the documented `MI_WP_SIGNATURE`). Real mouse input passes untouched.
2. Window `Close()` is **deferred by 150 ms** after a dismissing tap — the window must still exist when the promoted message arrives so the eater can consume it.

### Tap-outside dismissal

Dismiss-on-deactivate is the obvious implementation and it's wrong here: app-cycling deactivates the panel while it must stay open. Instead, tap-outside is detected by **observing** the raw touch stream (§6) and hit-testing contact points against the panel rectangle — no focus semantics involved.

---

## 6. Touch gestures: observation, never interception

Edge swipes (open the panel by swiping in from the right/bottom edge) are implemented with **raw input observation only**: `RegisterRawInputDevices` with `RIDEV_INPUTSINK` on the HID digitizer usage page (`Overlay/TouchSwipeMonitor.cs`), parsing contact reports with the `HidP_*` APIs.

Principles:

- **Never intercept or block input globally.** No low-level mouse/keyboard hooks (the only LL hook in the codebase exists for the few seconds of explicit shortcut recording in Settings). The digitizer stream is observed; Windows and the foreground app receive everything untouched.
- `RIDEV_INPUTSINK` delivers the stream even when unfocused — which is the whole point: the shell is a background process while a game runs.
- One process gets **one** raw-input registration per device class; multiple consumers (the shell's monitor plus the Settings test panel) share a single registration with dispatch to all live instances.
- Windows 11's own edge gestures (EdgeUI) are left untouched — registry tweaks there don't apply to a session where Explorer isn't the shell anyway.

---

## 7. Controller input

SDL3 (via plain-DllImport C# bindings — see §13 on AOT) owns gamepad access in a single process-wide event pump (`Input/SdlGamepads.cs`), with SDL's background-events hint set so pad input flows without window focus. On top of that:

- A UI-thread 16 ms poll produces edge-triggered button events with directional auto-repeat, and full-state events for chord detection.
- **Chords are per-physical-pad**: a chord must complete on one controller; buttons accumulate until everything is released (matching Handheld Companion's chord semantics), with an optional hold requirement.
- **Gamepad navigation** drives any WSGM window: D-pad/stick moves focus through the tab order, A synthesizes activation, B goes back. Text boxes are skipped so focusing them can't pop the touch keyboard mid-navigation.

### Hardware volume buttons: another shell responsibility

Physical **volume up/down/mute** buttons work on the normal desktop because Explorer owns the
shell-side handling for the unclaimed multimedia commands. Replacing Explorer with WSGM removed
that final handler: the handheld generated the standard Consumer HID volume command, but no process
changed the default audio endpoint.

WSGM registers its process window as a **shell-hook window** only while it is the game-mode shell.
When the foreground app does not handle a volume `APPCOMMAND`, Windows delivers
`HSHELL_APPCOMMAND` to that window. WSGM accepts volume up, down, and mute only, then calls the
default render endpoint's `IAudioEndpointVolume` step/mute methods. The actual Core Audio COM work
lives in the small native `WSGM.VolumeControl.dll` helper; the NativeAOT C# shell keeps managed COM
interop disabled and crosses that boundary with a blittable P/Invoke. The helper returns the real
post-change percentage and mute state for logging and display.

The handler is deregistered **before Explorer starts** for desktop mode, so there is never a double
volume step and Explorer regains its normal role immediately.

#### Volume OSD without stealing a game

After a successful command WSGM shows a top-center percentage/mute indicator for two seconds. It is
topmost but deliberately **non-activating and click-through**: it cannot take focus, consume a tap,
or trip Steam Input's focus behavior. The value continues to change even when the visual indicator
is withheld.

The only visual safety gate is Windows' `SHQueryUserNotificationState`:

- `QUNS_RUNNING_D3D_FULL_SCREEN` means a confirmed exclusive Direct3D game — suppress the OSD, so
  it cannot disturb that presentation mode.
- `QUNS_BUSY` must **not** suppress it. Steam Big Picture and borderless-fullscreen games commonly
  report this generic state despite not being exclusive, and the non-activating OSD works normally
  there.
- A locked/not-present session or a failed state query also suppresses the visual indicator as a
  fail-safe.

This is intentionally not a global keyboard hook or raw keyboard interception; it is the shell's
documented unhandled-app-command path. Device logs identify every received volume command, endpoint
result, percentage/mute state, and any OSD suppression reason.

---

## 8. Elevation, UIPI, and getting back down

**UIPI** (User Interface Privilege Isolation) is the rule that makes elevation a system-design problem: a medium-integrity process cannot send input to, inject into, or take foreground from a high-integrity one.

The reason WSGM elevates at all is **Steam** — or more precisely, what Steam has to be able to do in an elevated world:

- **Steam Input synthesizes input.** If a game (or any focused tool) runs elevated and Steam doesn't, Steam Input's output never reaches it — UIPI silently drops it, and the pad goes dead exactly in the games that need it.
- **The Steam Overlay injects into the game process.** An unelevated Steam cannot inject into an elevated game, so the overlay simply doesn't appear there.

Steam has no "run elevated" switch, but Windows elevation is **inherited by child processes** — so WSGM elevates *itself*, and the Steam it launches (and every startup app) inherits that integrity level. One elevation prompt at logon buys a whole session where Steam Input and the Steam Overlay work against elevated windows and games.

The same inheritance chain covers the rest: handheld tools like Handheld Companion need elevation for their virtual-controller/HID driver work anyway, and WSGM matching the integrity level keeps its *own* overlay and raw-touch gestures alive when an elevated window holds focus (an unelevated window can neither receive the digitizer stream over an elevated foreground nor take foreground from it).

Mechanically: if any enabled startup app is marked elevated, WSGM **relaunches itself elevated** at shell start (`Core/SelfElevation.cs`). The unelevated original stays alive as the process Winlogon watches (otherwise AutoRestartShell would endlessly respawn it) and simply waits on the elevated child.

### The de-elevation problem

Elevated processes spawn elevated children — so an elevated WSGM starting Explorer for desktop mode would produce an **elevated Explorer, which breaks UWP**: no touch keyboard, broken store apps, broken shell surfaces. Getting *down* from elevation is genuinely hard:

- The textbook route — `GetTokenInformation(TokenLinkedToken)` → `CreateProcessAsUser` with the unelevated linked token — **fails with error 1346** (`ERROR_BAD_IMPERSONATION_LEVEL`): using the linked token that way requires `SeTcbPrivilege`, which normal admin processes don't have.
- What works: a **one-shot scheduled task** (`Core/UnelevatedLauncher.cs`) with `InteractiveToken` logon and *no* `RunLevel` — the task runs as the logged-in user at medium integrity. Gotchas: the task XML **must be UTF-16** (schtasks rejects UTF-8 XML), and never ship `/NoUACCheck` (EDR products flag it).
- Windows 11's Explorer usually **de-elevates itself** when launched elevated; WSGM verifies ~5 s after starting it and repairs via the scheduled task only if an elevated Explorer instance is actually present (killing only the elevated instances, and waiting for them to exit before starting the replacement — Explorer's singleton behavior otherwise defeats the repair).

---

## 9. Machine settings: change exactly, restore exactly

Game mode wants several machine-level tweaks. The iron rule: **snapshot before the first write, restore the snapshot exactly, survive crashes.** Snapshots persist in `%LOCALAPPDATA%\WSGM\config.json` precisely so a recovery process can restore what a crashed session changed.

- **UAC prompts** (optional, user-consented): `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` → `ConsentPromptBehaviorAdmin` and `PromptOnSecureDesktop`, both set to `0` to disable prompts, toggled via an elevated one-shot of WSGM itself (`--set-uac-silent` / `--restore-uac`). Original values snapshotted; restore writes them back. `EnableLUA` in the same key is *read* for status display but never written — UAC itself stays on.
- **Lock-on-wake** (optional): the **CONSOLELOCK** power setting ("require sign-in on wake"), per power scheme, AC *and* DC values individually snapshotted — schemes can genuinely differ, and a flattened restore destroys the user's configuration. Applied via `powercfg` and visible at `HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes\{scheme-GUID}\fea3413e-7e05-4911-9a71-700331f1c294\0e796bdb-100d-47d6-a2d5-f7d2daa51f51` → `ACSettingIndex` / `DCSettingIndex` (`fea3413e-…` = "no subgroup", `0e796bdb-…` = CONSOLELOCK). A pre-existing policy override at `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\0e796bdb-100d-47d6-a2d5-f7d2daa51f51` would silently win, so it's snapshotted too — and only deleted on restore if WSGM created it. The same toggle also sets `HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization` → `NoLockScreen` (previous value remembered, including "absent"). `powercfg` exit codes are checked; "applied" is only logged when it actually applied.
- **Display scale**: game mode forces 100 % scaling (many handheld titles misbehave under 150–200 % DPI). Implemented via the undocumented-but-stable `DisplayConfigGetDeviceInfo`/`SetDeviceInfo` DPI packets — no direct registry writes; Windows persists the result in its own display database, and WSGM's snapshots live in `config.json`. Original per-display scales are captured, **persisted first, and only then changed** — a crash between "set" and "save" would otherwise strand the user at 100 % forever. Each entry is keyed by the GDI source device name so restore survives monitor topology changes; entries that fail to restore stay persisted for the next attempt.
- **Slate mode / touch keyboard**: on devices that already expose it, game mode changes `HKLM\SYSTEM\CurrentControlSet\Control\PriorityControl` → `ConvertibleSlateMode` (device posture, which keeps the touch keyboard from popping over full-screen controller UI) and changes `HKCU\Software\Microsoft\TabletTip\1.7` → `TouchKeyboardTapInvoke`. On normal PCs where `ConvertibleSlateMode` was absent, WSGM never creates or deletes it. The pre-WSGM state is snapshotted before any write; recovery and uninstall restore only values WSGM actually changed, never assumed defaults.

Uninstall runs a dedicated restore pass (`--uninstall-restore`) **before** the config (and its snapshots) is deleted — with one UAC prompt if the HKLM restores need elevation, and a clear log line if that elevation is declined.

---

## 10. Updates without a fight

The installer (Inno Setup, per-user, no admin) has to stop a running WSGM that is probably *the current shell* and possibly *elevated* — an unelevated installer cannot `taskkill` an elevated process.

Solution: WSGM listens on a named, **manual-reset** event (`Local\WSGM.ExitForUpdate`) with an explicit DACL granting Everyone `EVENT_MODIFY_STATE | SYNCHRONIZE`. The installer opens it with exactly those rights and fires `SetEvent` once — releasing **every** listening instance, elevated or not, which then exit gracefully (releasing the Steam Input pin on the way out). The installer waits on the shell mutex disappearing, falls back to `taskkill` for unelevated stragglers, copies files, and restarts WSGM in its previous mode (shell vs. settings, decided by a mutex check taken *before* anything was killed).

Two lessons encoded here:

- **Auto-reset events wake exactly one waiter.** With multiple WSGM processes (shell + settings), a single `SetEvent` on an auto-reset event released one of them and left the rest running. Manual-reset + reset-on-next-start is the correct shape.
- **Mind your DACL vs. your open rights.** `CreateEventW` on an *existing* event demands `EVENT_ALL_ACCESS` — which our own restrictive DACL denies to a second instance, producing `ERROR_ACCESS_DENIED` for our own event. The fallback is `OpenEventW(SYNCHRONIZE)`. Symptom in the field: a settings window that an update couldn't close.

---

## 11. Memory behavior

A resident shell is judged by its Task Manager number while a game runs. WSGM's framework baseline (Avalonia + Skia + GPU buffers + SDL) idles around 150 MB — not a leak, but not acceptable to sit on either. Avalonia has no supported in-process teardown/re-init of its platform, so "deconstruct the UI when idle" isn't available; instead:

- After boot settles, and a few seconds after each overlay close (cancelled if it reopens), WSGM runs an **aggressive compacting GC followed by `K32EmptyWorkingSet`** (`Core/MemoryTrim.cs`), logging before/after. Device-measured: **166 MB → 1 MB** working set. Trimmed pages soft-fault back on demand; the next overlay open pays a few imperceptible milliseconds.
- The GC is configured for small-heap behavior: `System.GC.ConserveMemory=9`, no concurrent GC.
- Commit charge stays higher (virtual reservations) — that's address space, not RAM pressure; resident memory is what competes with the game.

---

## 12. Recovery: every way out restores everything

The failure philosophy: **the user must always be able to get their desktop back**, and no WSGM crash may leave a machine-level change behind.

- `--restore-shell` is the bulletproof manual escape: it runs before logging and before any UI framework init (a corrupt profile must not block it), restores the shell registration, starts Explorer, releases the Steam Input pin, and restores the saved display-scale and slate-mode state.
- `Panic()` (any unhandled exception in shell mode) does the same — registration first (so AutoRestartShell can't resurrect WSGM beside the desktop), then Explorer, then the restores.
- The crash-loop breaker (§1) is the automatic version.
- The Steam Input pin release fires on **every** one of these paths unconditionally (§4).
- Corrupt `config.json` is preserved as `config.bad.json` rather than silently overwritten — it contains the snapshots recovery depends on. Explicit JSON `null`s are normalized after load so a hand-edited config can't crash the shell before its recovery handlers are armed.

And underpinning all of it: **the log file is the test harness.** Real testing happens on a device the developer doesn't have physical access to, via pasted `%LOCALAPPDATA%\WSGM\wsgm.log` files. Every decision path logs a distinctive line (`Gamepad added:`, `Steam Input pinned/released`, `Boot splash shown.`, `Memory trimmed (...): X -> Y MB`, `Explorer is running unelevated (self-demotion worked)`, ...) — if a behavior can't be diagnosed from a pasted log, it can't be maintained.

---

## Minimum Windows version

**Supported and tested: Windows 11 (build 22000+).** The installer enforces this, and it is the only place the full stack is device-verified.

The *theoretical* floor, derived from the APIs in use: the touch stack — raw-input observation of the HID digitizer and the `WM_POINTER` promotion pipeline our ghost-click defense targets — has existed since **Windows 8**, so touch is not the limiting factor. What actually pulls the floor up is the runtime: **.NET 9 NativeAOT requires Windows 10 version 1607+**, **SDL3 officially supports Windows 10+**, and the undocumented DisplayConfig DPI-scaling packets are only known-good from Windows 10 1607 onward. So the theoretically-reliable minimum is **64-bit Windows 10, version 1607 or later** — minus two Windows 11-specific behaviors that degrade gracefully there: Explorer's self-de-elevation doesn't exist on Windows 10 (WSGM's scheduled-task repair carries the full load), and the Xbox `GamingConfiguration` key simply doesn't exist (harmless no-op). To be explicit: *untested* territory — supported means Windows 11.

---

*Everything above is as shipped and device-verified at the time of writing. If you're building a launcher shell, an overlay, or anything that fights Steam Input for a controller — take what you need. That's why this page exists.*
