English | [日本語](Crash-reports-ja)

> **Experimental.** Released in core 1.3.0 (framework 1.3.0, 2026-09-19).

When the game crashes, what happened just before is usually lost: BepInEx's log stops mid-line, and Unity's crash folder has a native stack but no idea which mod was doing what. The core keeps a short record of each session and turns it into a report when the game did not exit cleanly. **Everything stays on this computer; nothing is sent anywhere.**

## Where the reports are

In the game's folder, under `BepInEx/CrashReports/`:

| What | Where |
|---|---|
| The record of the session being played | `session.log` (and `session.1.log` when a long session rolled over) |
| A report after a crash | `<date>_<time>/`, with `report.txt`, the session record and, when Unity made one, `crash.dmp` |
| A memory dump after a freeze | `<date>_<time>_hang/` |

A report is made when the game crashed, froze and was closed, or was killed. On Windows it is made as soon as the game closes (see the window below); otherwise at the next start. The log says where it is. The last ten reports are kept.

## The crash report window (Windows)

On Windows, when the game crashes or freezes, a window of its own opens as soon as the game is gone. It is drawn by Windows, not by the game, so it works however the game went down. It shows:

- **What happened**, in words: a known Direct3D 12 crash (Unity issue UUM-140564), the graphics device that stopped responding, a freeze, a stop without a crash (killed, power loss), or another crash inside Unity;
- **What you can do** about it, when there is something;
- **Details**: when, the scene, how long the session ran, the last error, the graphics, and where the report is;
- **Open report folder**, **Copy report** (copies `report.txt`, for a bug report) and **Close**.

The window speaks the language chosen in the game (English, Japanese or Chinese; with Assets 1.1.1 or later, as Drag'n Wash Localization ships), otherwise Windows' language. After a clean exit nothing appears.

It is the small program `CrashReporter.exe`, next to the core's DLL, which the core starts with the game and which waits for the game to close. It is not started under Wine or Proton (Steam Deck, Linux); there the report is written at the next start. `CrashReporter.exe --show <report folder>` opens a report again.

## Asking for help

- Attach **`report.txt`** (or paste what **Copy report** copied) to the bug report or issue. It is meant for public reports: the versions, the mods, the last notes and the native stack.
- A **memory dump** (`crash.dmp`, or the `.dmp` in a `_hang` folder) holds part of the game's memory. **Share it only privately with whoever investigates, never in a public issue.**
- Issues for the framework: [TomXV/dragnwash-modframework](https://github.com/TomXV/dragnwash-modframework/issues).

## Settings

Options → Mods → Drag'n Wash ModFramework → Settings, section **Diagnostics** (the advanced ones show after **Show advanced settings** at the top of the page):

| Setting | Config entry | Default | |
|---|---|---|---|
| **Crash reports** | `[Diagnostics] CrashReports` | on | The session record and the reports. Takes effect at the next start. |
| **Crash report window** | `[Diagnostics] CrashReporterWindow` | on | The separate window on Windows. Takes effect at the next start. |
| **Memory dump when the game freezes** | `[Diagnostics] HangDumps` | on, advanced | The freeze watchdog's dump (Windows). Needs Crash reports on. |
| **Trace GPU uploads (Direct3D 12 investigation)** | `[Diagnostics] TraceGpuUploads` | off, advanced, experimental | Adds a note for every GPU upload, for investigating. Needs Crash reports on. Takes effect at the next start. |

And in the **Direct3D 12** section: **Batch font atlas uploads (Direct3D 12)** (`[Direct3D12] BatchFontAtlasUploads`, on, advanced, takes effect at the next start); see [The Direct3D 12 crash](#the-direct3d-12-crash).

## What is recorded

`BepInEx/CrashReports/session.log`, one line per note, written and flushed at once so the last line survives a crash:

```
04:22:07.528 f18344 main scene loaded 'Wash' (Single)
04:22:07.611 f18351 main unity-error NullReferenceException: ...
04:22:09.002 f18470 main beat 16.7 ms/frame
```

- the start: framework and Unity versions, graphics API and card, screen mode, launch options; then every loaded mod with its version;
- scene loads and unloads, mod reloads, the language chosen in the game;
- Unity errors, exceptions and graphics device messages;
- a heartbeat every 10 seconds (every second while GPU uploads are traced), which shows how long after the last note the game stopped;
- notes mods add (see [For mod authors](#for-mod-authors)).

A clean exit ends the file with `END clean exit`. A long session rolls over at 4 MB, keeping the previous part as `session.1.log`.

## The report

At the next start (or, on Windows, as soon as the game closes), a `session.log` without that marker means the game did not exit cleanly. The report folder `BepInEx/CrashReports/<date>_<time>/` then gets:

- `report.txt`: when it ended, the versions and mods, the last 40 notes, and the native stack from Unity's own crash folder (`%TEMP%/<company>/<product>/Crashes/Crash_*`) when one was made within two minutes of the end;
- `session.log` (and `session.1.log` if the session rolled over);
- `crash.dmp`: Unity's own memory dump of the crash, copied from its crash folder.

The window and the next start use the same code; whichever comes first marks the record as reported, so a crash gets one report.

## Memory dumps

A dump is a snapshot of the game process: every thread's stack and the modules loaded, which a debugger (WinDbg, Visual Studio) opens with the game's PDB files (the game ships `UnityPlayer_Win64_player_mono_x64.pdb`). It answers what a log cannot: where each thread was when it went wrong.

- **Crashes**: Unity writes `crash.dmp` itself; the report keeps a copy.
- **Freezes**: Unity writes nothing when the game hangs, so a watchdog thread does. When the main thread has finished no frame for 15 seconds while the game window is in front, it writes a minidump of the process (a few MB, Windows) into `BepInEx/CrashReports/<date>_<time>_hang/` and notes it in the session record; when the game runs again, that is noted too. A game in the background is not counted: it may stop running frames on purpose. The watchdog asks Windows which window is in front, so a game that freezes the moment it comes back to the front is caught too.

## The Direct3D 12 crash

On Direct3D 12 (the default on Windows) this Unity version can crash on the render thread in `D3D12ScratchAllocator::DestroyScratch`, when a frame trims the scratch memory that GPU uploads go through (Unity issue UUM-140564). The crash reports showed that the uploads come from the font engines: a window of new text lays out dozens of labels, and each one uploaded the whole font atlas again. That was the Tool window's crash.

From core 1.3.0, on Direct3D 12 the core uploads each changed font atlas once, at the end of the frame (**Batch font atlas uploads**, on). A newly added character may be drawn blank for that one frame. Other graphics APIs are left as they are. `GameInfo.FontAtlasUploadsBatched` says when the core does it.

**Trace GPU uploads** is for finding any other upload behind a crash: it adds a note for every texture upload and creation, dynamic font and TextMeshPro atlas growth, mesh upload, asset bundle load and released GPU resource, with its size and the mod on the calling stack. It patches Unity methods and walks the stack for each, so turn it on only to investigate. If the game still crashes on Direct3D 12, `-force-d3d11` in the Steam launch options is the workaround (see [[Assets]]).

## For mod authors

```csharp
CrashReports.Note(MyPlugin.Guid, "load", $"importing {count} textures from {folder}");
```

`CrashReports.Note(ownerGuid, category, message)` adds a line to the session record. Notes are cheap and safe from any thread. Leave one before something heavy or risky, so a crash right after it points at it. Keep them short, and **never put personal data in them**: reports are meant to be attached to public bug reports.
