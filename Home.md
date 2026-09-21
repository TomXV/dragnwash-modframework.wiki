<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames.png"><img src="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames-panel.png" alt="Drag'n Wash ModFramework" width="420"></picture></p>

English | [日本語](Home-ja)

**Drag'n Wash ModFramework** is a prerequisite mod for [Drag'n Wash](https://store.steampowered.com/app/4739660/) (BepInEx 5). It keeps the code that hooks into the game in one place and gives other mods a stable API, so several mods can run together without breaking each other. Its first principle: **every mod runs safely together**.

## Where to start

| I want to | Read |
|---|---|
| Install mods, use the Mods screen, fix a problem | [[For players]] |
| Turn on the Inspector and the F1 tool window | [[Inspector]] (Installing) |
| Find out why the game crashed | [[Crash reports]] |
| Make my first mod on the framework | [[Getting started]] |
| Follow the rules that keep every mod safe together | [[Playing well with others]] (the mod author guide) |
| Look up what an API does | [[Core API]], [[Text]], [[Dialogue]], [[Tool window]], [[Console]], [[Assets]], [[Inspector]], [[Flags and saves]], [[Game events]], [[Settings meta]], [[Operations]] |
| Ship my mod with an installer, reload it while the game runs | [[Installer]], [[Mod reload]] |
| Make a mod with no code | [[Overrides]] (values), [[Graphs]] (when this happens, do this) |
| Let an AI client read the game, or see the game's code as a graph | [[Bridge]], [[Code graph]] |
| Find a quick answer | [[FAQ]] |

## What is in it

| Plugin | GUID | What mods get |
|---|---|---|
| **Core** | `com.tomxv.dragnwash.modframework` | The Mods screen, rows in the game's Options screen, services, health checks, game facts |
| **Text** | `…modframework.text` | See and replace any text before the game shows it |
| **Dialogue** | `…modframework.dialogue` | The line or option about to be shown, with line ID, speaker and node |
| **Tool window** | `…modframework.toolwindow` | One shared F1 window where each mod adds tabs |
| **Assets** | `…modframework.assets` | Fonts for any language, textures and asset bundles, safe on Direct3D 12 |
| **Flags and saves** | `…modframework.saves` | Save slots, flags and a history of every save |
| **Inspector** (experimental) | `…modframework.inspector` | The scene's objects and values, editable in the game; a gizmo and a free camera |
| **Overrides** (experimental) | `…modframework.overrides` | Mods with no code: values in the game changed from JSON files |
| **Bridge** (experimental) | `…modframework.bridge` | AI clients on this computer read the game over MCP; the code graph page and app |

The latest release is **framework 1.4.3** (2026-09-21): the graphs editor as a tool to work in - variables, rename, delete, a colour picker that shows the colour in the game, which handler to run - reached by a **Graphs** button in the F1 window, on a page that fits the window it is in. **1.4.2**: a graph that answers a key names the other mods with a setting on that key (`ModFramework.WhoElseUses`). **1.4.1**, the same day: the [[Graphs]] library 0.1.0, mods with no code that *do* things, with the first write operations, an editor of blocks and nodes on the Bridge's page, and what a graph changes shown before it runs and put back when it stops; the core and the preloader go to 1.4.1, Overrides and the Bridge to 0.1.1, the Inspector to 1.1.1, whose History now lists what other mods change. **1.4.0** (the same day): core and preloader 1.4.0, Tool window 1.2.0, Dialogue 1.2.0, Assets 1.2.0, Text 1.1.0, Flags and saves 1.1.0, Inspector 1.1.0, and the new [[Overrides]] 0.1.0 and [[Bridge]] 0.1.0. It brings mods with no code, the [[Operations]] registry, the [[Code graph]] and, in the Inspector, an object explorer, animators, rigidbodies and scenes and levels; everything new is experimental, and the pages say so. On `main` and not released: the code graph as an app that needs no game (`codegraph-standalone/`). From 1.0.0 on, a change that breaks a public API comes only with a new major version.

## Links

- Source, releases and issues: [TomXV/dragnwash-modframework](https://github.com/TomXV/dragnwash-modframework)
- Steam guide: [English](https://steamcommunity.com/sharedfiles/filedetails/?id=3801750669) · [日本語](https://steamcommunity.com/sharedfiles/filedetails/?id=3801748578)
- Design records in the repository: [DESIGN.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/DESIGN.md), [ROADMAP.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/ROADMAP.md), [API_PLAN.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/API_PLAN.md), [CONTENT_POLICY.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.md) (what may be shipped from the game), [GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md), [CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md)
- Mods built on it: [Drag'n Wash Localization](https://github.com/TomXV/dragnwash-localization)

This wiki is the framework's documentation for players and mod authors; the repository's `docs/` keep the design and research behind it. If something here is wrong or missing, open an [issue](https://github.com/TomXV/dragnwash-modframework/issues).

*Unofficial fan project, not affiliated with Gator Dragon Games. It contains no game files.*

*Logo by [NotaGames](https://github.com/NotaGames), after the game's own logo, used with permission.*
