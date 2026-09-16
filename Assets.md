English | [日本語](Assets-ja)

The **Assets** library, `DragNWash.ModFramework.Assets.dll`, namespace `DragNWash.ModFramework.Assets`. Fonts for text the game's own fonts cannot show, and loading of textures and asset bundles, done so they do not crash Direct3D 12.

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

## Texture replacements (experimental, Assets 1.1.0)

Ship a PNG named after the game texture it replaces, and the library does the rest:

```
BepInEx/plugins/<YourMod>/assets/textures/<texture name>.png
```

The texture's name is what the **Assets** tab of the [[Tool window]] lists. At startup the library reads every such file (the moment uploads are safe on Direct3D 12) and, at each scene load, puts it into every material property and sprite that used the original; a sprite keeps its rect, pivot and pixels-per-unit, so give the PNG the original's size. `AssetReplacements.ApplyNow()` does the same for materials or sprites the game created since. Two mods replacing the same texture are both named in the log and in the tab; the mod whose folder sorts last wins, never silently.

`AssetCatalog.Textures()`, `Materials()`, `Meshes()` and `Shaders()` list what is loaded, with name, size, format and how many materials and sprites use it. They walk every loaded object, so call them on a button press, not every frame.

**Reload files** in the Assets tab (or `assets reload` in the [[Console]]) re-reads changed PNGs while the game runs; `[Reload] WatchFiles` does it by itself half a second after a file changes, never on Direct3D 12. Both need **Developer tools** on. A marker file catches a crash during a reload at the next start: the Mods screen says so and reloading stays off until turned back on. Details, and what is planned for meshes and exports: [docs/ASSET_TOOL.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/ASSET_TOOL.md).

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
| `void SetLanguage(string language)` | Puts that language's faces first (so Chinese text uses a Chinese face, not the Japanese one). Fallbacks added by others stay after these |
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
