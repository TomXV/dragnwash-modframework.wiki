English | [日本語](Game-events-ja)

> **Experimental.** In the core from 1.2.0, on `main` but not yet in a release.

`GameEvents`, in the core (`DragNWash.ModFramework`): the game's events, received once by the framework and handed to each mod on its own. A handler that throws is logged and shown on the Mods screen under its mod, and the other mods' handlers still run.

## Why not subscribe directly

A handler on `SceneManager.sceneLoaded` that throws stops every mod that subscribed after it, and nobody can tell which mod it was. That is the failure the framework's first principle exists to prevent, so [GUIDE rule 9](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.md) asks mods to take these events from `GameEvents` instead.

## Use

```csharp
private void Awake()
{
    GameEvents.OnSceneLoaded(MyMod.Guid, (scene, mode) => ApplyTo(scene));
    GameEvents.OnGameStarted(MyMod.Guid, () => Log("The title screen is up."));
    GameEvents.OnQuitting(MyMod.Guid, SaveMyState);
}

private void OnDestroy() => GameEvents.Remove(MyMod.Guid);
```

| Member | What it does |
|---|---|
| `void OnSceneLoaded(string ownerGuid, Action<Scene, LoadSceneMode> handler)` | After every scene load |
| `void OnSceneUnloaded(string ownerGuid, Action<Scene> handler)` | After every scene unload |
| `void OnGameStarted(string ownerGuid, Action handler)` | Once, when the title screen is first shown and the game's systems exist. A handler added after that point runs at once |
| `void OnQuitting(string ownerGuid, Action handler)` | When the game is quitting |
| `bool IsGameStarted` | True once the title screen has been shown |
| `void Remove(string ownerGuid)` | Takes out every handler that mod registered |

## What happens when a handler fails

- The exception is logged with the mod's GUID and the event's name, and the Mods screen shows the failure under that mod (as `GameHooks.Unavailable` does for a missing game member).
- The other mods' handlers for the same event still run.
- A handler that fails **three times in a row** is switched off for the session. One success resets the count.
- A handler slower than 100 ms is noted in the debug log, so a slow scene load can be traced to a mod.

## There is no per-frame event

On purpose. A `MonoBehaviour`'s `Update` is the right tool for that, and a framework-wide Update would put every mod's frame work in one place where one slow mod costs everyone.
