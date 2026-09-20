English | [日本語](Assets-ja)

The **Assets** library, `DragNWash.ModFramework.Assets.dll`, namespace `DragNWash.ModFramework.Assets`. Fonts for text the game's own fonts cannot show, loading of textures and asset bundles done so they do not crash Direct3D 12, and the asset tool: see what is loaded, and replace the game's textures with your own.

```csharp
[BepInDependency(GameFonts.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## Why timing matters

Drag'n Wash runs on Unity 6000.3, where creating or uploading a texture or font atlas at the wrong moment on **Direct3D 12** (the default on Windows) can crash the game in `D3D12ScratchAllocator` (Unity issue UUM-140564). So:

- **Load textures, bundles and fonts from your plugin's `Awake`**, and keep the returned objects.
- Check `GameInfo.IsDirect3D12` or `GameFonts.RuntimeUploadsAreSafe` before doing anything later. Vulkan (Steam Deck) and Direct3D 11 handle runtime uploads.
- If a player still crashes, `-force-d3d11` in the Steam launch options is the workaround.

## Textures and asset bundles

```csharp
private Texture2D _sign;
private AssetBundle _bundle;

private void Awake()
{
    string dir = Path.GetDirectoryName(Info.Location);
    _sign = GameAssets.LoadTexture(Path.Combine(dir, "sign.png"));
    _bundle = GameAssets.LoadBundle(Path.Combine(dir, "mymod.bundle"));
}
```

| Member | What it does |
|---|---|
| `Texture2D LoadTexture(string path)` | Loads a PNG or JPG, or returns the texture already loaded from that file. Null when missing or not an image |
| `AssetBundle LoadBundle(string path)` | Opens a bundle, or returns the one already opened from that file, so two mods shipping the same bundle do not fail. Null when missing |

Both log a warning when called late on a renderer where it is risky.

## The asset tool

> **Experimental.** In the Assets library from 1.1.0 (released 2026-09-17).

The framework provides tools for the game's assets; what people make with them is their own responsibility, in the way of REFramework and similar tools. Nothing here ships the game's assets: the game's data unchanged never goes into a repository or a release (the framework's CI enforces it for its own), and material made by hand or changed follows the [content policy](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.md) ([[Playing well with others]], rule 7).

### Browse

`AssetCatalog.Textures()`, `Materials()`, `Meshes()` and `Shaders()` list what is loaded right now, with name, size, format, whether the CPU can read it, and how many materials and sprites use it. They walk every loaded object of that kind, so call them on a button press, not every frame.

With the [[Tool window]] installed, the **Assets** tab (F1, with **Developer tools** on) lists textures with a filter box, shows which replacements mods shipped and where two mods clashed, and has **Apply replacements** and **Reload files** buttons. Clicking a texture's name shows a **preview**: the texture as it is on the GPU, scaled to fit, over a checked ground, with its size, format and users; beside the list, or above it in a narrow window.

In the [[Console]]: `assets textures [filter]`, `assets replacements`, `assets apply`, `assets reload`.

### Replace

Put a PNG in your mod's folder, named after the game texture it replaces:

```
BepInEx/plugins/<YourMod>/assets/textures/<texture name>.png
```

The texture's name is what the Assets tab lists. At startup the library reads every such file (the moment texture uploads are safe on Direct3D 12) and, when each scene loads, puts it into every material property and sprite that used the original. A sprite keeps its rect, pivot and pixels-per-unit; give the PNG the original's size, or the rect is scaled with the image. `AssetReplacements.ApplyNow()` does the same again, for materials or sprites the game created since.

When two mods replace the same texture, the mod whose folder sorts last wins, and both are named in the log and in the Assets tab. Nothing is overridden silently.

Not yet: meshes, shaders, and targeting by anything but the name. Skinned meshes (characters) are out of scope for now.

### Reloading while the game runs

**Reload files** in the Assets tab (or `assets reload`) reads every replacement PNG again, swaps in the ones whose content changed, and applies them; **Apply replacements** only re-points materials and sprites at textures that are already loaded. With `[Reload] WatchFiles = true` in the library's config, a PNG that changes on disk is reloaded by itself half a second after the last write (never on Direct3D 12). Both need **Developer tools** on.

A reload uploads textures while the game runs, which on Direct3D 12 can crash it. Because a native crash cannot be caught, the library writes a marker file (`BepInEx/config/<Assets GUID>.reload-in-progress`) before uploading and removes it afterwards. A marker still there at the next start means the last reload took the game down: the log and the Mods screen say so, `[Reload] AllowReload` is switched off until you turn it back on, and after two such crashes on Direct3D 12 the button stays off. Working with `-force-d3d11` in the game's launch options avoids all of this.

Failures the library can see are handled per file and never stop the rest: a PNG that is not an image, or that an editor is still saving (retried three times), keeps its previous texture and is listed under **Show replacements** with the reason.

### Pictures per language

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

In Assets 1.2.0, a mod can ship pictures that apply in one language only, such as a sign translated into Japanese. This is what Drag'n Wash Localization uses for its translated pictures.

```csharp
private void Awake()
{
    GameFonts.SetLanguage("ja");
    string root = Path.Combine(Path.GetDirectoryName(Info.Location), "pictures");
    // pictures/<language>/textures/<texture name>.png
    AssetReplacements.AddLanguageFolder(MyMod.Guid, root, "textures");
}
```

- `AssetReplacements.AddLanguageFolder(guid, root, subfolder)` takes `<root>/<language>/<subfolder>/*.png`. A picture applies only while `GameFonts.Language` is that language, and wins over a plain replacement of the same texture (both are named in the log). Call it from `Awake`, after `GameFonts.SetLanguage`.
- Only the language in use is loaded. A language change takes the previous pictures back and loads the new ones; on Direct3D 12 the new ones wait for a restart, and `AssetReplacements.PendingLanguage` names the language that will apply then.
- A texture with no picture in the language falls back to the languages named in that language's `fallback.txt` (in `<root>/<language>/<subfolder>/`, one language per line, in order; `#` starts a comment), then to a plain replacement, then to the game's own. A picture that cannot be loaded falls back the same way.
- `AssetReplacements.SetLanguageFoldersEnabled(guid, on)` switches a mod's pictures off and on. `AssetReplacements.Changed` is raised afterwards, and after a language change.
- `TextureReplacement.Language` names the language a picture came from, and the Assets tab shows it.
- Replacements can be taken back: the library remembers what each material property and each sprite user held before.

The same version adds read operations to the [[Operations]] registry: `assets.textures.list`, `assets.materials.list`, `assets.meshes.list` (with a name filter), `assets.replacements.list` (which game texture, from which mod, for which language) and `assets.fonts.language`.

### Planned: export and import

Not built yet. The plan: every kind that has a plain form can be written to a file, changed, and brought back from a mod. What may go into a mod's release follows the content policy: made by hand or changed, never the game's data unchanged.

| Kind | Export | Import (a mod ships it) |
|---|---|---|
| Texture, Sprite | PNG, read back from the GPU, so the game's compressed textures work too | PNG, as today (`assets/textures/`) |
| Mesh (not skinned) | OBJ | OBJ, replacing the mesh of that name (`assets/meshes/`) |
| Material | JSON: the shader's property values and keywords | JSON with only the values to change (`assets/materials/`) |
| Shader | JSON: its properties and keywords (not the compiled shader) | none |
| AudioClip | WAV, for clips whose samples can be read (not streamed ones) | WAV, replacing the clip of that name (`assets/audio/`) |
| ScriptableObject and other serializable objects | JSON of their serialized fields | JSON with only the fields to change (`assets/data/`) |
| Text and dialogue | Drag'n Wash Localization's exports | its translation packs |

Exports would go to `BepInEx/exports/<game build>/<kind>/` with a `NOTICE.txt`, from an **Export** button and an `export <kind> <name>` console command, developer tools only; imports would be read at startup and applied like textures, and an export left untouched would be refused in a mod's zip. Animation clips, fonts, compiled shaders and skinned meshes are not in scope.

To change values of components and materials without code, see [[Overrides]] and the Inspector's **Export as overrides** ([[Inspector]]), both new in 1.4.0 and experimental.

### For mod authors

```csharp
// Nothing to call for replacements: ship the files. To see what is there:
foreach (TextureInfo t in AssetCatalog.Textures())
    if (t.MaterialUsers > 0) Log($"{t.Name} {t.Width}x{t.Height} {t.Format}");

// After creating materials or sprites of your own from game textures:
AssetReplacements.ApplyNow();
```

## Fonts for any language

The game's fonts cover Latin text. For Japanese, Chinese, Korean, Hebrew and other scripts, the library loads system font faces and adds them to TextMeshPro's fallback fonts.

```csharp
private void Awake()
{
    // Every text the mod may show in that language, prepared at startup.
    GameFonts.Prepare("ja", myJapaneseTexts);
    GameFonts.Prepare("zh-Hans", myChineseTexts);

    // Order the fallback chain for the language being shown now.
    GameFonts.SetLanguage("ja");
}
```

| Member | What it does |
|---|---|
| `void Prepare(string language, IEnumerable<string> texts)` | Loads a face for each script the texts need and rasterizes their characters now. Call from `Awake` or `Update`. Already prepared characters cost nothing |
| `void SetLanguage(string language)` | Puts that language's faces first (so Chinese text uses a Chinese face, not the Japanese one). Fallbacks added by others stay after these. From Assets 1.1.1 the language is also noted in the crash reports' session record, so the crash report window speaks it |
| `string Language` | The language last set |
| `event Action CharactersPrepared` | Raised after new characters or faces were prepared |
| `string PreparedCharacters` | Everything prepared so far, for drawing the same text with another font (see [[Tool window]]) |
| `int CountUnprepared(IEnumerable<string> texts)` | How many distinct non-ASCII characters were never prepared |
| `void AddFontFolder(string folder)` | A folder of `.ttf`, `.otf` or `.ttc` files searched before the system's. The library's own `fonts` folder is always searched |
| `bool RuntimeUploadsAreSafe` | False on Direct3D 12 |

Language codes are locale codes such as `ja`, `zh-Hans`, `zh-Hant`, `ko`, `he`.

The library's **Font atlas point size** setting (Mods screen, under **Show advanced settings**) sets how sharp fallback glyphs are; it takes effect after a restart.

## Do not

- Add to `TMP_Settings.fallbackFontAssets` yourself; the library orders that list for everyone.
- Load textures, fonts or bundles lazily "when first needed" on Direct3D 12.
