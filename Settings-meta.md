English | [日本語](Settings-meta-ja)

> **Experimental.** In the core from 1.2.0, on `main` but not yet in a release.

The Mods screen (Options → Mods → your mod → Settings) shows every BepInEx config entry of a mod. `SettingMeta` and `SectionMeta`, in the core (`DragNWash.ModFramework`), say how: a display name, an order, whether an entry is advanced, whether a change needs a restart, and the same for a section. Nothing is required; without them the page lists entries by section and key.

## Use

Put an instance in the tags of the entry's `ConfigDescription`:

```csharp
_watch = Config.Bind("Reload", "WatchFiles", false,
    new ConfigDescription("Reloads a PNG when it changes on disk.", null,
        new SettingMeta { DisplayName = "Watch texture files", Advanced = true, Order = 20 },
        new SectionMeta { DisplayName = "Reloading", Description = "Only while developer tools are on.", Order = 10 }));

_size = Config.Bind("Fonts", "AtlasPointSize", 72,
    new ConfigDescription("How sharp fallback glyphs are.", new AcceptableValueRange<int>(24, 160),
        new SettingMeta { Advanced = true, RequiresRestart = true }));
```

### SettingMeta

| Property | What the page does |
|---|---|
| `string DisplayName` | Shown instead of the config key |
| `int Order` | Position within the section, lowest first; ties keep the key order |
| `bool Advanced` | Hidden until the player turns on **Show advanced settings** at the top of the page (the row appears only when a mod has an advanced entry) |
| `bool RequiresRestart` | "Takes effect after the game restarts." is added under the description |

### SectionMeta

Put it in the tags of any entry of that section; the section is the entry's own.

| Property | What the page does |
|---|---|
| `string DisplayName` | Shown instead of the section name |
| `string Description` | Shown under the section heading |
| `int Order` | Position among the sections, lowest first; ties keep the name order |

## Without a reference to the framework

The page reads the tags by member name, so any object with the same members works, including ConfigurationManager's attributes: `IsAdvanced`, `DispName` and `Order` are read the same way as `Advanced`, `DisplayName` and `Order`. A mod that already carries ConfigurationManager attributes needs no change.

## What the settings page can edit

- Booleans, numbers (with `AcceptableValueRange`), enums and `AcceptableValueList` choices, as before.
- From core 1.2.0: **text values**, meaning strings, keyboard shortcuts, colours and anything else BepInEx writes to the config file as text. Enter or leaving the field applies the value; one the config parser refuses is put back and the page says why.
- A `KeyboardShortcut` also gets **Capture key**: the next key pressed, with the modifiers held, becomes the value.

Not offered on purpose: sliders, and a page-wide "Reset all"; each entry has its own default.
