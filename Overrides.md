English | [日本語](Overrides-ja)

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

**Overrides** (`DragNWash.ModFramework.Overrides`, version 0.1.0) runs **mods with no code**: a folder that lists values to change in the game, such as a heavier dragon, a warmer light or a slower sponge. Nothing is compiled and nothing runs; the library reads the files and writes the values when the objects are there. The easiest way to make one is to change values in the [[Inspector]] and press **Export as overrides**.

A mod that wants to change something *when something happens*, rather than whenever the object appears, wants [[Graphs]] instead - the same folder, a `graphs/` beside the `overrides/`, and it changes the same three things (`objects.member.set`, `objects.material.set`, `objects.active.set`), at a moment it chooses.

Design and research: [pull request #48](https://github.com/TomXV/dragnwash-modframework/pull/48)

## For players

### Installing a data mod

An overrides mod is a folder. Put it into the game's `BepInEx/plugins` folder, so that you have:

```
BepInEx/plugins/Heavier Dragon/
  mod.json
  overrides/main.json
```

It needs the framework with the Overrides library. Developer tools are not needed: the values apply for everyone. Start the game; the mod is listed on the **Mods** screen (Options → Mods) with its name, authors and description, like any other mod. When it changes private values of the game's scripts, its description says so. (Listing it needs the core from the same release; with an older core the values still apply, but the mod is not on the Mods screen.)

### Switching it off

- **One mod**: switch it off on the Mods screen. As for any mod, this takes effect the next time you start the game (its `mod.json` is renamed to `mod.json.disabled`, and the library no longer reads it). Switch it on there to bring it back.
- **All overrides mods**: Mods → Drag'n Wash ModFramework: Overrides → Settings → `[General] Enabled` (on by default).
- **Removing**: delete the mod's folder.

When a mod is off, the game's own values are used again.

## For mod makers

### The folder

```
BepInEx/plugins/<Mod>/
  mod.json              name, authors, description, version
  overrides/*.json      the values to change
```

The library looks at every folder in `BepInEx/plugins` that has both a `mod.json` and an `overrides` folder, and reads every `*.json` file in `overrides/`, in name order.

### mod.json

```json
{
  "name": "Heavier Dragon",
  "authors": ["Tom"],
  "description": "A heavier dragon.",
  "version": "1.0.0"
}
```

| Field | Meaning |
|---|---|
| `name` | The name on the Mods screen; the folder's name when left out |
| `authors` | A list of names (`"author"` with one name works too) |
| `description` | Shown in the mod's details |
| `version` | `1.0.0` when left out |
| `website` | Optional link |
| `guid` | Optional; `overrides.<folder name>` when left out |

### overrides/*.json

```json
{
  "format": 1,
  "overrides": [
    { "scene": "Wash", "path": "Dragon/Body", "component": "Rigidbody", "member": "mass", "value": "2.5" },
    { "scene": "Wash", "path": "Lights/Key", "component": "Light", "member": "color", "value": "#FFD9A8FF" },
    { "scene": "Wash", "path": "Dragon/Body", "material": "DragonSkin", "property": "_Smoothness", "value": "0.8" }
  ]
}
```

(The scene and object names above are only examples.)

Each row says where, what, and the value:

| Field | Meaning |
|---|---|
| `scene` | The scene the object is in. Left out: any scene |
| `path` | The object's path from its root object, as the Inspector shows it (`Root/Child/Child`) |
| `component` | The component's type name (`Light`, `Rigidbody`, a game script) |
| `index` | Which one, when the object has several components of that type (0 is the first, the default) |
| `member` | A field or property of the component |
| `private` | `true` to change a private field or property |
| `material` | For a material property: the material's name (without ` (Instance)`) |
| `property` | For a material property: the shader property (`_Smoothness`, `_Color`) |
| `value` | The value, always as text |

A row needs `path` and `value`, and either `component` and `member`, or `material` and `property`. For a material, `component` is optional and names the renderer that shows it; without it the object's renderer is used. Colours, vectors, numbers and whole numbers can be changed on a material; textures cannot (replacing pictures is the [[Assets]] library's job).

