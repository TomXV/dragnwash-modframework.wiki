English | [日本語](Going-online-ja)

> **Experimental.** Released in core 1.2.0, with `mods network` in Tool window 1.1.0 (framework 1.2.0, 2026-09-17).

A mod runs with the same rights as the game, so it can send anything anywhere. Players cannot see that happen, and most never read a mod's source. The framework's rule is simple: **a mod that connects to the internet says so, and players can see it on the Mods screen before anything surprises them.**

## Why

A mod that talks to the internet is also where malware would hide: a mod can send a player's files away, or fetch and run code, and look like any other mod while doing it. The framework cannot stop a mod that is written to deceive (see [What it is not](#what-it-is-not)). What it can do is make going online something every mod has to state openly, so that:

- players can see, before and while they play, which mods talk to which hosts and why;
- a mod that connects somewhere it never mentioned stands out, on the Mods screen and in the log, where players, reviewers and other mod makers will notice it;
- mod makers who are honest have a plain, standard way to say what they do.

Three parts: **a rule** for mod makers ([GUIDE](Playing-well-with-others) rule 11), **a declaration** in `ModInfo.Network` shown on the Mods screen, and **a watch** that notes which mods actually connected and marks the ones that did not say so.

## For mod authors: the rule

A mod that connects to the internet lists **every** host in `ModInfo.Network`, with what for, what it sends and how to turn it off. Anything about the player (their name, their save, what they typed, an ID that follows them) is sent **only after they turn it on**. A check that sends nothing about the player may be on by default, like the framework's update check.

## For mod authors: the declaration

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

- A host matches exactly, or `*.example.com` covers `example.com` and everything under it. A mod that connects to a bare address declares that address.
- `UpdateRepository` needs nothing more: the framework makes that request (to `api.github.com`) on the mod's behalf, and declares it for the mod. The framework declares its own update check the same way. When the player turns update checks off, those entries go away.
- Write `TurnOff` as the path a player follows on the Mods screen.

## For players: what you see

On the Mods screen (Options → Mods):

- The list shows an **Online** tag on every mod that declares a host or was seen connecting.
- The details show **Uses the internet:** with the hosts.
- An **Internet** page (a button above Settings) lists each host with **What for**, **What is sent** and **How to turn it off**, then what the mod was **seen** connecting to this session.
- In **warning colour**: the mod connected to a host it did not declare. The details say *Went online without saying so:*, and the Internet page marks that host *not declared by the mod*. The log has a warning too.

`mods network` in the [[Console]] prints the same, for every loaded plugin.

## The watch

`NetworkWatch` (**Mods → Drag'n Wash ModFramework → Settings → Watch connections**, `[Network] Watch connections`, on by default) notes which mod connected where. It watches these calls:

| API | Watched |
|---|---|
| `UnityWebRequest` | `SendWebRequest()` |
| `WebRequest` (and so `WebClient`) | `Create`, `CreateDefault`, `CreateHttp` |
| `HttpClient` | `SendAsync(request, option, token)`, which every Get/Post/Send ends in; watched once `System.Net.Http` loads |
| `Socket` | `Connect(EndPoint)`, `Connect(host, port)`, `BeginConnect(EndPoint, ...)`, `BeginConnect(host, port, ...)`, `ConnectAsync(SocketAsyncEventArgs)`, `SendTo(..., EndPoint)` |
| `TcpClient` | `Connect(host, port)` |

For each call it finds the first plugin on the calling stack and records the mod, the host and the API. The first time a mod reaches a host, a declared host gets an info line in the log; an undeclared one gets a **warning** and the marks on the Mods screen described above.

- **Only the outermost call counts.** `CreateHttp` calls `Create`, `Connect("host")` calls `Connect(address)`; one entry is kept, with the host name. A socket opened inside `HttpWebRequest`, `HttpClient` or TLS is left to the call that started it.
- **Not counted:** `file:`, `jar:` and other non-network URLs; `localhost` and loopback addresses. Name lookups (`Dns`) are not watched: a lookup alone sends only a name to the resolver.
- **Credit goes to the first plugin on the stack.** Work a library does for a mod counts as the library's. Code that runs later on another thread with no mod on its stack (an async continuation) is not credited to anyone and not recorded; the call that started it already was.
- **Cost:** a stack walk per watched call. Connections are rare, so it does not matter.

### What it is not

It **only watches**. Nothing is blocked, delayed or changed, and a failure inside the watch is swallowed so the mod's request still runs.

It is **not a security boundary**. Native code, a mod's own socket library, Harmony tricks that remove the watch, or code that hides its calling stack all get past it. It makes honest use visible and mistakes stand out; it cannot prove a mod is safe. The Internet page says so in one line.

## Switching things off

- **A mod's own connections:** follow what its Internet page says under **How to turn it off**, or switch the mod off on the Mods screen.
- **Update checks** (the framework's and every mod's with `UpdateRepository`): **Mods → Drag'n Wash ModFramework → Settings → Check for updates**.
- **The watch itself:** **Mods → Drag'n Wash ModFramework → Settings → Watch connections**. With it off, nothing is recorded and the Internet page says watching is off; declarations are still shown.

## API

| API | Member |
|---|---|
| `NetworkUse` | `Host`, `Purpose`, `Sends`, `TurnOff` |
| `ModInfo.Network` | `NetworkUse[]` |
| `NetworkWatch.Enabled` | The player's setting |
| `NetworkWatch.DeclaredBy(guid)` | What a mod declares, plus the framework's update check for it |
| `NetworkWatch.SeenBy(guid)` / `All()` | `Connection`s this session: `Guid`, `Host`, `Via`, `Count`, `Declared`, `FirstSeenUtc` |
| `NetworkWatch.HasUndeclared(guid)` | True when the mod reached a host it did not declare |
