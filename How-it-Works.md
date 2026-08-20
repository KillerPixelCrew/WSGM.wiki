# How it Works

WSGM (**W**indows **S**team **G**ame **M**ode) reconstructs the SteamOS Game Mode experience on Windows 11 — on gaming handhelds, gaming PCs, and DIY Steam Machines alike: sign in, land directly in Steam Big Picture, control everything with the pad and the touchscreen, and never see the desktop unless you ask for it.

This page explains **everything** WSGM does and — more importantly — _why_ it does it that way. Nearly every design decision below was forced by a Windows or Steam behavior we ran into on real hardware (an MSI Claw is the primary test device). Where something is marked _device-verified_, it means the obvious approach was tried and failed, and the shipped approach is what actually works. We're laying this out so the next person building on these APIs doesn't have to rediscover it.

Source references point into the repo (`src/WSGM/...`, `src/WSGM.LogonService/...`, `native/SteamInput/...`).

---

## 1. Starting at sign-in: the logon service (not a shell replacement)

**Explorer stays your registered Windows shell.** Earlier WSGM versions replaced the per-user shell (`HKCU\...\Winlogon\Shell`) and booted _instead of_ Explorer — and it worked, except for one thing that could not be fixed from that position: a session in which Explorer never initializes has **broken touch features** (most visibly the on-screen touch keyboard). Windows performs per-session setup through Explorer's first run that nothing else can replay.

So WSGM 0.6 takes the opposite shape:

