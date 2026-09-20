English | [日本語](Bridge-ja)

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

The **Bridge** (`DragNWash.ModFramework.Bridge`, version 0.1.0) lets AI clients on your computer, such as Claude Code, VS Code and Cursor, **read** the running game through the [Model Context Protocol](https://modelcontextprotocol.io/specification/2025-06-18) (MCP): objects and their values, the log, the mods, the saves, the dialogue. It cannot change anything. It is for people who make or debug mods; players never need it.

Tested on Windows and on the Steam Deck (the game's native Linux build).

Design: [docs/BRIDGE.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/BRIDGE.md)

## Off unless you turn it on

- The Bridge is a library of its own, next to the core and the [[Tool window]] (it needs both). A mod's release can leave it out, and a player's install does not have it unless they add it.
- It is **off by default**, and it runs only while **Developer tools** are on (Options → Mods → Drag'n Wash ModFramework). Turning either off closes it and disconnects every client.
- It listens on **this computer only**, and it is **read-only**.

## Turning it on

Any of these, all changing the same setting:

- The **Bridge** tab in the F1 window: **Turn on**.
- The Mods screen: Mods → Drag'n Wash ModFramework: Bridge → Settings → **Let AI clients read the game (MCP)** (`[Bridge] Enabled`).
- The [[Console]]: `bridge on`.

It then listens at `http://127.0.0.1:47821/mcp`. The port is `[Bridge] Port` (an advanced setting, 1024 to 65535); if another program already uses 47821, the Bridge tab says so, and you set another port in the Bridge's settings.

While the Bridge listens, the game keeps running when its window is not in front, so a client can still get answers; the game's own setting comes back when the Bridge stops.

## Setting up a client

### Claude Code

```
claude mcp add --transport http dragnwash http://127.0.0.1:47821/mcp --header "Authorization: Bearer <token>"
```

**Copy setup** on the Bridge tab puts this command on the clipboard with your token filled in (and with your port, if you changed it). Run it once; the client keeps it.

### VS Code and Cursor

VS Code (`.vscode/mcp.json`) and Cursor (`mcp.json`) take the same URL and the same `Authorization` header in their HTTP server entry. Use **Copy setup** to get the token.

## What a client can do

Only look. Every **read** operation in the [[Operations]] registry becomes one tool (the dots become `_`: `inspector.member.get` is the tool `inspector_member_get`), with its description and parameters. With the core and all the libraries installed that is 22 tools, such as `game_info`, `scene_list`, `mods_list`, `log_read`, `inspector_objects_find`, `inspector_member_get`, `saves_flags_list`, `dialogue_recent` and `text_shown`. The list is on the [[Operations]] page.

- Write operations are never offered.
- Operations that show the game's own code (the code graph) are for the page on this computer only, never for an AI client.
- No files are read or written for a client; it gets only what the operations return.
- Calls run in the game one at a time and appear in the log as `mcp:<client name>`.

## Safety

- **This computer only.** The Bridge listens on 127.0.0.1 alone: no other computer can connect, and Windows does not ask to open the firewall.
- **A token.** Every request needs `Authorization: Bearer <token>`. The token is made on first start and kept in your user profile, not in the game folder: `%LOCALAPPDATA%/DragNWash ModFramework/bridge-token.txt` on Windows, `~/.local/share/DragNWash ModFramework/` on Linux and the Steam Deck.
- **Web pages cannot call it.** A request whose `Host` is not `127.0.0.1:<port>` or `localhost:<port>` is refused (a website pointing its own name at your computer), and so is any request with an `Origin` a browser adds.
- **Limits.** At most 8 connections and 4 clients at once; a client idle for 30 minutes is ended; at most 20 calls a second from one client; requests up to 1 MB; results up to 200,000 characters; a call that takes more than 10 seconds in the game returns a time-out error.
- **New token** (the Bridge tab, or `bridge token new`) makes a new token and disconnects every client; set them up again with **Copy setup**. Use it if the token may have leaked.
- **Disconnect all** (the Bridge tab, or `bridge disconnect`) ends every client's connection.

## What you see

- **Bridge tab** (F1): whether it is off or listening and on which port; the clients connected, by the name they gave; the last calls; **Turn on** / **Turn off**, **Copy setup**, **New token**, **Disconnect all**.
- **Mods screen**: the Bridge carries the **Online** tag, like any mod that uses the network. Its **Internet** page says it listens on 127.0.0.1 (this computer only, incoming), answers AI clients' questions about the running game, and that nothing leaves the computer. See [[Going online]].

## Console

| Command | Does |
|---|---|
| `bridge` | off or listening, and the clients connected |
| `bridge on`, `bridge off` | turns it on or off (`[Bridge] Enabled`) |
| `bridge token new` | a new token; every client is disconnected |
| `bridge disconnect` | disconnects every client |

## The page

The Bridge also serves a **page** on this computer, opened with the Inspector's **Graph** buttons. It has two views: the **code graph**, the game's code drawn as nodes, and **Graphs**, the editor for mods with no code that do things ([[Graphs]]). It has its own sign-in apart from MCP, and AI clients never see it. `[Bridge] OpenPageIn` chooses where it opens: `App` (a window of its own, CodeGraph.exe, on Windows) or `Browser`. **New token**, **Disconnect all** and turning the Bridge off sign the page out too. See [[Code graph]] and [[Graphs]].

## Not yet

Changing anything from a client, access from other computers, and a relay for clients that can only start a local program (Claude Desktop) are not there; the relay comes when someone needs it. (The page itself may save, start and stop graphs - those three are offered to the page alone, and an AI client never sees them.) Proton has not been tried (the Steam Deck runs the game's native Linux build).
