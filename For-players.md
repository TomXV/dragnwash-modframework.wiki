English | [日本語](For-players-ja)

## Do I need to install it?

Usually not. A mod that uses the framework puts it in with its installer (for example Drag'n Wash Localization's `Install.exe` or `install-steamdeck.sh`).

To install it by hand:

1. Install [BepInEx 5.4.23.5](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5) into the game.
2. Download `DragNWash.ModFramework-<version>.zip` from [Releases](https://github.com/TomXV/dragnwash-modframework/releases/latest) and extract it into the game folder, next to `BepInEx`.
3. Start the game.

The zip puts the plugins in `BepInEx/plugins/DragNWash.ModFramework*/` and the preloader in `BepInEx/patchers/DragNWash.ModFramework.Preloader.dll`.

## Is it installed?

The title screen shows **Drag'n Wash ModFramework &lt;version&gt;** and how many mods loaded, just above the game's build number in the bottom right corner.

## Update notices

From core 1.1.0, when a mod you have installed has a newer release, the title screen says **N updates available in Mods**, and the Mods screen tags that mod **Update** with a button that opens its release page. Only mods that name their GitHub repository are checked, each at most once a day. The framework asks GitHub's public API for the latest release and sends nothing about you, your game or your other mods; GitHub sees your IP address, as with any web page. Nothing is downloaded. To switch it off: **Mods → Drag'n Wash ModFramework → Settings → Check for updates**.

## The Mods screen

Open **Mods** from the game's **Options** screen. It works with mouse and gamepad, and on the Steam Deck (a thin white frame shows what is selected).

- **List on the left:** every BepInEx mod that loaded, including ones that do not use the framework.
  - **Library** marks a prerequisite other mods build on.
  - **Conflict** marks mods that patch the same game method as another mod. They may still work; if something breaks, start there.
  - **Online** marks mods that use the internet (core 1.2.0). Its **Internet** page says where each connects, what for, what is sent and how to turn it off. In warning colour, it means the mod connected somewhere it did not tell you about. See [[Going online]].
- **Details on the right:** description, version, authors, website, which libraries the mod uses, and which features are unavailable on this game build.
- **Settings:** a mod's BepInEx settings appear as a page you can change in game.
- **On/off:** takes effect the next time you start the game. Switching off a mod that other mods need asks you first.
- **Uninstall** (core 1.1.0 and later): press it twice and the mod is removed the next time you start the game; until then you can cancel. The framework, its libraries and BepInEx are removed with an installer instead.

## Developer tools and the F1 window

The tools for mod makers and translators (the F1 tool window with its Console and other tabs, the [[Inspector]], the [[Bridge]]) run only while **Developer tools** is on: Options → Mods → Drag'n Wash ModFramework → Developer tools. Off, none of it runs. If you only play, leave it off. The Inspector has to be installed by hand; see [[Inspector]].

## Something is wrong

1. If the game crashed, read the window that opens after it (framework 1.3.0), or the report in `BepInEx/CrashReports`: [[Crash reports]].
1. Switch mods off one at a time in the Mods screen and restart, to find which one causes it.
2. Look at `BepInEx/LogOutput.log` in the game folder. Lines with `Error` or `Exception`, and the list "Game methods patched by more than one mod", are the useful parts.
3. On Windows on ARM, add `-force-d3d11` to the game's Steam launch options (a game issue, not a mod issue).
4. Report it as an [issue](https://github.com/TomXV/dragnwash-modframework/issues) with the log and the list of mods from the Mods screen.

## Uninstalling

- **One mod:** **Options → Mods →** the mod **→ Uninstall**, or the mod's own installer. The player's data the mod lists (such as working files) stays unless you ask the installer to remove it.
- **Everything:** run the installer of any mod that uses the framework and choose **Uninstall**. Mods from 1.1.0 on ship the same shared installer, which keeps the framework while any other mod needs it and removes BepInEx only when you ask and nothing else uses it. The save history in `BepInEx/SaveHistory` is kept unless you choose otherwise.