- A machine-wide SYSTEM service, **`WSGMLogonService`** (`src/WSGM.LogonService/`, raw SCM API — no `ServiceBase`), listens for `WTS_SESSION_LOGON` session-change notifications.
- On logon it reads a small per-user **boot manifest** (`%LOCALAPPDATA%\WSGM\boot.json`, projected from WSGM's config): game-mode boot enabled?, elevate?, which exe. The manifest is treated as untrusted user data — the service does nothing with it except launch the named exe **as that user**, which is why a user-writable manifest is not a privilege escalation.
- It launches `WSGM.exe --boot` into the session via `CreateProcessAsUser` — with the user's **elevated linked token** when the manifest asks for it. The service runs as SYSTEM and therefore holds `SeTcbPrivilege`, which makes the linked-token route _legal_ (see §8 for why this exact route fails from user land). Result: elevated Steam and elevated startup apps **without a single UAC prompt at logon**.
- A **startup catch-up** sweep covers autologons that beat the auto-start service: on service start, any active session that logged on less than 60 s ago and has no WSGM yet is treated as a fresh logon. Anything older is stale — covering an established desktop unasked would be hostile.
- The service keeps the launched process handle and acts as a **watchdog**: if WSGM dies dirty in a session that has no Explorer, the service starts Explorer with the _unlinked_ user token (Explorer must stay unelevated, §8). One fallback per logon; it never relaunches WSGM.
- Deliberately **no launch on `WTS_CONSOLE_CONNECT`**: a fast-user-switch reconnect keeps whatever was running. Game-mode boot is a per-_logon_ event.

The service logs to `%ProgramData%\WSGM\wsgm-service.log` (SYSTEM must not write into user profiles), but WSGM's own log stays the primary diagnostic surface — the `--boot` start stamps `Run mode: Shell (service boot, elevated=…, session N)` there.

### Timing traps at logon (all device-verified)

- **The logon notification fires before Explorer even exists.** The first implementation gated the takeover on "is Explorer running?" at WSGM start — and the takeover simply never ran, leaving Explorer alive _behind_ Big Picture. The takeover now runs unconditionally on `--boot`; _waiting for Explorer to appear_ is part of it.
- **The logon notification also fires while the Welcome screen is still up.** Proceeding immediately means the user hears Steam starting behind LogonUI. `WTS_SESSION_DESKTOP_READY`, the documented "desktop is ready" notification, is **never delivered** on our test hardware. The working barrier: poll `OpenInputDesktop` until the interactive input desktop is `winsta0\Default` (`Core/InputDesktop.cs`) — a normal-integrity process cannot even open Winlogon's protected desktops, so a failed open reads as "not yet".

### Mode decision

`Program.DecideMode`: explicit `--boot` / `--shell` / `--settings` / `--overlay-test` flags win; double-clicking the exe on a normal desktop always gets you the settings window, never a hijacked session. A `--shell` start that finds a live desktop (the update-restart case) resumes quietly in desktop mode with the quick-access panel armed. The old "registered as shell + no desktop → shell mode" auto rule survives only for the migration window; new installs never register as shell.

### The crash-loop breaker

If the game-mode boot keeps dying (broken GPU driver, corrupt config, whatever), the user must not be stuck in a boot loop. On the **3rd shell start within 2 minutes**, WSGM **disarms the game-mode boot** — `boot.json` is rewritten with the flag off (this write works even when the main config can't be saved), Explorer is started if absent, and the next sign-in is a plain desktop until the toggle in Settings re-arms it. A clean exit resets the counter, so update restarts don't accumulate toward it.

---

## 2. Boot: the cover and the takeover

The `--boot` sequence (`Shell/ShellSession.cs`):

1. **Cover first.** The fullscreen boot splash goes up immediately, before anything else — its whole purpose is that the user never sees the desktop assembling itself underneath. (It re-covers itself on display changes, because the game-mode DPI switch happens _later_, under it.)
2. **Wait for the interactive desktop** (§1's input-desktop barrier).
3. **Wait for Explorer to finish its logon prep** (`Shell/ExplorerReadiness.cs`): Explorer's shell window (`GetShellWindow()`) _and_ its taskbar (`Shell_TrayWnd`) must exist, then a settle delay (default 5 s, configurable) covers Run-key/Startup-folder processing. A 60 s hard cap proceeds regardless, and if a Big Picture window appears _under_ the opaque cover (Steam set to autostart in Windows), the wait accelerates immediately — see the CEF occlusion lesson below.
4. **End Explorer — the right way.** See the next section; this is its own war story.
5. Apply game-mode posture (display scaling, §9), create the tray host (§6), start the user's startup apps — skipping any that Explorer's own autostart already launched during the settle window — and finally Steam Big Picture.

### Ending Explorer: three mechanisms, one survivor

Explorer is the registered shell again, which means **Winlogon's `AutoRestartShell` watches it and resurrects it when it dies**. Ending it without triggering that is the crux of the whole architecture:

- **`Process.Kill`** — Explorer is back within a second. Winlogon treats the death as a shell crash. _(Device-verified failure.)_
- **The Restart Manager** (`RmShutdown`, which the docs specifically bless for explorer.exe) — worse: its end-session messages **wedged a freshly logged-on Explorer** for ~30 s (returning error 351), and the eventually-dead shell was respawned anyway. _(Device-verified failure.)_
- **Explorer's own "Exit Explorer" path** — the hidden Ctrl+Shift+right-click taskbar menu item posts message `0x5B4` (`WM_USER+436`) to `Shell_TrayWnd`. That is an _intentional_ shell shutdown in Winlogon's eyes: Explorer tears itself down and **stays down**. _(Device-verified: the shipped mechanism.)_

`ExplorerControl.ExitExplorerAndWait` wraps the message with the safety harness the undocumented path needs: the target `Shell_TrayWnd` is PID-verified to belong to a current-session Explorer (WSGM's own tray host uses the same class name); the initial Explorer PIDs are snapshotted, and any PID that appears _outside_ that snapshot is a Winlogon respawn — the takeover **cancels and fails open** rather than killing it (fighting `AutoRestartShell` just loops). If Explorer destroyed its taskbar but a snapshotted process lingers (a shell extension or folder window can hold it open — device-observed), only those _snapshotted_ PIDs are terminated. Success requires half a second of _stable_ Explorer absence.

**Fail-open is the rule everywhere:** if Explorer refuses to exit, the session stays in desktop mode with the overlay armed — a half-removed desktop next to a refused tray host is strictly worse than no game mode. The same applies to the runtime Desktop → Game Mode switch, which additionally runs the whole exit **off the UI thread** (a synchronous exit once froze the overlay for the exit's full duration) and is serialized so the boot takeover and an overlay button can never race two exits.

### Boot splash lessons

The splash (`Shell/BootSplash.cs`) is a fullscreen, borderless, topmost cover with a spinner, a **Switch to desktop** escape hatch, and a 120-second hard timeout. It polls every 250 ms for the actual Big Picture window and then fades out via layered-window alpha (`SetLayeredWindowAttributes`). Two hard-won lessons:

1. **Big Picture's UI is Chromium (steamwebhelper), and CEF _suspends rendering_ while its window is fully occluded.** An early version kept the opaque splash over BP for a comfortable 1.5 s after detecting it — and the BP intro video initialized under the cover and stayed **black** (audio playing, no picture). The fix: begin the fade **immediately** on detection; the first fade tick drops the alpha below opaque, which lifts CEF's occlusion state. This is also why the takeover accelerates when BP appears under the cover.
2. **Don't touch Steam during its intro.** Firing `steam://open/bigpicture` as a "focus handoff" after the splash closed reliably killed the intro video. Steam takes the foreground by itself; the splash just needs to get out of the way.

### The splash is a customization engine

Everything above is about the splash's _job_. What it _looks like_ is entirely yours: the whole cover is rendered from the `Splash` section of `config.json` (`Core/AppConfig.cs` → `Shell/BootSplashWindow.axaml.cs`), and WSGM puts no branding of its own on it.

- **Text** — a title plus an optional caption, each with its own colour and font size; the whole text block can be switched off.
- **Spinner** — twelve styles: the in-repo rotating ring, an in-repo sweep line travelling along the top or bottom screen edge, nine modes from LoadingIndicators.Avalonia, and `Off`, which also skips creating the animation timer.
- **Background** — a fill colour, an optional full-screen image, an optional radial vignette.
- **Logo** — an image bounded by a maximum edge length, aspect ratio preserved.
- **Placement, independently per element** — text, spinner and logo are each positioned by a nine-grid anchor plus edge padding (the portable option, since it adapts to any panel), by absolute logical coordinates (device-specific), or — spinner and logo only — _with the text_, riding inside the text stack wherever that lands.

Presets prefill the whole set (`Shell/SplashPresets.cs`), a full-screen preview renders the _unsaved_ editor state through the same window class the boot path uses, and a finished look exports to a single `.wsgmsplash` file another user can import. The editor lives on Settings' Appearance page (§5). A missing or unreadable image is skipped with a logged warning rather than failing the cover: the splash's one job is to be on screen at sign-in, and a broken decoration must never cost that.

### Splash themes are untrusted input

A `.wsgmsplash` is a zip archive that arrives from strangers, so `Core/SplashTheme.cs` treats it as hostile from the first byte. Each defence exists because the obvious version of it is not enough:

- **Entry names are whitelisted** to exactly `splash.json`, `logo.<ext>` and `background.<ext>` — and the test is _"the name must equal its own file name"_, not _"the name must not contain a separator"_. A drive-relative name like `D:logo.png` contains no separator at all, yet it is rooted on Windows, and `Path.Combine` **discards** the directory in front of a rooted path — extraction would land wherever that drive's current directory points. The stricter formulation rejects separators, roots and volume-relative forms in one comparison; a full-path containment check sits behind it as belt and braces.
- **Decompression is bounded by a counted copy**, per entry and in total — not by the sizes the archive declares. A zip's central directory can lie; screening the declared sizes only filters the honest archives.
- **Image paths inside the JSON are never passed through.** Each one is replaced by the file this import actually extracted, or by `""` when the archive bundled no such entry. Settings thumbnails those paths the instant an import lands, so a theme carrying `\\attacker\share\x.png` would otherwise make the machine reach out to a remote host with no user action at all.
- **Declared pixel dimensions are checked from the file header before anything decodes** (`Core/ImageHeader.cs` — a dependency-free PNG/JPEG/BMP header reader). Byte caps bound only the _encoded_ size: a few kilobytes of PNG can declare 60000×60000 pixels, and `new Bitmap(path)` commits the multi-gigabyte pixel buffer before any code gets a chance to object. Implausible declarations are refused outright; everything else is decoded scaled, on the Settings thumbnail path and on the boot path alike. The header is only what a file _claims_ — a lying one simply fails the decode, which every call site already catches — but that is enough to stop an unbounded allocation being made on a file's say-so.
- **Text and colour strings are length-capped and every numeric field is clamped** to the exact bounds the Appearance editor enforces (`Core/ConfigStore.NormalizeSplash`, shared by config load and theme import). The editor can never produce `"SpinnerSize": 2147483647`; a shared theme or a hand-edited `config.json` can, and the boot cover is the one surface that must not fail to lay out. Over-long strings are truncated rather than rejected — losing a whole theme, images and all, over one field would be the worse outcome.
- **Imports stage into a fresh temp directory**, never over the live splash assets, which only a later Save materializes. The staging directory is _owned_ for the lifetime of the Settings window that made the import — an ownership marker file held open with no sharing at all. The shell opens Settings in-process and more than one window can be open, so a second window's cleanup sweep must not delete a first window's not-yet-saved import; a file name or a timestamp cannot tell "still on screen somewhere" from "nobody will ever look at this again", an open handle can. Windows closes that handle when the process dies, so no directory can become immortal either.

### Saving splash images: two phases

Picked images are copied into WSGM's own splash folder so the boot cover never depends on the originally picked file staying put (a removable drive, a cleared Downloads folder). That copy is a two-phase transaction (`Core/SplashAssets.cs`): phase one stages each image as a GUID-named sidecar beside the live file; phase two — only after the config write that points at it succeeded — promotes the sidecars with same-directory `File.Move`s. Doing it the other way round is exactly what this prevents: replace the images first and a failed config write leaves the persisted config naming an image that was already overwritten, or that never landed at all. The slow half runs _outside_ the cross-process config lock (a picked image can be tens of megabytes, and the per-transaction GUIDs make two concurrent savers unable to collide), so only `Load → Save → Commit` is serialized. A slot that could not be promoted is **reported**, not merely logged, so the save puts the previously persisted path back instead of claiming a success it did not achieve.

### Startup apps

Companion tools (Handheld Companion, RTSS, …) are launched before Steam, each optionally elevated and optionally auto-relaunched if it dies mid-session (`Shell/StartupAppWatcher.cs`). _Device-learned:_ apps launched a few hundred milliseconds into a fresh session — right after a DPI change broadcast — can hang on startup; a configurable delay before the first app (default 3 s) plus a stagger between apps lets things settle. Since Explorer now genuinely runs at sign-in, Windows' own autostart entries fire too — WSGM skips its own startup entries whose process is already alive, so nothing double-launches.

---

## 3. Steam integration: protocol URLs everywhere

WSGM is Steam-exclusive by design and never asks you where Steam is: it reads `HKCU\Software\Valve\Steam` → `SteamExe`, falling back to `HKLM\SOFTWARE\WOW6432Node\Valve\Steam` → `InstallPath` (`Core/Steam.cs`; read-only, never written). All control flows through `steam://` protocol URLs:

| Action                                  | Mechanism                                                                     |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| Start into Big Picture (cold)           | run `steam.exe` with `steam://open/bigpicture` **as a command-line argument** |
| Focus / re-enter Big Picture            | `steam://open/bigpicture` as a protocol launch                                |
| Leave Big Picture (Steam keeps running) | `steam://close/bigpicture`                                                    |
| Quit Steam entirely                     | `steam://exit`                                                                |

Why the cold-start special case: fired as a _protocol_ against a non-running Steam, the handler brings Steam up in desktop mode first and switches to Big Picture only after login — visibly janky. Passing the URL as an _argument_ boots straight into BP.

Why protocols at all: they're **UIPI-proof**. A protocol launch reaches Steam regardless of who currently holds the foreground or at what integrity level.

"Big Picture is actually on screen" is detected by window class + owning process: a visible `SDL_app`-class window owned by a `steam`/`steamwebhelper` process in the current session (`Core/WindowFinder.cs`). Process existence alone is true long before anything renders.

---

## 4. The Steam Input problem — and the Lease

This is the single most important discovery in the project.

**The moment Steam Input's desktop profile activates, it swallows the controller from every API on the system** — XInput, DirectInput, raw HID, everything, for every process. Steam grabs the physical device and re-emits what its active profile dictates. A background app that "just reads the gamepad" stops seeing the real pad the instant a non-game window takes focus, because Steam switches to the desktop profile (which by default emits mouse/keyboard behavior).

Things that do **not** work (all tried):

- Reading XInput/DInput/HID directly while Steam Input is active — you get the profile's output, not the pad.
- HidHide or similar filter drivers — wrong tool; the pad must remain visible to Steam.
- "Just don't take focus" — an overlay you can't focus can't host a usable UI.
- `steam://forceinputappid/480` — the undocumented "pin" that forces Steam Input onto Spacewar's passthrough profile. It _worked_, and shipped in earlier versions, but its edges were sharp: held at the wrong moment it makes Big Picture treat the pad as in-game input and go deaf; it survives your crashes _inside Steam_; and the pinned layout only emits a plain Xbox 360 pad, so OEM paddles and vendor buttons vanish.

What shipped instead is the **Steam Input Lease** (`native/SteamInput/` — a Rust library with a C ABI, designed and written for WSGM): while a lease is held, a gate running inside `steam.exe` **blocks controller access in that process**, leaving the physical device readable by WSGM directly (via SDL) — without changing Steam's active layout, profile, or anything the user configured.

### Getting the gate into Steam without injecting

The gate used to be injected. It is not any more, and WSGM no longer writes into a running process at all: the C ABI's `allow_injection` defaults to false and `Core/SteamInputBlocker.cs` sets it explicitly, so this is a property of the code rather than a promise.

Instead the payload is deployed as a **search-order proxy DLL** into Steam's own install directory, under a name Steam resolves through the default DLL search order (`XInput1_4.dll` first, `dinput8.dll` as a fallback), and **Steam loads it itself** at startup. Three things were verified against a live client before relying on this: nothing in `steam.exe` hardens the search order (no `SetDefaultDllDirectories`/`AddDllDirectory` anywhere, statically or dynamically), neither name is a KnownDLL, and nothing in Steam's directory statically imports XInput or DirectInput — so a missing export degrades a `GetProcAddress` to NULL instead of failing a load outright. ValvePlug has shipped against the same vector for years.

Deployment (`Core/SteamInputShim.cs`) has three rules that are each a real failure if undone:

- **Never overwrite a file it cannot prove is its own.** ValvePlug and Special K claim the same file names. Ownership is established by scanning the file's own bytes for the payload's export name — not by trusting a sidecar stamp, which can be orphaned when another tool or a Steam update replaces the file. Unreadable counts as _not ours_.
- **Turning the feature off parks the file aside** (renames it to `.dlld`) rather than deleting it, because a rename inside one directory succeeds even while Steam has the DLL mapped, and a replace does not.
- **A stale copy is only replaced at a Steam cold start**, the one moment in a session when Steam provably does not have it mapped.

The gate resolves the _real_ system module by full `System32` path, never by base name: once our image is resident as `xinput1_4.dll`, a bare-name load returns **us**, because the loader keys already-loaded modules by base name and never searches at all.

### The hang that taught us to do nothing at load

Under injection, the gate installed its hooks against a fully started, quiescent Steam. As a proxy it is mapped during Steam's _own_ startup, and that changes everything — MinHook's `MH_ApplyQueued` suspends every thread in the process to patch safely, and doing that while the loader lock is being taken constantly hung Steam on the first cold boot after an install. Completely: no window, unkillable by `steam://exit` or a process-tree kill, Task Manager required. So hook installation is deferred to the **first lease**, and the payload stays entirely inert until WSGM actually asks for a block.

That was necessary but not sufficient, and the second failure is the more interesting one. Steam still hung on **every** cold boot — before any lease existed, with every hook still deferred. The cause was a **livelock**, and it came down to ordering:

The gate's self-identity guard fails closed while its own module handle is unknown, so it refuses to hand back a module it cannot prove isn't itself. That handle was recorded on a worker thread — which cannot run until the loader lock is released. In the window before it did, every controller query re-loaded the real `System32` XInput from scratch, was rejected as possibly-us, and cached nothing. SDL probes four controller slots and retries, so that became a burst of full loader transactions on Steam's own startup thread, starving the very lock the worker needed in order to end the window. Nothing inside the process could break the cycle.

Two device observations named it as a livelock rather than a deadlock: a warm second start always worked (the module is in Windows' standby list by then, so each repeated load is fast enough that the worker wins the gap), and **holding the stick up through startup also let Steam come up** — input arriving from outside satisfied Steam's controller enumeration by a path that wasn't the failing probe, which stopped the retry burst.

The fix is one line: record the handle in `DllMain`, from the `HINSTANCE` the loader has already handed us. It costs nothing and adds no loader call. A 100 % failure rate became zero in ten consecutive boots.

The lesson generalizes beyond this project: **a proxy DLL runs during its host's startup, not after it.** Anything it does at load competes with the loader, and "do nothing until asked" is the only safe default.

The rules that make it safe (encoded in `Core/SteamInputBlocker.cs`):

- **Scoped to the overlay/taskbar lifetime.** Acquired before a focused WSGM surface opens, released after the last one closes — never held while the user is actually in Big Picture or a game.
- **Crash-proof by construction.** The lease is an open named-pipe connection; if WSGM dies, Windows closes the pipe and the gate releases itself. No recovery path has to remember to clean it up.
- **Release requests controller rediscovery** from Steam, so the pad hands straight back.
- **Failures fail open.** No resident payload — Steam Input management switched off, or Steam not restarted since deployment — means there is simply nothing to connect to, and the surface opens unblocked rather than not opening.

A **Steam Input management** toggle (Settings → Steam) owns the whole feature. Off parks the file and leaves Steam's directory alone.

### The per-game Input Block

The same machinery has a user-facing sibling. `WSGM.Launch.exe --input-lease -- %command%` wraps a single game and holds a lease for exactly as long as that game's process tree lives, for titles that double-input or fight Steam Input's remapping. Steam takes the pad back the moment the game exits.

There are two lease modes, and they differ only in delivery: `--input-lease` connects to the resident proxy and never injects, while `--input-lease-inject` injects and is the only route in the shipped product that can. The Tools tab picks between them from the Steam Input management setting **at apply time**, so the value a game carries always names the route it will actually take.

Without de-elevation in play, the wrapper hands the launch to the native library, which starts the game suspended, assigns it to a Windows job object and resumes it — so a launcher that spawns the real game and exits still keeps the lease open for the thing you actually care about.

You do not paste this yourself — WSGM writes it into Steam for you (§21).

---

## 5. The quick-access overlay

A Steam-QAM-style panel slides in from the right edge (`Overlay/`), leaving the game visible. Opened by gamepad chord, keyboard hotkey, or touch edge-swipe.

### Three tabs, and the shoulder buttons that cycle them

Earlier versions listed every action flat. The panel now carries a tab strip under its header (`Overlay/OverlayWindow.axaml`) with three groups: **Session** (Big Picture, desktop mode, leave Big Picture, quit Steam), **Tools** (Settings, Task Manager, and the in-place sub-views of §22 — the tab builder, card manager, artwork changer, launch-fix picker and card formatter) and **Power** (the keep-awake control and idle timeouts of §24, standby, hibernate, restart and shut down, with the four power actions in a section of their own so they do not read as a continuation of the timeout rows above them). Four mechanics are worth naming, because each of them is a rule the rest of the UI follows too:

- The three panels are **always alive** and toggled by visibility — never rebuilt on selection. A rebuild would destroy the button sitting under the gamepad cursor, the same reason the taskbar reconciles its tiles in place (§6).
- **LB/RB cycle the tabs, wrapping at both ends.** They arrive as two optional callbacks on `Input/GamepadNavigation.cs` (`tabPrevious`/`tabNext`), so the shoulder buttons stay unhandled in any window that does not wire them. Button events are edge-triggered, so one physical press is exactly one tab step.
- **The panel always reopens on Session.** The reset hangs off window activation, which covers both a fresh open and a re-summon (hotkey or swipe) of a panel still standing on another tab.
- **A tab switch lands focus on the new tab's first row.** Without it, the next D-pad press falls back to the window's first focusable element — the header's close button, which is not what the user was reaching for.

### Focus model

The overlay **takes focus deliberately**, Game-Bar-style — the game stops receiving input while the panel is open. This is only viable _because of the Steam Input Lease_ (§4): with the lease held, the pad remains readable even though a non-game window has focus. Without it this design is impossible — that's the dependency chain that makes everything hang together.

On dismissal, focus restore is strictly gated: the overlay calls back the window that was foreground when it opened (exclusive-fullscreen games sit minimized after losing focus) **only** when no overlay action redirected focus elsewhere and only in game mode. App-switching from the overlay depends on the switched-to window _staying_ foreground, so every focus-redirecting action suppresses the restore. Mode-switch buttons are ignored while an Explorer transition is already in progress (§2) — the state they'd act on is in flux.

### The Avalonia touch-promotion bug (ghost clicks)

Root-caused in Avalonia's source: Avalonia never marks touch raw input as handled, so `WM_POINTER` falls through to `DefWindowProc`, which **promotes the tap into a synthesized mouse click delivered _after_ the tap**. If the tap closed the overlay, the ghost click lands on whatever was underneath — pressing buttons in your game.

Two defenses, both mandatory:

1. Every touch-facing window installs a WndProc hook that eats mouse messages tagged with the touch-synthesis signature (`GetMessageExtraInfo() & 0xFFFFFF00 == 0xFF515700`, the documented `MI_WP_SIGNATURE`). Real mouse input passes untouched.
2. Window `Close()` is **deferred by 150 ms** after a dismissing tap — the window must still exist when the promoted message arrives so the eater can consume it.

### Tap-outside dismissal

Dismiss-on-deactivate is the obvious implementation and it's wrong here: app-cycling deactivates the panel while it must stay open. Instead, tap-outside is detected by **observing** the raw touch stream (§7) and hit-testing contact points against the panel rectangle — no focus semantics involved.

### DPI across mode switches

Game mode forces 100 % display scaling while the desktop typically runs 125–200 % (§9), so WSGM's surfaces upscale themselves to the desktop DPI to stay touchable. _Device-learned:_ the scale factor must come from **the window's own DPI** (`DesktopScaling`), not from Avalonia's screens cache — that cache only refreshes when an Avalonia window is alive to receive the display-change message, and during a mode switch WSGM is headless. The stale cache made the overlay keep its desktop size after returning to game mode.

### One accent, every surface

The UI accent colour is user-configurable (`Themes/AccentPalette.cs`), and applying it is two things at once: FluentAvalonia's `CustomAccentColor` is set so the theme regenerates its own shade ramp, and WSGM's `Hc*` accent tokens are shadowed in `Application.Resources`, which every `DynamicResource` consumer re-resolves live. It is applied in three places — at application start, before any window exists, so every mode paints the right colour from the first frame; when Settings saves; and from the shell's `config.json` watcher, so saving from a Settings window recolours the running shell's panel and taskbar without a restart.

Two details that are not cosmetic. The accent is forced fully opaque, because a translucent global accent is never composited as authored anyway and a low alpha would corrupt the next decision. And the **foreground drawn on top of the accent is chosen by relative luminance**: black wins over white when its WCAG contrast ratio against the accent is the higher of the two, which reduces to a luminance threshold. Users pick pale accents; the labels on them have to stay readable without anyone hand-tuning a second colour.

Settings itself was rebuilt on the same idiom: five always-alive pages (System, Steam, Startup, Quick access, Appearance) behind the same bumper-cyclable tab strip, in a dense two-column layout with a status strip along the bottom. The Appearance page is where the splash editor, its full-screen preview, its theme import/export (§2) and the accent picker live.

---

## 6. The game-mode taskbar and the tray host

A bottom-edge swipe in game mode slides up a full-width bar spanning the primary display's bottom edge (`Overlay/TaskbarWindow.axaml`, `Shell/TrayHost.cs`). Three zones: a **WSGM button** on the left that opens quick access; the **open-window tiles** in the middle (fixed 44 px, an accent underline under the active window, dimmed while it is minimized), starting right after that button and staying put as windows come and go; and a **status cluster** on the right — tray icons, Wi-Fi, Bluetooth, battery, and the clock over the date.

Two pieces make this work in a session without Explorer:

- **WSGM hosts its own `Shell_TrayWnd`.** `Shell_NotifyIcon` finds "the tray" by window class name — game mode has no Explorer taskbar, so without a stand-in, apps that close to the tray simply lose their icons. `TrayHost` registers a window class literally named `Shell_TrayWnd` (plus the `TrayNotifyWnd` child), parses the `WM_COPYDATA` wire format, and broadcasts `TaskbarCreated` so running apps re-register their icons.
- **The UIPI gate:** WSGM usually runs elevated (§8), and an _unelevated_ app's `Shell_NotifyIcon` message is silently dropped by UIPI at an elevated window — unless `ChangeWindowMessageFilterEx(WM_COPYDATA, MSGFLT_ALLOW)` is applied to the tray window. No shipped replacement shell runs elevated, so this gate is WSGM-specific and took its own device round to find.

Hard rule: WSGM's tray host and Explorer's taskbar must **never coexist** (two `Shell_TrayWnd` windows fight over `FindWindow` and icons land unpredictably). The host is destroyed before Explorer starts for desktop mode and recreated only after Explorer verifiably exited — which is precisely why §2's exit _waits_ for the processes to be gone instead of fire-and-forgetting. Tile refreshes reconcile in place; a wholesale rebuild would destroy the focused button under the gamepad cursor.

### Why both icon strips scroll

The bar's grid is `Auto,*,Auto`, and both variable-length strips are bounded inside it. That shape is a correction, not a preference.

The tile strip used to be the `Auto` column between two star columns: it was measured first and took whatever it asked for, so a session with enough open windows grew the middle zone past the bar and pushed the home button and the whole status cluster off screen — roughly 18 tiles is enough at 1280×800 logical pixels, and 1280×800 (a Steam Deck) is WSGM's supported floor, with game mode forcing 100 % scaling (§9) so nothing shrinks to make room. The two fixed zones are now measured first and the tiles live in the single star column, bounded by whatever is left; past that they scroll horizontally and keep their fixed size at every count.

The tray strip has the same problem for the same reason — its length is not WSGM's to control, because the `Shell_TrayWnd` host collects whatever the running apps decide to register — so it is bounded too, at a fraction of the bar's inner width, and scrolls inside that budget. It keeps its **own** viewport rather than sharing the tiles' one: a shared viewport would make the tray's on-screen position depend on how many windows are open, and a busy session could push the tray out of sight behind the app tiles entirely. Everything to the right of it — the radio buttons, the battery, the clock — is fixed-size and therefore always fully visible and hittable, which is the entire point of the budget. The cost is width the tile strip does not get, which the tiles absorb by scrolling, which they already do.

Controller focus is scrolled into view explicitly in both strips: `Focus(Directional)` does not raise `RequestBringIntoView` on its own, so a tile that had scrolled out of its viewport would otherwise take focus invisibly.

### What the status cluster reads

`Shell/SystemStatus.cs` feeds the right zone from a 1-second UI-thread timer: clock and date from the system clock; battery from `GetSystemPowerStatus`, with the indicator hiding itself entirely when there is no system battery or the driver reports the "unknown" markers (a desktop or DIY Steam Machine shows no battery rather than a wrong one); and Wi-Fi state from the flat `wlanapi` (`WlanOpenHandle`/`WlanEnumInterfaces`, no COM or WinRT — see §12 on the runtime). The interface list is walked over **every** record and reports connected when _any_ interface is, so a disconnected onboard adapter cannot mask a connected USB one. The Wi-Fi read runs every fifth tick: it opens a WLAN handle, and an icon tint does not need one per second. Any failure — service down, no adapter, missing DLL — degrades to "state unavailable" and a neutral button.

Those two buttons are full radio control panels now — Wi-Fi networks and Bluetooth pairing, built on a native helper that owns the WinRT/COM calls this NativeAOT process cannot make itself. That system earned its own section: §13. The status cluster also grew an **eject tile** (present only while removable storage is) and an **audio panel** — §15 and §14.

---

## 7. Touch gestures and controller input

### Touch: observation, never interception

Edge swipes are implemented with **raw input observation only**: `RegisterRawInputDevices` with `RIDEV_INPUTSINK` on the HID digitizer usage page (`Overlay/TouchSwipeMonitor.cs`), parsing contact reports with the `HidP_*` APIs. No low-level mouse/keyboard hooks (the only LL hook in the codebase exists for the few seconds of explicit shortcut recording in Settings); the digitizer stream is observed and Windows and the foreground app receive everything untouched. `RIDEV_INPUTSINK` delivers the stream without focus — the shell is a background process while a game runs.

### Controller

SDL3 (via plain-DllImport C# bindings — see §12 on AOT) owns gamepad access in a single process-wide event pump (`Input/SdlGamepads.cs`), with background events enabled so pad input flows without window focus. A UI-thread 16 ms poll produces edge-triggered button events with directional auto-repeat, plus full-state events for chord detection. **Chords are per-physical-pad** (matching Handheld Companion's semantics), with an optional hold requirement. **Gamepad navigation** drives any WSGM window: D-pad/stick moves focus through the tab order, A activates, B goes back; text boxes are skipped so focusing them can't pop the touch keyboard mid-navigation.

### Hardware volume buttons: another shell responsibility

Physical volume up/down/mute buttons work on the normal desktop because Explorer owns the shell-side handling for unclaimed multimedia commands. In game mode there is no Explorer, so WSGM registers a **shell-hook window** (game mode only) and handles `HSHELL_APPCOMMAND` volume commands against the default audio endpoint. The Core Audio COM work lives in a small native helper (`WSGM.VolumeControl.dll`) because the NativeAOT shell keeps managed COM interop disabled. The handler is deregistered before Explorer starts for desktop mode, so there is never a double volume step.

A top-center volume OSD appears for two seconds — topmost but **non-activating and click-through**, so it cannot take focus or disturb a game. The only visual gate is `SHQueryUserNotificationState`: a confirmed `QUNS_RUNNING_D3D_FULL_SCREEN` (true exclusive fullscreen) suppresses the visual; `QUNS_BUSY` must _not_ suppress it, because Big Picture and borderless-fullscreen games report it. The volume change itself is always applied.

---

## 8. Elevation, UIPI, and getting back down

**UIPI** (User Interface Privilege Isolation) is the rule that makes elevation a system-design problem: a medium-integrity process cannot send input to, inject into, or take foreground from a high-integrity one.

The reason WSGM elevates at all is **Steam**:

- **Steam Input synthesizes input.** If a game runs elevated and Steam doesn't, Steam Input's output never reaches it — UIPI silently drops it, and the pad goes dead exactly in the games that need it.
- **The Steam Overlay injects into the game process.** An unelevated Steam cannot inject into an elevated game.

Steam has no "run elevated" switch, but Windows elevation is **inherited by child processes** — an elevated WSGM yields an elevated Steam (and elevated startup apps). The same chain keeps WSGM's own overlay and raw-touch gestures alive over elevated foreground windows. WSGM also detects a Steam install marked "Run as administrator" (`RUNASADMIN` compat flag) and matches its elevation automatically.

How WSGM _gets_ elevated, in order of preference:

1. **The logon service** (§1) launches it with the user's elevated **linked token** — silent, no UAC. This is the SeTcbPrivilege exception to the rule below.
2. The in-process fallback (`Core/SelfElevation.cs`): a `runas` relaunch (one UAC prompt), with the unelevated parent staying alive as the watched process.

### The de-elevation problem

Elevated processes spawn elevated children — so an elevated WSGM starting Explorer for desktop mode would produce an **elevated Explorer, which breaks UWP**: no touch keyboard, broken store apps. Getting _down_ from elevation is genuinely hard:

- The textbook route — `GetTokenInformation(TokenLinkedToken)` → `CreateProcessAsUser` with the unelevated linked token — **fails with error 1346** from user land: it requires `SeTcbPrivilege`, which normal admin processes don't have. (The logon service _does_ have it — that's why the same token dance is legal in §1 but not here.)
- What works: a **one-shot scheduled task** (`Core/UnelevatedLauncher.cs`) with `InteractiveToken` logon and _no_ `RunLevel` — the task runs as the logged-in user at medium integrity. Gotchas: the task XML **must be UTF-16** (schtasks rejects UTF-8 XML), and never ship `/NoUACCheck` (EDR products flag it).
- Windows 11's Explorer usually **de-elevates itself** when launched elevated; WSGM verifies ~5 s after starting it and repairs via the scheduled task only if an elevated Explorer is actually present.

### The per-game de-elevation

Some games refuse to _start_ elevated at all — and they inherit elevation from Steam, which inherited it from WSGM. The fix is `WSGM.Launch.exe --deelevate -- %command%`. The elevated wrapper hands the real command to a medium-integrity child through the same scheduled-task mechanism, stays alive for the game's lifetime (so Steam's "running" state and close-from-Steam still work), and preserves the game's arguments, environment, and working directory.

Four things all had to be right for this to actually work once Steam is elevated — each was a separate device-learned failure, and only all four together make it go:

- **It must be a console app, not a windowless GUI.** A `WinExe` (no console window) launch wrapper is treated by Steam as a _game_ and gets Steam Input hooked into it, which kills it before it can even log. The wrapper is a **console subsystem** exe on purpose; the CLI window it shows is the price of not being mistaken for a game.
- **The IPC pipe must be granted to the user SID, not `CurrentUserOnly`.** The elevated parent talks to its medium child over a named pipe. .NET's `PipeOptions.CurrentUserOnly` grants the pipe to the token's _owner_ — and for an **elevated** admin that owner is `BUILTIN\Administrators`, a deny-only SID in the child's filtered medium token, so the child's connect fails "Access is denied." The pipe is created with an explicit ACL granting `WindowsIdentity.User` instead, which is enabled in both tokens.
- **The child launches the game with `__COMPAT_LAYER=RunAsInvoker`.** Many of these targets carry a `RUNASADMIN` compatibility flag or an admin-requesting manifest, and a _medium_ `CreateProcess` — which is what a de-elevated child must use — fails such a target with `ERROR_ELEVATION_REQUIRED` (740), because `CreateProcess`, unlike `ShellExecute`, cannot elevate. `RunAsInvoker` tells Windows' compatibility engine to drop the elevation requirement and run the target at the caller's (medium) integrity — which is exactly the de-elevation intent.
- **Non-Steam (custom) shortcuts need a different field.** For a normal Steam title the launch option above works. For a **custom / non-Steam shortcut**, Steam quietly ignores an exe-replacement launch option and runs the original target anyway (it even mangles the command line, so the wrapper never starts). There, the wrapper goes in the shortcut's **Target** and the real program's path in **Launch Arguments**. WSGM applies that layout for you.

Because all of this only matters when Steam is genuinely elevated, the path lay dormant for a long time — a non-elevated Steam launches the game directly and never touches the pipe or the compat layer at all.

### One wrapper, both jobs

De-elevation and the Input Block are the same executable, `WSGM.Launch.exe`, selected by flag — and they compose, because plenty of awkward titles need both:

```
"…\WSGM.Launch.exe" --deelevate --input-lease -- %command%
```

**The lease is the outer layer, and that ordering is not arbitrary.** The Steam Input gate is injected into the running `steam.exe`, which under game mode is elevated — and a medium-integrity process cannot write into an elevated one. So the lease is taken by the elevated wrapper _before_ it hands anything down to medium integrity, and released after the medium child reports that the game has exited. Reversing the two would put the injection on the wrong side of the integrity boundary and it would simply fail.

If the lease cannot be acquired, the wrapper **still launches the game** and says so in its log. A controller Steam refuses to let go of is an annoyance; a game that will not start is a broken machine.

---

## 9. Machine settings: change exactly, restore exactly

Game mode wants a few machine-level tweaks. The iron rule: **snapshot before the first write, restore the snapshot exactly, survive crashes.** Snapshots persist in `%LOCALAPPDATA%\WSGM\config.json` precisely so a recovery process can restore what a crashed session changed.

- **UAC prompts** (optional, user-consented): `ConsentPromptBehaviorAdmin` and `PromptOnSecureDesktop` set to `0` via an elevated one-shot (`--set-uac-silent` / `--restore-uac`); originals snapshotted. `EnableLUA` is read for status display but never written — UAC itself stays on. (With the logon service launching WSGM elevated, this toggle matters less than it used to, but elevated actions started _mid-session_ still benefit.)
- **Lock-on-wake** (optional): the per-scheme CONSOLELOCK power setting, AC and DC values individually snapshotted (schemes genuinely differ; a flattened restore destroys configuration), applied via `powercfg` with checked exit codes; a pre-existing policy override is snapshotted too and only deleted on restore if WSGM created it.
- **Display settings**: what began as a DPI-only override now covers resolution, refresh rate, scaling and HDR, per monitor, with separate Desktop and Game values. That is its own subject — see §23. The original DPI-only behavior survives as one of its four modes, including the crash-safe rule that made it work: scales are **persisted first, then changed**, because a crash between "set" and "save" would otherwise strand the user at 100 % forever.
- **Device posture / touch keyboard: hands off.** Earlier versions managed `ConvertibleSlateMode` and `TouchKeyboardTapInvoke` to tame the touch keyboard — that turned out to be the wrong layer entirely and is now forbidden: **Windows owns posture**, and the correct fix for game-mode touch features was letting Explorer initialize the session (§1). Current builds only carry a one-time cleanup that restores values older builds changed.

The `StartupToGamingHome = 0` guard (`GamingConfiguration` key) is still written — with Explorer as the boot shell again, the Xbox Full Screen Experience would otherwise compete for the session at sign-in. Snapshotted and restored like everything else.

---

## 10. Updates and installation

The installer (Inno Setup) now **requires administrator rights** — the logon service is machine-wide: its binary lives in Program Files (a SYSTEM-launched exe must never sit in a user-writable directory), and registering/stopping it needs the SCM. The app itself stays per-user in `%LOCALAPPDATA%\WSGM\bin`. This is a deliberate single-user-device tradeoff: run the setup from the account that uses the device.

Update ordering is load-bearing (all device-learned):

1. **Stop the service first** (`sc stop`). With the service's watchdog alive, killing WSGM mid-update looks exactly like a crash — the watchdog starts Explorer, and the post-update restart lands in desktop mode instead of game mode. Stopping the service first also frees its binary for replacement.
2. Signal the named, **manual-reset** event `Local\WSGM.ExitForUpdate` (explicit DACL: Everyone gets `EVENT_MODIFY_STATE | SYNCHRONIZE`). One `SetEvent` releases **every** WSGM instance — including elevated ones an installer could never `taskkill` — and they exit gracefully, releasing the Steam Input lease on the way out. Two lessons encoded here: auto-reset events wake exactly _one_ waiter (with shell + settings both running, one survived), and `CreateEventW` on an existing event demands `EVENT_ALL_ACCESS`, which our own restrictive DACL denies — the fallback is `OpenEventW(SYNCHRONIZE)`.
3. Wait on the shell mutex, `taskkill` stragglers, copy files, re-register the service, and restart WSGM in its previous mode (decided by a mutex check taken _before_ anything was killed).

### Quick Setup on first run

Two settings genuinely need a decision rather than a default: whether WSGM may place its controller-block file in Steam's directory (§4), and whether it may drive Steam's own front end over the CEF bridge (§16). A first-run panel asks about both **before either is applied** — nothing is written until Continue is pressed — and both stay changeable in Settings afterwards. It replaces the older welcome window, and only reappears if a future version adds a setting that likewise cannot be defaulted honestly.

Upgrading from a shell-registered version migrates automatically: setup restores the snapshotted original `Winlogon\Shell` value, and the next sign-in boots Explorer with the service taking over. Uninstall stops and deletes the service, restores every snapshot, and only then removes files.

---

## 11. Memory behavior

A resident shell is judged by its Task Manager number while a game runs. WSGM's framework baseline (Avalonia + Skia + GPU buffers + SDL) idles around 150 MB. Avalonia has no supported in-process teardown/re-init, so instead: after boot settles, and a few seconds after each overlay close, WSGM runs an aggressive compacting GC followed by `K32EmptyWorkingSet` (`Core/MemoryTrim.cs`). Device-measured: **166 MB → 1 MB** working set. Trimmed pages soft-fault back on demand; the next overlay open pays a few imperceptible milliseconds. The GC is configured for small-heap behavior (`System.GC.ConserveMemory=9`, no concurrent GC).

---

## 12. Recovery: every way out restores everything

The failure philosophy: **the user must always be able to get their desktop back**, and no WSGM crash may leave a machine-level change behind. The layers, from outermost in:

- **The service watchdog** (§1): WSGM died dirty and no Explorer exists → Explorer is started. This works even when WSGM never got far enough to defend itself.
- **Fail-open transitions** (§2): Explorer refusing to exit never yields a half game mode.
- **The crash-loop breaker** (§1): repeated boot failures disarm the game-mode boot itself.
- **`Panic()`** (any unhandled exception in shell mode): tears down the tray host, starts Explorer if absent, restores display scale, releases the lease.
- **`--restore-shell`** is the bulletproof manual escape: it runs before logging and before any UI framework init (a corrupt profile must not block it), disables the game-mode boot, restores a legacy shell registration if one exists, starts Explorer, and restores saved display scales.
- The Steam Input lease needs no cleanup path at all — it's pipe-backed and dies with the process (§4).
- Corrupt `config.json` is preserved as `config.bad.json` rather than silently overwritten — it contains the snapshots recovery depends on.

And underpinning all of it: **the log file is the test harness.** Real testing happens on a device the developer doesn't have physical access to, via pasted `%LOCALAPPDATA%\WSGM\wsgm.log` (and `%ProgramData%\WSGM\wsgm-service.log`) files. Every decision path logs a distinctive line (`Requesting orderly Explorer exit (pid …)`, `Steam Input lease acquired/released`, `Explorer readiness: … settling …`, `Memory trimmed (...): X -> Y MB`, `Tray host created (… WM_COPYDATA filter …)`, …) — if a behavior can't be diagnosed from a pasted log, it can't be maintained.

### A note on the runtime

WSGM ships as a **NativeAOT** single executable (plus native sibling DLLs): no .NET install required, fast cold start, small footprint. That choice constrains everything else — P/Invoke via `LibraryImport` with blittable types only, **no COM interop** (hence the native volume helper), no reflection-dependent packages, and SDL3 bindings chosen specifically for being plain DllImport. The logon service is a second, tiny NativeAOT exe built on the raw SCM API for the same reason.

---

## 13. Radio control: Wi-Fi and Bluetooth without a package manifest

The taskbar's Wi-Fi and Bluetooth buttons open real control panels (`Overlay/RadioWindow.axaml.cs`, `Shell/RadioManager.cs`). Getting there meant threading a needle: **each radio task has exactly one API that works from an unpackaged Win32 shell, and it's a different one each time.**

- **Radio power** (on/off) is WinRT-only: `Windows.Devices.Radios` is _the_ documented way to turn a radio itself off, as opposed to disabling the network adapter — and it works unpackaged (Chromium drives Bluetooth exactly this way). Two catches: enumeration returns radios only when the process architecture matches the OS (WSGM must never build AnyCPU), and `SetStateAsync` is gated by the "Allow apps to control device radios" privacy setting — reading state never is.
- **Wi-Fi scanning/joining** is Win32-only: WinRT's `WiFiAdapter.RequestAccessAsync` is documented to always return `DeniedBySystem` without a `wiFiControl` package capability, and an unpackaged shell has no manifest to declare it in. So the Wi-Fi side sits on flat `wlanapi` — the API `netsh wlan` itself uses.
- **Bluetooth discovery/pairing** is WinRT-only, and not by preference: the Win32 Bluetooth API doesn't find LE devices at all, and the venerable 32feet.NET fails three ways (its `PowerOff` doesn't power anything off, its WinRT path needs a `CoreWindow` that doesn't exist under Avalonia, and its confirm handler auto-accepts pairings without asking).

The NativeAOT shell keeps COM/WinRT interop disabled (§12), so all of this lives in a **native Rust helper** (`native/Radio/` → `WSGM.Radio.dll`) behind a flat C ABI — the `windows` crate, not `windows-sys`, because only the former has WinRT support. The managed side is pure `LibraryImport` with hand-decoded records from documented byte offsets, which keeps the AOT publish free of marshalling and makes the layouts unit-testable from synthetic buffers.

### The pairing bug that survives a process restart

The single nastiest device-verified finding in the codebase: **completing a Bluetooth pairing deferral from an STA thread returns S_OK and hangs the Windows Device Association Service system-wide.** The ceremony never finishes, and every later pairing attempt for that device fails with `OperationAlreadyInProgress` — _surviving WSGM restarts and radio toggles, until reboot_. (Chromium's `bluetooth_pairing_winrt.cc` documents the same quirk.) Avalonia's UI thread is an STA, so the helper answers every ceremony on its own MTA worker thread, and a timed-out pairing **cancels the OS-side operation** rather than abandoning it — an abandoned `PairAsync` keeps running inside the service, where it outlives the process that started it.

More pairing rules encoded the hard way: the offered ceremony set is `ConfirmOnly | ProvidePin | ConfirmPinMatch` — deliberately _not_ `DisplayPin` together with `ProvidePin`, because Windows then picks DisplayPin and the pairing fails (a retry offers DisplayPin alone for the keyboards that need it). Rejection is expressed by completing the deferral _without_ accepting; there is no explicit Reject. And discovery keeps running through the whole ceremony on purpose, the way the Windows applet does it — stopping the watcher before `PairAsync` made every attempt fail instantly.

### Enumeration is expensive; watchers are not

`GetRadiosAsync` walks every radio driver on the machine and costs _seconds_ on some hardware — repeating it per status tick made the panel take ten seconds to show anything. The radio _objects_ are cached for 30 s (only the lookup — cached objects keep answering `State()` after a second adapter appears, so trusting them forever loses the new radio), and state aggregates across **all** radios of a kind with On > Off > Disabled precedence — a handheld with built-in Bluetooth plus a USB adapter has two, and picking one made the tile flip between polls. Device _discovery_ is push, not poll: the blocking Bluetooth enumeration takes ~30 s to first result, a `DeviceWatcher` reports the first device in about 10 ms. One AQS subtlety with teeth: the filters query `System.Devices.Aep.*` properties, which only exist on association endpoints — the plain `FindAllAsync` overload searches device _interfaces_ and silently returns nothing.

### Joining a Wi-Fi network is a minefield

`wlanapi` will happily install a profile that can never connect, so the connect path is defensive at every step: profiles are authored per what the AP _advertises_, not preference-ordered (a WPA2/AES profile authored for a WPA/TKIP network installs cleanly and never connects); profile names are de-conflicted by reading each existing profile's XML (Windows silently creates "⟨SSID⟩ 2" on a name clash, and a connect keyed on the SSID then matches nothing); profiles are written **all-user** (`dwFlags = 0`), because a user-scope profile fails `WlanConnect` with `PmVerifyProfileAccess` and is invisible to the normal Windows network list; the connect-verdict watcher is armed _before_ `WlanConnect`, whose return only means the request was accepted; and rollback only ever deletes profiles this call authored — the user's stored credentials are not ours to delete. Networks are identified by raw SSID bytes (the text form is lossy), and an ambiguous match refuses rather than handing the typed password to an access point the user never selected. On Windows 11 24H2+, a denied Wi-Fi scan (`ERROR_ACCESS_DENIED`) means the **location-consent gate**, and the panel says so — it is not a permissions problem elevation can solve. The consent store under `CapabilityAccessManager` is read as a diagnostic only, never as a predicate: a test machine read `radios = Deny` while `RequestAccessAsync` still returned `Allowed`.

Because the only test device is reachable through pasted logs, the system ships **two probes**: `WSGM.RadioProbe.exe` (Rust, read-only by default — the pairing probe _declines_ every ceremony question, proving the prompt path works without changing the machine) and `--radio-probe` in WSGM itself, which tests the one thing the Rust probe can't: whether the managed binding and its NativeAOT callbacks survive the AOT publish, elevated, in a session with no Explorer.

---

## 14. Audio: endpoints, the OSD, and an 80-millisecond blob

§7 covers _why_ WSGM handles the volume keys in game mode (no Explorer, no shell handler). The audio system around that grew into its own surface (`Shell/AudioManager.cs`, `Overlay/AudioWindow.axaml.cs`, `native/VolumeControl/` → `WSGM.VolumeControl.dll`):

- The native helper owns every Core Audio COM call (`IMMDeviceEnumerator`, `IAudioEndpointVolume`) — and, for **switching the default output/input device**, a hand-declared `IPolicyConfig` vtable: the undocumented-but-stable shell-facing interface the Windows sound UI itself uses. A switch sets all three roles (console, multimedia, communications) in order. The ABI is guarded by a `static_assert` on the record size so a mismatched DLL fails the build, not the user.
- Volume steps use the endpoint's own step table (`VolumeStepUp/Down`), not a hardcoded percentage.
- The manager polls volume every second but **enumerates endpoints only every fifth tick** — volume is cheap, enumeration is not — and reconciles rows in place so a periodic refresh cannot destroy an open combo box under the gamepad cursor. Revision tokens make sure a stale snapshot can never overwrite a slider the user just moved, and a coalescing single worker means a dragged slider never queues N native calls.
- The **feedback cue** is an 80 ms synthesized two-tone "blob" (winmm `waveOut`, faded at both ends so repeated ticks never click) — deliberately not a wav asset and deliberately _non-blocking_: if the prewarmed stream isn't ready, the cue is dropped and the volume command stays instant. A `WAVE_MAPPER` stream stays glued to the endpoint it opened against, so the stream is rebuilt whenever the default endpoint changes — including changes made _outside_ WSGM, which the enumeration tick detects.

---

## 15. Safe Eject: two kinds of removable, two very different ejects

Explorer's "Safely Remove Hardware" tray icon does not exist in game mode — and WSGM's whole reason to exist is card switchers pulling game libraries. `Shell/RemovableDriveManager.cs` + `Interop/NativeStorage.cs` (cfgmgr32/kernel32 only — no COM, no WMI, NativeAOT-legal; devnode discovery via the cfgmgr32 interface list rather than SetupAPI's variable-size detail structs, decoded by span readers that are unit-testable from synthetic buffers).

The load-bearing distinction is **what kind of removable something is**, read from `IOCTL_STORAGE_GET_HOTPLUG_INFO`:

- **Hot-pluggable device** (USB stick, USB HDD/SSD) → PnP device eject: `CM_Request_Device_EjectW`, aimed by walking up to four devnode ancestors for one with `CM_DEVCAP_REMOVABLE` — for USB storage that is the USB device _above_ the USBSTOR disk, and ejecting the disk node itself commonly fails. One row per **device**, because the eject takes every partition at once and per-partition rows would invite a doomed second try.
- **Removable media in a non-removable device** (microSD in a built-in reader) → media-level sequence: `FSCTL_LOCK_VOLUME` → `FSCTL_DISMOUNT_VOLUME` → eject-media, one row per **volume** (a multi-slot reader ejects each card on its own). The lock _is_ the open-files check. The final motorized-eject IOCTL is best-effort — most readers have none — the lock and dismount are what makes the card safe to pull. **A device-level eject here would disable the reader itself until reboot** — this is why the classification exists.

Vetoes are first-class: three retries at 500 ms clear transient holders (the indexer, Defender), and a persistent veto is _named_ — the vetoing module or service goes straight into the row's message. Device-verified while building the card systems: **Steam holds no idle handles on library volumes** — eject vetoes appear only during an active download or install, so "a running game or an active Steam download may have files open" is the honest generic message. One self-inflicted veto had to be designed away: WSGM's own card watcher holds directory handles on the cards (§19), and `FSCTL_LOCK_VOLUME` fails while _any_ other handle is open — the watcher stands down before every eject and every format.

Idle cost is controlled by a **2-second signature poll**: a cheap fingerprint (letter + drive type + readiness per drive) decides whether the expensive enumeration — which opens device handles — runs at all. The fingerprint catches arrivals, removals, _and_ a card slipped into an already-present reader slot (same letter, readiness flips). System-disk exclusion is belt and braces: an internal disk already fails the hotplug classification, but a **USB-attached boot drive would not** — so whatever Windows and WSGM run from is resolved to disk numbers and excluded before classification, and the Format flow (§17) reuses the same exclusion.

---

## 16. The Steam CEF bridge: driving the client through its own front end

Everything in §17–§21 rides on one discovery: **Steam's UI is Chromium, and Chromium has a devtools protocol.** When `<SteamDir>\.cef-enable-remote-debugging` exists (an empty marker file; WSGM writes it before cold-starting Steam), the client opens a CDP endpoint on `127.0.0.1:8080`. `Runtime.evaluate` against the right target lets WSGM call **Steam's own client API** — `SteamClient.InstallFolder.*`, `SteamClient.Apps.*`, `collectionStore`, `appStore` — so every mutation below is something Steam does to itself, on its own thread, with its own locking. That is the version-proof alternative to the two things that do _not_ work (§17).

Mechanics that took real debugging (`Core/SteamCef.cs`):

- **Two very different targets.** `SharedJSContext` is Steam's headless brain — the stores live there, but it has an **empty DOM**. The visible Big Picture window is where the DOM (and anything the user can see) lives. Injecting UI into `SharedJSContext` silently does nothing; asking the visible window for `collectionStore` throws. Every call in WSGM is explicit about which side it needs. The visible window is matched by _shape_, not title — a `page`-type target whose URL carries the window `createflags` but neither `openerid` (submenus) nor `browserviewpopup` (QuickAccess/toasts) — because the title is localized ("Big-Picture-Modus" on a German system).
- **The port is a trust boundary.** Before connecting, WSGM verifies the listener on port 8080 actually belongs to a `steam`/`steamwebhelper` process — reading the TCP table via `GetExtendedTcpTable` (`Interop/NativeTcp.cs`), preferring a loopback listener over a wildcard one so a local squatter can't sit in front of Steam's own socket. The first implementation parsed `netstat` output and matched the literal `LISTENING` — which **never matches on a localized Windows** (German prints `ABHÖREN`) and silently killed the whole integration. The binary table has no locale. The debugger URL Steam returns is validated too: `ws:`/`wss:`, loopback host, same port.
- **Values are JSON-encoded into the JS, always.** A raw Windows path interpolated into an expression loses its backslashes and Steam rejects it as `NotWritableFolder`; a game title containing a quote would end the string literal early. `SteamCef.JsString` wraps `JsonEncodedText` and every call site uses it (device-verified the hard way).
- **Three failure states, kept distinct**: the port is unreachable (Steam closed / flag missing), the evaluation threw inside Steam, or the call succeeded with a result. Collapsing the first two produces "Steam isn't reachable" messages for what is actually a script bug — the result type (`CefEvalResult`) carries reachability separately from the value.
- **Concurrent CDP clients are fine** (device-verified): CSSLoader-Desktop can stay attached while WSGM works. Everything WSGM leaves inside Steam's pages is namespaced under `window.__wsgm`, and nothing is ever appended to `document.head` (CSSLoader's territory) — coexistence by construction.

---

## 17. Steam libraries: add, format, and the identity rule

### Adding a library to the _running_ client

The obvious in-process route — resolving `CApplicationManager::AddLibraryFolder` inside `steamclient64.dll` and calling it from an injected thread — **destroys the library list** (device-verified: it cleared and rebuilt Steam's library array without Steam's lock, dropped two registered drives, and persisted the loss). That approach is abandoned, permanently.

What ships instead (`Core/SteamCdp.cs`): `SteamClient.InstallFolder.AddInstallFolder(path)` over the CEF bridge. Steam adopts, persists, mounts and scans the folder itself — no restart, no offsets, no risk of tearing its internal state. `DriveAlreadyHasLibrary` comes back as "already present", not an error, because Steam enforces one library per drive. When Steam is _closed_, `Shell/SteamLibraryVdf.cs` splices a registration block into `config\libraryfolders.vdf` instead — **byte-exactly**: UTF-8 without BOM, LF-only line endings even on Windows, one tab per nesting level, two tabs between key and value, field order matching what Steam writes. Existing bytes are never reserialized, only inspected line-wise and spliced; Steam rewrites this file on exit, so the closed-Steam path re-checks `Steam.IsRunning` right before the atomic replace.

### The identity rule: contentid, never path, never letter

Two facts force the entire design:

1. **The card reader keeps one drive letter, always.** Emulator front-ends store absolute ROM and config paths on the card; a format that hands the card a new letter breaks every one of them. WSGM's format flow captures the current letter and tells diskpart `assign letter=<X>` explicitly — and _fails loudly_ if Windows could not give the letter back, rather than quietly leaving the card somewhere else.
2. **Steam permits several registered libraries at one path** — it keys install folders by folder path and never deduplicates them. Each carries its own `contentid` (the random unsigned 64-bit identity in the card's `libraryfolder.vdf` marker and its config entry). Combined with rule 1, duplicate paths are not an edge case — they are the _normal_ state once two cards have passed through one reader.

   That permissiveness is not a feature to lean on, it is a trap, and it produced one of the more confusing bugs in the project: **a freshly formatted card showed the previous card's games, at the new card's capacity.** Pull a card and its registration stays behind, unmounted, still holding the app list and size it had when it was last seen. `AddInstallFolder` for that same path does not adopt or replace it — it _appends_, leaving two entries at one path. Ejecting never cleared it, because the phantom was never tied to the card in the first place; only restarting Steam did, by rebuilding the list from disk.

   Three measurements shape the fix. `RefreshFolders()` does **not** deduplicate. A second add at a path whose registration is currently mounted is refused with `NotWritableFolder` — not `DriveAlreadyHasLibrary` — even when the folder is plainly writable, so that error means "already registered" here. And a registration stays flagged mounted with zero capacity when its folder is deleted while the volume is still present, which means **mounted does not prove a registration is current**. WSGM therefore purges same-path registrations before adding, removes _every_ match rather than the first, and prefers the mounted entry when relabelling, since a phantom sorts ahead of the live one.

Therefore every lookup, removal, relabel and dedup is keyed by `contentid`. Where Steam's own live API only accepts a path or folder index (`RemoveInstallFolder`, `SetFolderLabel`), the contentid selects its registered path first, and if more than one registration shares that path the operation **refuses** instead of guessing — the ambiguous case waits for a closed-Steam edit that can select precisely.

### Formatting a card or drive (`Shell/SdFormatManager.cs`)

The flow is erase → format → TRIM → register, but most of the code is about what happens _around_ diskpart:

- **Target verification is paranoid**: system disks are excluded up front (§15's shared exclusion), the disk is re-opened and its size and bus type compared against what was listed (a swapped card between listing and confirming must not be erased), and hotplug classification must still say removable.
- **The diskpart script is written with a random file name, ACL-tightened, and executed by an elevated diskpart** — a fixed name in a user-writable directory would be a classic TOCTOU target.
- **Pre-format cleanup removes the card's existing Steam registration first** — by contentid, live via the bridge or from the vdf when Steam is closed — because erasing the manifests while Steam still holds the registration leaves ghost entries of every installed game. An identity gate above both paths verifies the registration actually points at the card being formatted: a card carrying a _cloned_ marker must not de-register an internal library. If any later step fails, a compensation step re-registers the removed library — but only if the card's marker still exists, i.e. the erase never actually happened.
- **A fresh format gets a fresh contentid** (random in [1, 2^63)), written to the new marker and the config entry alike, and the old card's tracking record is retired.
- **TRIM afterwards**: a freshly formatted card is almost entirely free space, and telling the flash controller so measurably restores SD write speed. Best-effort — a reader that does not pass TRIM just logs.

**The format is three diskpart runs, not one**, and that is device-observed rather than defensive. Cleaning the disk and creating the partition, then _waiting for the new partition's volume to appear_, then formatting and assigning, are separate steps because a single script that runs `format` straight after `create partition` fails with "no volume selected" whenever the volume manager surfaces the volume more slowly than diskpart moves on. A 512 GB card in the Claw's reader lost that race every time while a 256 GB card in the same reader won it — which is exactly the shape of bug that looks like "big cards don't work" until you time it.

---

## 18. Library tabs: injecting into Steam's own tab strip

The goal: user-defined tabs — filter-driven, plus one per memory card — rendered **inside Steam's library UI**, indistinguishable from Steam's own.

**The wrong model, fully removed** (device-verified): Steam _collections_. Collections render under the "Collections" tab, never as top-strip tabs — a collection-backed implementation shipped briefly and looked nothing like the goal. The one-time cleanup that deletes those legacy collections is all that remains of it.

The shipped mechanism (`Core/SteamLibraryTabs.cs`) replicates what TabMaster does on SteamOS, without Decky:

1. **Capture webpack.** A resident script pushes a fake chunk into `window.webpackChunksteamui` to obtain `__webpack_require__`, then walks the loaded module cache looking for React (the module exposing `createElement` + `useMemo` + `version`).
2. **Hijack the dispatcher slot.** `React.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE.H` holds React's current internal dispatcher; the script wraps it so every `useMemo` **result** flows through a patch function.
3. **Patch the tab array.** The library's tab list is recognized inside those memo results by its shape (a tab with `id === 'AllGames'`); WSGM's tabs are appended to it. Each injected tab is a **fake in-memory collection** — a plain object exposing exactly the fields Steam's grid component reads — so Steam renders the tab's contents through its _own_ grid, with its own sorting and details. No real collection is created; nothing is persisted inside Steam.
4. **Membership is computed by WSGM**, not by Steam: each custom tab's filter tree (installed state, platform, regex on titles, release/played dates, size on disk, tags, collections, white/blacklists, card contents — nested under AND/OR groups) compiles to a JavaScript predicate that runs once per sync inside `SharedJSContext` over the app store, returning app-id sets. User-authored regexes pass a safety gate first — a static reject for nested quantifiers plus timeout probes across several alphabets — because a catastrophic pattern would otherwise freeze Steam's whole front end, persistently, on every sync.

Resident-script hygiene, learned the hard way: everything lives under `window.__wsgm`; installs are **version-gated**, not merely sentinel-guarded — a running Steam session keeps whatever observer was injected into it, so after a WSGM upgrade the sentinel alone would leave the _old_ code running until Steam restarts. A version mismatch disconnects the old instance and installs the new one.

---

## 19. Memory cards: identity, badge, and staying fresh

### The card model

A card _is_ its contentid (§17). `Shell/LibraryTabManager.cs` scans mounted external volumes for `<X>:\SteamLibrary\libraryfolder.vdf`, reads the identity, and reconciles a tracked-card database in `config.json`: games (from the `appmanifest_*.acf` files) are remembered **while the card is ejected**, so its tab and game list survive unplugging — MicroSDeck's model, rebuilt for Windows. External SSDs and HDDs count too: Windows reports them as `DriveType.Fixed`, so the scan accepts Fixed _and_ Removable and classifies by the storage stack's hotplug info instead (§15) — and it must open the physical disk with **query access only**, because `GENERIC_READ` on `\\.\PhysicalDriveN` requires elevation the desktop-launched process doesn't have, and every disk would silently vanish.

### Two-way rename sync

A card's name lives in three places: WSGM's tab, Steam's library label, and the Windows volume label. Renaming in the Card Manager pushes to all three (live `SetFolderLabel` over the bridge, or byte-preserving vdf label edits when Steam is closed; volume label truncated to the filesystem's cap). Renaming inside _Steam_ flows back the other way. The sync is anchored on a stored `LastSteamLabel` — the label last seen _in agreement_ with WSGM's name — because Steam only flushes `libraryfolders.vdf` on exit: right after a live rename the file still holds the old label, and a naive "follow Steam" rule would read that stale value and revert the user's rename. Names follow Steam only while WSGM's name equals `LastSteamLabel`; a WSGM-side rename holds until Steam's file catches up.

### The in-page badge

An "On: ⟨card⟩" pill inside Steam's own UI shows when the game being viewed lives on a tracked card. Everything about it is shaped by three findings:

- **Current-game detection** (`Core/SteamPageBridge.cs`), in priority order: the **focused element's React fiber** — Big Picture keeps DOM focus on the selected control, and walking the fiber's parents finds the owning component's `props.appid` — which identifies carousel covers, game pages, and imageless non-Steam shortcuts alike (live-verified with a shortcut that had zero artwork). Fallback: the largest _wide_ library-asset image (`assets/<appid>/…`) that straddles the horizontal viewport center **and** passes `checkVisibility` — a stale, faded-out hero from the previous game is still in the DOM and must not win (live-reproduced). The SPA route in `SharedJSContext` (`/library/app/<appid>`) is a third signal for the C# side; the _visible window's_ own `location` is _stale_ and never used.
- **Re-render triggers**: a `MutationObserver` on `childList` + `src` (page navigations swap the hero image) _plus_ a 2-second interval — because a cover-flow focus change may only shuffle CSS classes and fire **neither** watched mutation, leaving a stale badge on a game with no images.
- **Boot timing**: `SharedJSContext` is ready long before the visible Big Picture window exists, so at boot the tab sync succeeds while the badge push finds no target. The sync result carries that separately (`BadgesPushed`), and the boot loop keeps retrying _just_ the badge push until the window appears. Steam restarting mid-session (a client update) re-triggers the whole sequence via a dead→alive edge on the Steam process monitor.

### Staying fresh without polling Steam

Installing a game to a card should show its badge without the user opening anything. `Shell/CardAcfWatcher.cs` watches each mounted card's `steamapps` for `appmanifest_*.acf` **file-name events only** — an install creates its manifest immediately and an uninstall deletes it, while download progress merely rewrites contents, so a multi-gigabyte download does not re-sync every few seconds. One subtlety with teeth: a `FileSystemWatcher` holds a directory handle on the card, and `FSCTL_LOCK_VOLUME` fails while _any_ other handle is open — WSGM would veto **its own** Safe Eject (§15) and its own format. Both flows stand the watcher down first; it resumes on its own reconcile cycle.

### Noticing the card itself, not just its files

Swapping a card has to reach Steam, or the library list quietly describes a card that is no longer there. `Shell/CardVolumeMonitor.cs` reconciles Steam's registrations against the card actually in the reader, on insertion and removal.

The signal is a `RegisterDeviceNotification` subscription to **`GUID_DEVINTERFACE_VOLUME`**. Two alternatives were rejected for concrete reasons. The broadcast `DBT_DEVTYP_VOLUME` message is delivered only to _top-level_ windows, and WSGM's notification window is message-only, so it would never arrive — an explicit device-interface registration does reach a message-only window. And matching a WMI `Win32_DiskDrive` model string (the approach in an earlier Playnite plugin of the maintainer's) only ever works for the one reader it was written against, quite apart from WMI being COM, which this NativeAOT process cannot use at all.

The notification arrives _before_ Windows has finished mounting and lettering the volume, so the reaction settles for a few seconds and then rescans drive letters rather than trying to resolve the reported device path back to a mount point. What it compares is the card's own marker `contentid` against the ids registered for that path — Steam's live folder API exposes no content id whatsoever, which is why the comparison reads Steam's configuration file.

Removal needs one extra piece of state, and it is worth saying why. Once the media is out, the drive letter simply disappears (probed: not "present but not ready" — gone from the drive list entirely), so the path drops out of any present-volume scan and nothing could ever conclude that a card _left_. Nor can staleness be inferred from Steam's list alone: a registered path that is currently unreachable might be an external drive or a network share the user unplugged deliberately, and purging that would throw away a library WSGM never created. So removal is driven only off paths the monitor positively identified as removable card libraries _while they were mounted_. A card that was already out when WSGM started is deliberately left alone.

---

## 20. The artwork changer

Grid, hero, logo and wide art come from SteamGridDB (the user supplies a free personal API key; none is bundled) and are applied through Steam's own client API over the bridge: `SteamClient.Apps.ClearCustomArtworkForApp` then `SetCustomArtworkForApp(appid, base64, ext, type)` — so Steam persists and renders the change live, no restart. The clear's promise resolves _before_ the clear finishes (observed in decky-steamgriddb, confirmed here), so a settle delay sits between clear and set — issuing them back-to-back races Steam against itself. Icons are the exception: Steam has no client API for them, and the modern per-app cache is versioned, so icon changes are refused rather than done wrong.

**Non-Steam shortcuts are the interesting case.** A shortcut's generated app id (≥ 2³¹ — the high bit is the marker) means nothing to SteamGridDB, so a lookup by id can only 404. The flow therefore resolves the _SGDB game_ up front: entering the changer with a shortcut auto-searches SGDB by the shortcut's name and asks the user to pick the match — once. The association is persisted (`SgdbLinks` in `config.json`), so the question is never re-asked; re-picking overwrites it. Shortcuts appear in the target list at all because the games list reads `collectionStore.allAppsCollection` and flags `BIsShortcut()` apps — the `type-games` collection Steam exposes excludes them (live-verified).

The current custom art is previewed under each slot: Steam persists applied art as predictably named files under `userdata\<account>\config\grid\` (`<id>p` grid, `<id>_hero`, `<id>_logo`, bare `<id>` wide), so the preview is plain local file reading — no network, no bridge.

---

## 21. Applying per-game launch fixes

The de-elevation and Input Block wrappers (§4, §8) used to be something you copied to the clipboard and pasted into Steam by hand. WSGM now writes them into the **running** client over the bridge, from the Tools tab, and can take them back out again.

Steam needs two different APIs for this, because it treats the two kinds of library entry differently:

- A real Steam title takes `SteamClient.Apps.SetAppLaunchOptions(appid, value)`, where `%command%` expands to the game's own command line.
- A **non-Steam shortcut** cannot use that at all — the exe-replacement launch option is ignored and the original target runs anyway (§8). There the wrapper is written into the shortcut's Target with `SetShortcutExe`, and the real program moves into its Launch Arguments with `SetShortcutLaunchOptions`.

Four things worth knowing, all confirmed against a live client:

- **Steam stores these values verbatim.** It does not add quotes, strip quotes, or touch backslashes. Its own shortcuts hold the Target _quoted_ with single backslashes (`"C:\Games\…\game.exe"`), so WSGM supplies those quotes itself. The obvious-looking shortcut of JSON-encoding the path is wrong on Windows — it doubles every backslash.
- **The change is live and durable immediately.** `shortcuts.vdf` and `localconfig.vdf` are rewritten within a second, by Steam, on its own thread. No restart, and WSGM never writes those files itself — hand-editing them is exactly the thing that _would_ need a restart.
- **Reading back is a subscription, not a getter.** `RegisterForAppDetails` calls back with the current details and again on every change, so each read wraps it in a promise with a timeout and unregisters on both paths. (`GetLaunchOptionsForApp`, despite the name, returns the launch _menu_ list.)
- **The start directory is never touched.** The game's own folder has to stay the working directory.

Because configuring a shortcut _overwrites its Target_, the original values are snapshotted into `config.json` before the write — that snapshot is the only remaining record of what the shortcut really points at, and it is what "Remove launch fixes" restores. Switching a game from one fix to another keeps the first snapshot rather than recording WSGM's own values over it.

The panel targets whatever game you are looking at, using the same current-app detection as the badge and the artwork changer (§19). If it cannot tell — you opened the panel from the library root — it asks, with a picker built on the same sub-view machinery as everything else in §22. With the Steam integration switched off, every one of these buttons falls back to copying the command, so the feature degrades instead of disappearing.

---

## 22. Overlay sub-views and the peer keyboard window

The 1.2 features live as **in-place sub-views** of the quick-access Tools tab (the tab builder, the card manager, the artwork changer, the launch-fix game picker), not popups — a Popup/Flyout would be unreachable by `GamepadNavigation`, which is scoped to the window. All of them are _self-drawing_: each navigation level rebuilds the content control, every interactive element is a `Button`, so D-pad/A/B navigation works with zero extra focus plumbing. The shared machinery — a stack of render thunks (`Navigate`/`Back`), row builders, text entry, one-shot notices — lives in a common base (`Overlay/OverlaySubView.cs`); while a sub-view is open, LB/RB tab switching is suppressed and B pops one level instead of closing the overlay.

Text entry gets its own **peer window** (`Overlay/KeyboardWindow.axaml.cs`): the sidebar is too narrow for a usable keyboard, so a separate window opens beside it and gamepad focus _crosses between the two windows at their edges_ — D-pad off the sidebar's left edge lands on the keyboard, off the keyboard's right edge lands back. Three integration rules keep it honest:

- The keyboard's bounds are part of the overlay's **tap-outside hit-testing** (§5) — otherwise the first touch on a key reads as "outside" and dismisses everything under the user's finger.
- Only **one** gamepad navigation is active at a time; the sidebar's stands down while the keyboard owns focus.
- Positioning happens **after layout settles**: the window applies its UI-scale transform on open, but `Bounds` only reflects it on the _next_ layout pass — placing it immediately used the unscaled size and put the window in the wrong place at any scale other than 100 %. It repositions again on `SizeChanged`, right-aligned against the sidebar so the focus-crossing edge stays adjacent even when space runs out.

---

## 23. Display profiles: resolution, refresh rate, DPI and HDR

Early versions could only force 100 % DPI. Display management now covers **resolution, refresh rate, scaling and HDR**, per monitor, with **separate values for Desktop and Game mode** (`Core/DisplayProfiles.cs`, `Core/DisplayScale.cs`).

Four mutually exclusive modes, because these are genuinely different intentions and blending them produced surprises:

- **Off** — WSGM never touches display settings.
- **DPI only** — the original behavior, including its crash-safe restore path.
- **Automatic profiles** — remembers what was last used in each mode and restores it on the next switch.
- **Fixed profiles** — applies exactly the values configured per monitor.

The subtle one is **automatic**. It captures _only at the moment of a Desktop/Game transition_, never continuously — because an exclusive-fullscreen game changes the display mode while it runs, and a continuous capture would quietly adopt that temporary mode as the user's saved preference. Capture-at-the-boundary is the difference between "remembers your setup" and "slowly rewrites it".

Profiles are keyed by **stable monitor device identity**, with the current GDI source name retained only for applying the change, so a display keeps its settings across docking and re-cabling rather than following whichever port it happened to be on.

**HDR** goes through DisplayConfig advanced-color get/set packets aimed at the path _target_, not its GDI source. It is offered only when the currently active target reports advanced-color support, and — this is the part that matters — a persisted HDR flag is never applied to a display that currently reports no support. A profile saved on a display that used to support it must not force it onto one that does not.

Recovery follows §12's rule: panic and uninstall paths apply the last known **Desktop** profile without first capturing the possibly half-torn-down current mode, and a pending DPI-only snapshot is restored even if display management has since been switched Off.

---

## 24. Power: keeping the device awake, and letting the screen go dark

A handheld's power behavior is the difference between "downloads finish overnight" and "I came back to 4 %". Three related systems, all on the quick-access **Power** tab.

### Keep-awake, and why it is the whole feature

Research-settled, and worth stating plainly because it disappoints people: **downloads during real Modern Standby sleep are impossible for a Win32 application.** The Desktop Activity Moderator suspends every desktop process on sleep entry and there is no opt-out. So the achievable thing is not "download while asleep" — it is "don't fall asleep", which is the same model Valve ships as SteamOS's Display-Off Downloads.

WSGM holds a Windows power request (`PowerCreateRequest` + `PowerRequestSystemRequired`, `Core/WakeLock.cs`). The display still times out and goes dark; Wi-Fi and Steam keep running. Windows' documented limits apply and are not worked around: indefinite on AC, while on battery the OS force-terminates the request roughly five minutes after the sleep timeout expires, and the power button always wins.

There are **two independent holds**, each its own request so `powercfg /requests` attributes them correctly:

- A **manual toggle**, a three-state cycle: off → standby lock → standby _and_ display lock. The third state holds a separate `PowerRequestDisplayRequired`, acquired before the previous one is released so a step never opens a gap.
- An **automatic download hold**. `Shell/KeepAwakeService.cs` polls Steam's own download overview over the CEF bridge every 30 seconds. Two details were found the hard way: the Windows client's active state string is `Downloading`, not the `Updating` that Linux-side documentation describes; and release is debounced over two consecutive inactive polls so gaps between queued items do not flap the hold. An unreachable poll counts as _inactive_, so a dead Steam can never pin the device awake indefinitely.

### Knowing what is actually holding the machine awake

The keep-awake row carries an indicator dot — green free, yellow standby-blocked, red display-pinned, grey unknown — and below it a **"What's keeping this awake"** sub-view listing every requester on the system, grouped so that thirty identical Steam requests read as `steam.exe ×30`, with caller kind, pid, path and reason string.

This reads the undocumented `NtPowerInformation(GetPowerRequestList)` directly against `ntdll`, because the documented wrapper rejects that information class. The decoders are bounds-checked ports from WakeWatch (the maintainer's tray tool, same colour vocabulary deliberately), and the governing rule is that **any structural surprise yields grey "unknown", never a false all-clear** — a wrong "nothing is holding this awake" is worse than admitting ignorance. It needs elevation; denied reads say so rather than showing an empty list. Unlike the summary line, the full list deliberately does _not_ hide WSGM's own request: the row above already explains WSGM's holds, and a list answering "what is holding this awake" must not omit an answer.

The tab also carries four **idle-timeout rows** (screen-off and standby, on battery and plugged in) that cycle presets through the flat powrprof value-index API rather than parsing `powercfg /q` output — the same localized-output trap that bites `netstat` parsing.

### Muting while the screen is off

Keep-awake deliberately lets the display time out while downloads continue — and Steam plays a sound on every completed download, into a dark room. So there is a companion setting (off by default): mute while the screen is off, restore when it comes back.

The signal is `RegisterPowerSettingNotification` for **`GUID_SESSION_DISPLAY_STATUS`**, which Microsoft documents as the one interactive user-mode applications must use (`GUID_CONSOLE_DISPLAY_STATE` is for services and kernel-mode; `GUID_MONITOR_POWER_ON` is the superseded legacy setting). Dimmed is _not_ treated as off — the screen is still lit in front of the user. The open question was whether that notification fires at all when a handheld's screen times out under Modern Standby. It does; device-verified.

Coming back is where the care is, because there is **no way to ask**: no user-mode API reports current display power state, so a notification is the only mechanism, and a missed one would strand the device silent. WSGM therefore listens on every signal Windows has — all three display power settings plus session unlock — with a deliberate asymmetry that is the safety rule: **only the session setting may report the screen going dark** (console state describes whichever session owns the console, so acting on its "off" would mute the wrong session after a fast user switch), while **every** source may report it coming back.

Three more rules make the restore robust, and each one is a bug that happened:

- The "we muted this" claim is cleared only after a **confirmed** unmute. Clearing it before attempting the read meant one transient failure to enumerate the audio endpoint stranded the mute permanently, with nothing left to retry.
- A failed attempt retries on a timer that runs only while the claim is outstanding.
- While muted, that timer also watches `GetLastInputInfo` against a baseline taken at mute time — keyboard, mouse or touch input means a lit screen, so the mute lifts even if the display-on notification never arrives. Note the blind spot this does not cover: it does not see gamepads or the power button.

Restore direction is fail-safe and deliberately asymmetric with muting: only state 0 mutes, while **every other value restores**, including any state Windows may add later. An unrecognized state must never be the reason a device stays silent. Only a mute WSGM applied itself is ever undone — a user who muted on purpose stays muted — and the service restores on process exit, so a normal exit while the screen is dark cannot strand the device muted. A hard kill still can, which is why the setting defaults off.

---

## 25. Sorting the download queue

Big Picture's download queue can be reordered by dragging, which is miserable on a controller and impossible in bulk. WSGM injects **Name / Size / Type** sort buttons into the header of the "Up Next" section and reorders the queue through Steam's own `SteamClient.Downloads.SetQueueIndex` (`Core/SteamDownloadSort.cs`).

Three findings were each a real failure first:

- **The buttons must be built from Steam's own `Focusable` component.** A plain DOM injection renders and clicks perfectly — and is completely invisible to Big Picture's gamepad focus tree, which is to say useless on a handheld. Building from Steam's component puts them in the focus order and gets the footer hint for free.
- **The injection point is the JSX runtime, not the component.** The section header rebuilds its own children after spreading rest props, so it can only be wrapped; and the download-list section is a MobX observer whose `render` is a non-configurable, non-writable own property on every instance, so it cannot be patched, deleted, or shadowed. Wrapping `jsx`/`jsxs` and intercepting the header element at creation is what is left. Some runtime modules re-export the same binding, so a wrapper that does not check for its own guard property ends up rendering the bar twice.
- **The component lookup has to be tight.** A loose match on "flow-children" + "onActivate" also matches three chat components, and the registry hands back a _text area_ first — which rendered a textbox into the download header.

Two behaviors are deliberate and look like bugs if you do not know why. **Size means bytes still to download**, not the total, because the queue is about what is still coming down the wire; and a freshly restarted client reports zero total for queued-but-unplanned apps, which is _unknown_, not _smallest_ — ranking those as zero is what made the first tap look like it did nothing while the second, reversed tap looked correct. Unknown-size items are parked at the end in both directions.

And the scope is the **entire** pending list — queued, unqueued and scheduled — renumbered from zero. That empties the "Scheduled" section by design: when Wi-Fi drops mid-download Steam kicks the whole queue out to unqueued and scheduled, and one tap on a sort button is how fifty entries go back in. Sorting also resumes a paused queue, because Steam reacts to a `SetQueueIndex` at the head — the same thing dragging an item to the top does in Steam's own UI.

---

## Minimum Windows version

**Supported and tested: Windows 11 (build 22000+).** The installer enforces this, and it is the only place the full stack is device-verified.

The _theoretical_ floor, derived from the APIs in use: the touch stack has existed since Windows 8, so touch is not the limiting factor. What pulls the floor up is the runtime: .NET 9 NativeAOT requires Windows 10 1607+, SDL3 officially supports Windows 10+, and the undocumented DisplayConfig DPI packets are only known-good from Windows 10 1607 onward. Two Windows 11-specific behaviors degrade on older builds: Explorer's self-de-elevation doesn't exist on Windows 10 (the scheduled-task repair carries the full load), and the Xbox `GamingConfiguration` key simply doesn't exist (harmless no-op). To be explicit: _untested_ territory — supported means Windows 11.

---

_Everything above is as shipped at the time of writing; the mechanisms marked **device-verified** are the ones that were proven the hard way on real hardware. If you're building a launcher shell, an overlay, or anything that fights Steam Input for a controller — take what you need. That's why this page exists._
