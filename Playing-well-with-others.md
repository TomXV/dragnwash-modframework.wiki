English | [日本語](Playing-well-with-others-ja)

The framework's first principle is that **every mod runs safely together**. This page is a short version of the rules in [GUIDE.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.md), which is the full reference.

## The rules

1. **Do not patch what the framework already hooks.** Text (`TMP_Text`), the dialogue presenters, the Options screen's settings list, `GUI.Button` and the game's cursor lock each have one shared hook. Use [[Text]], [[Dialogue]], [[Core API]] (`GameOptions`) and [[Tool window]] instead.
2. **Check before you patch.** For a game method of your own, call `GameHooks.Require` first and skip the feature when it fails ([[Core API]]).
3. **Never throw into the game.** Wrap Harmony patches in `try`/`catch` and log. Framework callbacks are already isolated: your exception is logged with your GUID and other mods keep running.
4. **Load textures, fonts and bundles at startup** on Direct3D 12 ([[Assets]]).
5. **Do not replace another mod's service.** `Services.Register` refuses a second provider; ask with `Services.TryGet` and handle it being absent.
6. **Keep game types out of your public API** if other mods build on you.
7. **Do not ship the game's files**: no assets, script text or game DLLs in your repository or releases.
8. **Keep developer features behind the developer-tools switch** (`DeveloperTools.Enabled`), off for players.
9. **Take the game's events from `GameEvents`** ([[Game events]]), so one failing handler does not stop the others.
10. **Say so before you rely on reloading** (`ModInfo.Reloadable`).
11. **Say so before you go online.** List every host in `ModInfo.Network`; send anything about the player only after they turn it on ([[Going online]]).

## What a Conflict means

After startup the core looks at every Harmony patch and finds game methods patched by more than one mod. It writes them to `BepInEx/LogOutput.log`:

```
Game methods patched by more than one mod: ...
```

and marks those mods **Conflict** on the Mods screen, naming the other mod and whether one of them may override the other. A conflict is not always a bug (two postfixes on the same method can coexist), but it is the first place to look when two mods misbehave together.

To clear it, move your patch to the framework's shared hook for that thing, or patch a different method.

## Writing a library

A library is an ordinary BepInEx plugin other mods depend on.

- Depend on the core and register with `IsLibrary = true`.
- Give it its own GUID and version and follow semantic versioning.
- Hook the game once, and let mods register into your hook with an explicit order.
- Check every patch target with `GameHooks.Require` and expose an `IsAvailable` flag.
- Run each mod's callback on its own: catch, log with the mod's GUID, carry on.
- Keep anything that touches game types `internal`, and offer your API as your own types or through `Services`.

## Before you release

- Test with only your mod and the framework, then next to other mods, and read the Conflict list.
- Test on Direct3D 12 (the Windows default) and, if you can, on the Steam Deck.
- Switch your mod off in the Mods screen and restart: the game should run without it.
- Declare `[BepInDependency]` for the core and every library you use, with a minimum version if you need a newer one: `[BepInDependency(GameText.Guid, "1.0.0")]`.
