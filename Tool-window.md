English | [日本語](Tool-window-ja)

The **Tool window** library, `DragNWash.ModFramework.ToolWindow.dll`, namespace `DragNWash.ModFramework.ToolWindow`. One shared in-game window for developer and debug tools, opened with **F1** (players can change the key in its settings), where each mod adds its own tabs. From core 1.2.0 it opens only while **Developer tools** is on (Options → Mods → Drag'n Wash ModFramework), so a player who only installed a mod never sees it; `Open` is refused too, with one line in the log.

```csharp
[BepInDependency(ToolWindow.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

The window is drawn with Unity's IMGUI. The library handles what makes that hard in this game: it frees the cursor the game locks when a gamepad is present, stops clicks and drags on the window from reaching the game, turns gamepad and Steam Deck trackpad presses into clicks, scrolls with the sticks, and draws with a font that has Japanese and Chinese glyphs when the system has one. On the Steam Deck and with any gamepad a press over the window is sent back to the system as a real left mouse button, the sticks as real wheel steps and the d-pad as real arrow keys, so every control works there - fields, drags, sliders and scroll bars, and the lists that the arrow keys walk (on `main`, not released yet).

## Adding a tab

```csharp
private IDisposable _tab;
private Vector2 _scroll;

private void Awake()
{
    _tab = ToolWindow.AddTab(MyMod.Guid, "My Mod", DrawTab, order: 200);
}

private void DrawTab(Rect area)
{
    var styles = ToolWindow.Styles;
    GUI.Label(new Rect(area.x, area.y, area.width, ToolWindow.RowHeight), "Scrub speed", styles.Label);

    if (GUI.Button(new Rect(area.x, area.y + ToolWindow.RowHeight + 8, 160, ToolWindow.RowHeight), "Reset", styles.Button))
    {
        ResetSpeed();
        ToolWindow.ShowNotice("Speed reset.");
    }
}

private void OnDestroy() => _tab?.Dispose();
```

- `draw` is called from `OnGUI` with the tab's content area in window coordinates.
- Tabs are ordered by `order`, then by when they were added. Keep titles short and ASCII.
- An exception in `draw` is logged with your GUID, and the tab shows the error instead of breaking the window.
- Use `ToolWindow.Styles` (`Label`, `MutedLabel`, `WrappedLabel`, `LogLabel`, `Button`, `SelectedButton`, `TextField`) instead of `GUI.skin`. Styles are valid only inside a draw callback.

## Non-ASCII text and Direct3D 12

On Direct3D 12, drawing a character the window font has not rasterized yet uploads a texture, and an upload while the game presents a frame can crash it (Unity UUM-140564). Prepare every non-ASCII character a tab draws, from `Awake` or `Update`, never from the draw callback:

```csharp
ToolWindow.PrepareCharacters("スクラブ速度");
```

If your mod uses [[Assets]] fonts, pass on what it prepared:

```csharp
GameFonts.CharactersPrepared += () => ToolWindow.PrepareCharacters(GameFonts.PreparedCharacters);
```

`CanDraw(text)` tells you whether the font has every glyph; missing ones are shown as `?`.

## Scrolling

```csharp
ToolWindow.ApplyScroll(view, ref _scroll);   // just before GUI.BeginScrollView
_scroll = GUI.BeginScrollView(view, _scroll, content);
// ...
GUI.EndScrollView();
```

## Members

| Member | What it does |
|---|---|
| `const string Guid` | `"com.tomxv.dragnwash.modframework.toolwindow"` |
| `bool IsAvailable` / `bool IsOpen` | Whether the window can be shown / is open |
| `event Action<bool> OpenChanged` | Raised when it opens or closes |
| `IDisposable AddTab(string owner, string title, Action<Rect> draw, int order = 0)` | Adds a tab |
| `void Open(string tabTitle = null)` / `void Close()` | Opens (on a tab) or closes the window |
| `IDisposable AddCommand(string owner, string name, string help, Func<string[], string> run, Func<string[], IEnumerable<string>> complete = null)` | A command for the [[Console]] tab (Tool window 1.1.0, experimental) |
| `IDisposable AddOverlay(string owner, Action<Rect> draw)` | Draws over the game while the window is open, before the window, with the window's rectangle (1.1.0, experimental). The [[Inspector]]'s outlines and gizmo |
| `void BlockGameInput(string owner, bool block)` | Holds the game's input while true for the owner: a pick mode or a drag in the game view (1.1.0, experimental) |
| `string Drawable(string text)` | The text as the window can draw it now: characters not yet rasterised come out as `?` (1.1.0, experimental) |
| `void ShowNotice(string message)` | A one-line message in the footer until the tab changes |
| `void PrepareCharacters(string characters)` / `bool CanDraw(string text)` | See above |
| `void Fill(Rect rect, Color color)` | Fills a rectangle |
| `bool ApplyScroll(Rect view, ref Vector2 scroll)` | Stick scrolling (and the d-pad, where the system takes no real input) |
| `RowHeight`, `Padding`, `PanelColor`, `InsetColor`, `AccentColor`, `MutedColor` | Layout and colours that match the window |
| `Font`, `FontSize`, `Styles` | What the window draws with |

## Do not

- Open your own `OnGUI` window, unlock the cursor or block game input yourself; several mods doing that fight each other.
- Keep a developer feature of your own (an export, a debug key) outside the switch; check `DeveloperTools.Enabled` ([[Core API]]) as the window does.
- Put player-facing features only in the tool window. It is for developer and debug tools; players get the Mods screen and the Options screen ([[Core API]]).
