English | [日本語](Dialogue-ja)

The **Dialogue** library, `DragNWash.ModFramework.Dialogue.dll`, namespace `DragNWash.ModFramework.Dialogue`. It tells mods which line of dialogue or option is about to be shown, with its Yarn line ID, speaker and node.

```csharp
[BepInDependency(GameDialogue.Guid, BepInDependency.DependencyFlags.HardDependency)]
```

## Events

```csharp
GameDialogue.NodeStarted += node => Logger.LogInfo($"Node {node}");

GameDialogue.LineShowing += line =>
    Logger.LogInfo($"{line.LineId} {line.Speaker}: {line.Text}");

GameDialogue.OptionShowing += option =>
    Logger.LogInfo($"Option {option.LineId} available={option.IsAvailable}: {option.Text}");
```

Handlers run just before the text appears. An exception in one is logged and the others still run.

### DialogueLine

| Property | Meaning |
|---|---|
| `string LineId` | Yarn line ID, for example `line:6046bedf`. Stable across languages and across game updates that only fix typos |
| `string Speaker` | The character's name as written in the script (`Ryan`), or null |
| `string Text` | The text without the name |
| `string FullText` | The text with the name, as the script has it (`Ryan: Hello`) |
| `IReadOnlyList<string> Metadata` | Yarn tags, for example `lastline` |
| `string Node` | The Yarn node, when known |
| `TMP_Text Component` | The component the text is about to go into |
| `bool IsOption` | True for an option the player can pick |
| `bool IsAvailable` | For options: false when it is struck through |

## Changing a specific line

Use [[Text]] to change the text, and `TryGetLine` to find out which line the rewriter is looking at:

```csharp
GameText.AddRewriter(MyMod.Guid, context =>
{
    if (GameDialogue.TryGetLine(context.Component, context.Source, out DialogueLine line)
        && line.LineId == "line:6046bedf")
    {
        context.Text = "Hello there!";
    }
});
```

`TryGetLine` matches only while the component still shows that line (with or without the name, or struck through), so text the component shows later does not match.

## Other members

| Member | Meaning |
|---|---|
| `const string Guid` | `"com.tomxv.dragnwash.modframework.dialogue"` |
| `const string Version` | The library's version |
| `bool LinesAvailable` | True when the hooks for spoken lines are installed |
| `bool OptionsAvailable` | True when the hooks for options are installed |
| `string CurrentNode` | The Yarn node that started most recently, or null |

## Do not

- Patch Yarn Spinner's line or option presenters yourself.
- Ship the game's script text in your mod or repository. Refer to lines by `LineId`.
