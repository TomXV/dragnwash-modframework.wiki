English | [日本語](Going-online-ja)

> **Experimental.** Core 1.2.0, on `main`, not yet in a release.

A mod runs with the same rights as the game, so a mod that talks to the internet is also where malware could hide. The framework cannot stop a mod written to deceive, but it makes going online something every mod states openly, and it points out the ones that do not.

## For mod authors: declare it

```csharp
ModFramework.Register(new ModInfo
{
    Guid = MyMod.Guid,
    DisplayName = "My Mod",
    Network = new[]
    {
        new NetworkUse
        {
            Host = "api.example.com",          // or "*.example.com"
            Purpose = "Downloads the latest word list once a day.",
            Sends = "The language you chose. Nothing that identifies you.",
            TurnOff = "Mods → My Mod → Settings → Online word list",
        },
    },
});
```

- List **every** host. `*.example.com` covers `example.com` and everything under it; a mod that connects to a bare address declares that address.
- Send anything about the player (a name, a save, what they typed, an ID that follows them) **only after they turn it on**. A check that sends nothing about the player may be on by default.
- `UpdateRepository` needs nothing more: the framework makes that request and declares it for you.

## For players: what you see

- **Online** on a mod in the Mods list; **Uses the internet:** with its hosts in the details.
- An **Internet** page for that mod: each host with what for, what is sent and how to turn it off, then what the mod was seen connecting to this session.
- In **warning colour**: the mod connected to a host it did not declare (*Went online without saying so*).
- `mods network` in the [[Console]] lists the same.

## The watch

`NetworkWatch` (**Mods → Drag'n Wash ModFramework → Settings → Watch connections**, on by default) notes which mod connected where through `UnityWebRequest`, `WebRequest` / `WebClient`, `HttpClient`, sockets and `TcpClient`, crediting the first mod on the calling stack. Local files and this computer (localhost) are not counted.

**It only watches, and it is not a security boundary.** Nothing is blocked or delayed. Native code, a mod's own network library or code that hides its calling stack gets past it. It makes honest use visible and mistakes stand out; it cannot prove a mod is safe.

| API | Member |
|---|---|
| `NetworkUse` | `Host`, `Purpose`, `Sends`, `TurnOff` |
| `ModInfo.Network` | `NetworkUse[]` |
| `NetworkWatch.Enabled` | The player's setting |
| `NetworkWatch.DeclaredBy(guid)` | What a mod declares, plus the framework's update check for it |
| `NetworkWatch.SeenBy(guid)` / `All()` | `Connection`s this session: `Guid`, `Host`, `Via`, `Count`, `Declared`, `FirstSeenUtc` |
| `NetworkWatch.HasUndeclared(guid)` | True when the mod reached a host it did not declare |

Source of truth: [docs/NETWORK.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/NETWORK.md) · GUIDE rule 11.
