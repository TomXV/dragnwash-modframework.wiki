English | [日本語](FAQ-ja)

## For players

**Do I have to download the framework?**
Usually not. The mods that need it install it for you. See [[For players]].

**How do I know it is installed?**
The title screen shows "Drag'n Wash ModFramework &lt;version&gt;" and the number of loaded mods above the build number.

**I switched a mod off but it still runs.**
On/off takes effect the next time the game starts.

**The game crashes on Windows.**
From framework 1.3.0 a window opens after the crash and says what happened; the report stays in `BepInEx/CrashReports` ([[Crash reports]]). Also check `BepInEx/LogOutput.log`. On Windows on ARM, add `-force-d3d11` to the launch options. If a specific mod causes it, switch mods off one at a time.

**How do I open the F1 window, or turn on the Inspector?**
Turn on **Developer tools**: Options → Mods → Drag'n Wash ModFramework → Developer tools. Then F1 opens the tool window. The Inspector is not in the installers that mods ship (Drag'n Wash Localization leaves it out): copy the `BepInEx/plugins/DragNWash.ModFramework.Inspector` folder from the framework's release zip into the game's `BepInEx/plugins`. Step by step: [[Inspector]].

**The game freezes after I switch to another window and come back.**
This happens on DirectX 12 with Window Mode set to **Exclusive**, and is not caused by mods: the game's graphics code gets stuck while Windows leaves or re-enters exclusive fullscreen. Add `-force-d3d11` to the launch options (verified), or use **Fullscreen** instead of **Exclusive**. Details in [Drag'n Wash Localization's README](https://github.com/TomXV/dragnwash-localization#freeze-after-switching-windows-in-exclusive-fullscreen-windows).

**Does it work on the Steam Deck?**
Yes, with the Linux build of BepInEx. The Mods screen and the F1 window work with the controls and trackpad.

**Does it work on macOS?**
Not at the moment. BepInEx's loader (Doorstop) cannot hook the game's Unity 6.3 on macOS yet.

**Does it change my game files?**
No. BepInEx loads mods at runtime. Verifying the game files in Steam does not remove BepInEx or mods, and uninstalling mods leaves the game as it was.

**Is it official?**
No. It is an unofficial fan project, not affiliated with Gator Dragon Games.

## For mod authors

**Why must I load textures in `Awake`?**
On Direct3D 12 this Unity version can crash when a texture or font atlas is uploaded while a frame is presented (UUM-140564). See [[Assets]].

**Can I still use Harmony?**
Yes, for game code the framework does not cover. Check the target with `GameHooks.Require` first, and do not patch what the framework already hooks ([[Playing well with others]]).

**Will my mod break when the framework updates?**
Not within a major version. From 1.0.0 on, breaking changes to a public API only come with 2.0.0, and each library versions on its own. See [CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md).

**Will my mod break when the game updates?**
Less often. The framework follows game changes for its hooks; your own patches should use `GameHooks.Require` so a missing method disables one feature instead of crashing. Checked game builds are listed in [GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md).

**Can I ship the framework with my mod?**
Yes, it is MIT licensed. Ship the release's files unchanged, and have your installer skip them when a newer version is already installed, as Drag'n Wash Localization's installers do.

**Can I use the game's text or images in my repository?**
No. Refer to dialogue by line ID, and let players provide anything that comes from the game.

**Where do I ask?**
[Issues](https://github.com/TomXV/dragnwash-modframework/issues) on GitHub.