A file with a newer `format` than the library reads, or a file larger than 2 MB, is not read, and the log says why.

### Values

| Type | Written as |
|---|---|
| numbers | `2.5` (a dot for decimals) |
| `bool` | `true` / `false` (also `on`/`off`, `yes`/`no`, `1`/`0`) |
| `string` | the text |
| enums | the value's name |
| `Vector2`, `Vector3`, `Vector4`, `Vector2Int`, `Vector3Int` | numbers separated by commas: `1, 0.5, 2` |
| `Quaternion` | `x, y, z, w`, or three Euler angles |
| `Color` | `#RRGGBB` or `#RRGGBBAA`, or 3 or 4 numbers from 0 to 1 |
| `Color32` | `#RRGGBB` or `#RRGGBBAA`, or 3 or 4 numbers from 0 to 255 |
| `Rect` | `x, y, width, height` |
| `Bounds` | the centre's x, y, z, then the size's x, y, z |

Not possible: references to other objects (a texture, a mesh, another object), list elements, mesh vertices, adding or removing components. An override changes values only; it never removes anything, calls no methods and loads no code.

### Private fields

The game's scripts keep most of their settings (speeds, strengths, thresholds) in private fields, which the Inspector shows with **Show private**. To change one, add `"private": true` to the row. The Mods screen then says the mod changes private values of the game's scripts.

### When values apply, and when they come back

- A frame after each scene loads, and again a second later, for what the scene's scripts make in their first frames.
- Twice a second the library also looks for new root objects and applies the rows whose path starts with that root. Each level's dragon is made when the level starts, long after the scene loads; a row for `DragonRyanA (Clone)/...` applies whenever that dragon comes.
- Each object gets the value once; a new copy of the object gets it again.
- Before the first write, the game's value is kept. `overrides reload` puts every value back before reading the files again, and a mod switched off is not applied from the next start.
- A row whose object is not there is not an error: the log names the rows that found nothing in a scene. A game update that renames an object costs that one row, never the game. A row that cannot be written (no such member, a value of the wrong type) is a warning in the log.
- The game's own scripts may set a value again (a dragon's sound volume, for example, or bones that an Animator moves every frame). Overrides does not fight them; such values are not worth overriding.

### Two mods, one value

When two mods change the same thing, the mod that loads later wins; mods load in the order of their folder names. The log names both, so nobody wonders why their edit did nothing.

### The console

With the [[Tool window]] installed, the [[Console]] has:

| Command | Does |
|---|---|
| `overrides` | each overrides mod, how many of its values are written so far, and the problems in its files |
| `overrides reload` | puts the game's values back, reads the files again and applies them: for editing a file while the game runs |

From C#: `GameOverrides.Mods` (the same report), `GameOverrides.Reload()`, `GameOverrides.Guid` for `[BepInDependency]`.

### Export from the Inspector

With the Overrides library installed, the [[Inspector]]'s **History** view has **Export as overrides**:

1. Change values in the Inspector (with **Developer tools** on, F1).
2. Open **History** and press **Export as overrides**.
3. Fill in **Name** (the folder's name, "My changes" when empty), **Author** and **Description**, and press **Export**.
4. Type `overrides reload` in the Console, or restart the game, to run it as a mod.

The export writes `BepInEx/plugins/<Name>/mod.json` and `overrides/main.json`, one row per place with the value it holds now. Edits that are back at the game's value are left out. A second export into the same mod adds a new file (`inspector-<date>-<time>.json`) and keeps the `mod.json`. Edits an override cannot hold are left out with the reason, listed in the log: list elements, mesh vertices, Animator parameters and clip swaps, GameObject rows, a material's shader or render queue.

To share the mod, send its folder.

### Content policy

An override file holds values people changed by hand and the names needed to find the object (paths, component and member names). That fits the [content policy](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.md): made or changed by hand is fine; game data copied unchanged is not. Export writes only what the History recorded as changed, never a dump of an object's values.
