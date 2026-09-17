<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames.png"><img src="https://raw.githubusercontent.com/TomXV/dragnwash-modframework/main/images/logo-notagames-panel.png" alt="Drag'n Wash ModFramework" width="420"></picture></p>

English | [日本語](Home-ja)

**Drag'n Wash ModFramework** is a prerequisite mod for [Drag'n Wash](https://store.steampowered.com/app/4739660/) (BepInEx 5). It keeps the code that hooks into the game in one place and gives other mods a stable API, so several mods can run together without breaking each other. Its first principle: **every mod runs safely together**.

## Where to start

| I want to | Read |
|---|---|
| Install mods, use the Mods screen, fix a problem | [[For players]] |
| Make my first mod on the framework | [[Getting started]] |
| Look up what an API does | [[Core API]], [[Text]], [[Dialogue]], [[Tool window]], [[Console]], [[Assets]], [[Inspector]], [[Flags and saves]], [[Game events]], [[Settings meta]] |
| Make sure my mod works next to others | [[Playing well with others]] |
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

The latest release is core **1.1.2** with the libraries at **1.0.0**. On `main`, not yet released: core **1.2.0** (the developer-tools switch, text and key-binding fields on the settings pages, [[Game events]], [[Settings meta]]) and Tool window, Assets and Dialogue **1.1.0** ([[Console]], texture replacements and reloading, stable line keys), plus a new [[Inspector]] library (1.0.0), all experimental until released; the Inspector stays experimental after that. From 1.0.0 on, a change that breaks a public API comes only with a new major version.

## Links

- Source, releases and issues: [TomXV/dragnwash-modframework](https://github.com/TomXV/dragnwash-modframework)
- Steam guide: [English](https://steamcommunity.com/sharedfiles/filedetails/?id=3801750669) · [日本語](https://steamcommunity.com/sharedfiles/filedetails/?id=3801748578)
- In the repository: [GUIDE.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GUIDE.md) (rules for mod authors), [DESIGN.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/DESIGN.md), [GAME_BUILDS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GAME_BUILDS.md), [CHANGELOG.md](https://github.com/TomXV/dragnwash-modframework/blob/main/CHANGELOG.md)
- Mods built on it: [Drag'n Wash Localization](https://github.com/TomXV/dragnwash-localization)

The repository's `docs/` are the source of truth; when this wiki and them disagree, trust the repository and open an issue.

*Unofficial fan project, not affiliated with Gator Dragon Games. It contains no game files.*

*Logo by [NotaGames](https://github.com/NotaGames), after the game's own logo, used with permission.*
