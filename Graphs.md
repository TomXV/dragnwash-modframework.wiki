English | [日本語](Graphs-ja)

> **Experimental**: new in framework 1.4.1. Experimental means it may change, or go away, in a later version.

**Graphs** (`DragNWash.ModFramework.Graphs`, version 0.1.0) runs **mods with no code that do things**: *when this happens, do these things*. "When a scene loads, wait a second, count what it has, write a line to the log." "When this dialogue node starts, hide that object." A graph is a JSON file in a folder with a `mod.json`, like an [[Overrides]] mod - and one mod can have both. Nothing is compiled and no code of yours runs: a graph can only call the [[Operations]] the libraries registered, the same ones the [[Console]]'s `op` command and the [[Bridge]] offer.

Graphs are made in an **editor on the Bridge's page**, beside the [[Code graph]]: blocks with slots, as in Scratch.

Design and research: [docs/GRAPHS.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/GRAPHS.md)

## For players

### Installing a graph mod

A graph mod is a folder. Put it into the game's `BepInEx/plugins` folder, so that you have:

```
BepInEx/plugins/Scene notes/
  mod.json
  graphs/scene-notes.json
```

It needs the framework with the Graphs library. Developer tools are not needed to *run* a graph; they are needed to *make* one, because the editor is on the Bridge's page. Start the game; the mod is listed on the **Mods** screen (Options → Mods) with its name, authors and description, like any other mod.

### What a graph says about itself, before it runs

The mod's details have a **Graphs** page that lists each graph in words:

```
Scene notes (graphs/scene-notes.json)
  Answers: scene loaded, save written
  Reads:   inspector.objects.children, saves.flags.list
  Changes: nothing
  Needs:   Inspector
```

**Changes** is the line that matters: it names every operation the graph may use to change something, and it is read out of the file before anything runs. A graph that says *Changes: nothing* can only look and write to the log. The page also says whether each graph is running and how many runs it has started, and has a **Stop for this session** button, which ends it and puts back what it changed.

A graph that needs a library you do not have (the Inspector, say) says *needs Inspector* and does not run; it starts working when that library is installed.

### Switching it off

- **One graph, now**: the **Stop for this session** button on the mod's Graphs page, or `graphs stop <file>` in the [[Console]]. What it changed is put back.
- **One mod**: switch it off on the Mods screen, as for any mod; this takes effect the next time you start the game (its `mod.json` is renamed to `mod.json.disabled`).
- **All graphs**: Mods → Drag'n Wash ModFramework: Graphs → Settings → `[General] Enabled` (on by default).
- **Removing**: delete the mod's folder.

### What a graph cannot do

By construction, not by a rule it is trusted to keep: a graph cannot call a method of the game by name, use reflection, read or write files of its own, open a connection, start a program, or run forever. It can only call operations that were registered for it, and the only new thing it brings is *when*. What it changes is put back when it is stopped, reloaded or switched off, and none of it outlives the session - a graph cannot touch your saves in this version.

A graph that fails three times in a row is switched off for the session, its changes put back, with a mark on the Mods screen - the same as a mod's event handler that keeps throwing.

## For mod makers

### The folder

```
BepInEx/plugins/<Mod>/
  mod.json              name, authors, description, version (as for overrides)
  graphs/*.json         one graph per file
  overrides/*.json      optional: a mod can have both
```

`mod.json` is the file the [[Overrides]] page describes; one loader in the core finds both kinds of data mod, so a folder with both is one mod on the Mods screen, switched off once.

### The graph file

```json
{
  "format": 1,
  "name": "Scene notes",
  "description": "Writes to the log what each scene has at its top level.",
  "variables": { "scenes": 0 },
  "on": [ { "id": "h1", "event": "scene.loaded", "do": [] } ]
}
```

| Key | | What |
|---|---|---|
| `format` | required | `1`. A file of a higher format is refused, with a line saying to update the framework |
| `name`, `description` | optional | For the Mods screen and the editor; the file's name when left out |
| `variables` | optional | The graph's variables and their first values (text, a number, true/false, null). They live while the game runs; nothing is saved |
| `on` | required | The events it answers: a list of handlers |
| `layout` | optional | Where an editor put each block; the game never reads it, and today's editor does not write it |

Any other key is an error, so a typo is found when the file is read rather than ignored. **Every handler and statement has an `id`** that is unique in the file (the editor makes `h1`, `s12`); errors, the log and `layout` all point at a statement by its id, so they stay right when blocks are moved.

### Handlers

```json
{ "id": "h1", "event": "scene.loaded", "when": true, "overlap": "skip", "do": [] }
```

`when` is an optional filter: the run starts only when it is true. `overlap` says what happens when the event comes again while a run is still going: `skip` (the default) ignores it, `queue` starts another run, up to 8 runs of one graph at a time.

The events a graph can answer:

| Event | Values it hands over | Comes from |
|---|---|---|
| `game.started` | | core |
| `scene.loaded` | `scene`, `mode` | core |
| `scene.unloaded` | `scene` | core |
| `dialogue.node.started` | `node` | [[Dialogue]] |
| `dialogue.line.showing` | `line_id`, `speaker`, `text` | [[Dialogue]] |
| `dialogue.option.showing` | `line_id`, `text` | [[Dialogue]] |
| `saves.written` | `slot` | [[Flags and saves]] |
| `timer.every` | | the Graphs library: every `seconds` (0.5 or more), real time |
| `key.pressed` | `key` | the Graphs library: the `key` given, such as `F8`. F1 is refused |

**A key is nobody's.** Another mod may have a setting on the same key, and then both answer it. Since 1.4.2 a graph says who else does, in the log, in `graphs` in the console and on the mod's Graphs page: *F6 is also Drag'n Wash Localization: [Debug] DumpDialogueKey; both answer it*. Nothing is refused - one key doing two things may be exactly what somebody wants - so it is worth reading that line and picking another key if it is not. ([Drag'n Wash Localization](https://github.com/TomXV/dragnwash-localization) uses F6 and F7 for its dumps.)

A run does not start inside the event: the values are copied and the run starts at the library's next frame. So a graph never runs in the middle of another library's hook, and a slow graph cannot slow an event down for other mods. The price is one frame - a graph cannot change a line *before* it appears; that is a text rewriter's job (`GameText.AddRewriter`, [[Text]]).

### Statements

A statement is an object with an `id` and exactly one of these keys:

| Statement | Written | What |
|---|---|---|
| call | `{"call": "saves.flags.list", "args": {}, "as": "flags", "onError": []}` | Calls an operation. The name is written out, never worked out while it runs, so what a graph can call is known before it runs. `as` keeps the result for later statements in the same run. Without `onError` a failed call fails the run; with it, those statements run instead, with the message in `error` |
| set | `{"set": "count", "to": 1}` | Sets a variable listed in `variables` |
| if | `{"if": true, "then": [], "else": []}` | |
| wait | `{"wait": 1.5}` | Seconds of real time, 0 to 600; `0` is the next frame |
| repeat | `{"repeat": 5, "do": []}` | 1 to 1000 times |
| while | `{"while": true, "max": 100, "do": []}` | At most `max` rounds (required); still true after `max` rounds fails the run |
| each | `{"each": [], "as": "item", "max": 50, "do": []}` | Once per item of a list; a longer list fails the run |
| log | `{"log": "hello", "level": "Info"}` | A line in the log under the mod (`Info`, `Warning`, `Error`); at most 20 a second per graph |
| stop | `{"stop": true}` | Ends this run, not the graph |

There is no `goto`, no statement that makes another handler run, and no recursion. Every run ends, and the limits below say how soon.

### Expressions

A plain value (`"text"`, `3`, `true`, `null`), or an object with one operator:

| | |
|---|---|
| `{"var": "name"}` | A variable, or a result named with `as` earlier in the run (`error` inside `onError`) |
| `{"event": "scene"}` | A value the event handed over |
| `{"get": [{"var": "root"}, "children"]}` | A field of an object, an item of a list (0 first, -1 last); nothing when it is not there |
| `eq`, `ne`, `lt`, `le`, `gt`, `ge` | `{"gt": [a, b]}`; numbers compare as numbers, anything else as text |
| `add`, `sub`, `mul`, `div` | Numbers only; anything else, or dividing by zero, fails the run |
| `and`, `or`, `not` | `{"and": [a, b]}`, `{"not": a}` |
| `join` | `{"join": ["Scene ", {"event": "scene"}]}`; lists and objects are written as JSON |
| `contains` | Text in text (ignoring case), or an item in a list |
| `length` | Of text, a list or an object; 0 for anything else |

False, 0, `""`, null and an empty list or object count as false. Arguments are converted as the console converts them, so `"3"` works where a number is wanted.

### An example

```json
{
  "format": 1,
  "name": "Scene notes",
  "description": "Writes to the log what each scene has at its top level.",
  "variables": { "scenes": 0 },
  "on": [
    {
      "id": "h1",
      "event": "scene.loaded",
      "do": [
        { "id": "s1", "set": "scenes", "to": { "add": [{ "var": "scenes" }, 1] } },
        { "id": "s2", "wait": 1 },
        { "id": "s3", "call": "inspector.objects.children", "as": "roots" },
        { "id": "s4", "log": { "join": ["Scene ", { "event": "scene" }, ": ", { "length": { "var": "roots" } }, " root objects"] } },
        { "id": "s5", "each": { "var": "roots" }, "as": "root", "max": 200, "do": [
          { "id": "s6", "if": { "gt": [{ "get": [{ "var": "root" }, "children"] }, 50] }, "then": [
            { "id": "s7", "level": "Warning", "log": { "join": [{ "get": [{ "var": "root" }, "path"] }, " has ", { "get": [{ "var": "root" }, "children"] }, " children"] } }
          ] }
        ] }
      ]
    }
  ]
}
```

In blocks, that handler is one stack under a hat block:

```
when scene loaded
  set scenes to (scenes + 1)
  wait 1 seconds
  roots = inspector › objects › children
  log "Scene " (scene) ": " (length of roots) " root objects"
  for each root in roots (at most 200)
    if (root › children) > 50
      log warning (root › path) " has " (root › children) " children"
```

### What a graph can call

Every **read** in the [[Operations]] registry except the page-only ones (`code.*`, `graphs.*`): today the core's `mods.list`, `game.info`, `scene.list` and `mods.network`, the [[Tool window]]'s `log.read`, the [[Assets]] lists, [[Dialogue]]'s `dialogue.current` and `dialogue.recent`, [[Text]]'s `text.rewriters` and `text.shown`, [[Flags and saves]]' `saves.list`, `saves.flags.list` and `saves.flags.get`, and the [[Inspector]]'s `inspector.objects.find`, `inspector.objects.children`, `inspector.components.list`, `inspector.member.get` and `inspector.selection.get`.

And these **writes**, from the [[Overrides]] library - what an overrides row does, at a moment the graph chooses:

| Operation | What | Arguments |
|---|---|---|
| `objects.member.set` | A component's field or property | `path`, `component`, `member`, `value`; also `index`, `private`, `scene` |
| `objects.material.set` | A material's shader property | `path`, `material`, `property`, `value`; also `component`, `index`, `scene` |
| `objects.active.set` | Shows or hides an object | `path`, `active`; also `scene` |
| `objects.writes` (read) | What this library has changed and who asked, with the mods that changed the same thing | |

Values are written as text, exactly as the [[Overrides]] page's table says (`2.5`, `true`, `#RRGGBB`, `1, 0.5, 2`). Each write keeps the value it found and puts it back when the graph is stopped, reloaded or fails, newest first; each is logged at Info as `graph:<mod>/<file>`. The [[Inspector]]'s **History** lists them beside the edits made by hand, saying who made each one, and a single change can be put back from its row without stopping the graph. (**Undo last** and Ctrl+Z pass them over - they are for your own edits - and the export leaves them out.)

Nothing a graph calls outlives the session. Writing a flag into a save (`saves.flags.set`) is deliberately not offered yet: it changes a file, and that needs its own design.

A mod of your own can register operations (see [[Operations]]), and graphs get them with no change here - that is how a mod grows a surface other people can build on without code.

### The editor

The editor is the **Graphs** tab of the page the [[Bridge]] serves on this computer. Turn the Bridge on in the F1 window's **Bridge** tab (developer tools) and press **Graphs** there: the page opens with the editor in front. **Open page** beside it opens the same page at the [[Code graph]], and the two views switch inside the page.

- The list on the left has every graph that is loaded, and **New graph**. A graph whose file was removed outside the editor says so instead of failing when it is opened; **Reload** reads the files again and clears it.
- The middle shows the graph as **blocks**: a hat block per handler, a block per statement, and for a `call` the operation's parameters as slots, filled from the registry - so an operation added by any library shows up here with its parameters, its description and its kind, and writes have their own colour.
- The page **checks as you type**, with the same rules the game uses, and lists the problems by statement id: *s2: objects.active.set needs path*. It also says, in the words the Mods screen uses, what the graph changes.
- The graph block holds its **name**, what it **says** (the description the Mods screen shows) and its **variables**: a `set` statement may only use a name listed there, so that is where a name is added, renamed or removed, with what it starts as.
- A handler block holds its event, **only if** (a filter: the run starts only when it is true) and **again while running** (`skip` or `queue`).
- A value that is a colour gets a **colour picker**, and a `call` to `objects.member.set` asks the game what the member is, so the field says `Color` or `Single` beside it. Dragging the picker shows the colour in the game as it is chosen - the same write the graph would make, listed in the [[Inspector]]'s History and put back from there.
- **Save** writes the file into a data mod's `graphs/` folder, making the mod and its `mod.json` when it does not exist, keeping what it replaced as `<name>.json.bak`, and reloading the graphs. It never writes outside `BepInEx/plugins/<folder>/graphs/`, and never into a folder that holds a DLL.
- **Run** starts the handler named beside it - any of them, not only the first - without waiting for its event, so a graph can be tried on the spot. A graph that was stopped runs again when Run is pressed. **Stop** ends the graph and puts back what it changed.
- **Rename** moves the file, so there is one graph afterwards and not two; Save always writes the graph where it already is. **Delete** takes it out of its mod and keeps the file beside it as `<name>.json.bak`.
- The **Log** panel shows the library's own lines as they happen, with **Clear** to empty the panel (the game's own log is untouched).

**Blocks** and **Nodes** (the two buttons on the right of the bar) are two views of the same file. The node view draws each handler and statement as a box: the flow runs down the edges (*next*, *then*, *else*, *do*, *on error*), a result named with `as` is a dashed wire to whatever reads it, and a write has its own colour. It is for seeing the shape of a graph; clicking a node opens its block, where the fields are.

A block is **dragged by its head**: drop it above or below another block, or on the *+ add* row at the end of a list, and it moves there - into an `if`'s *then*, out of a loop, anywhere a statement may go. A handler only lands among handlers, and a block cannot be dropped inside itself. The ↑ ↓ ✕ buttons still do the same by hand.

The page lays itself out for the window it is in: in a narrow one the problems and the log go under the blocks, and in a narrower one still it is a single column.

The page draws all of this with its own code: nothing is fetched from the internet, and no library is shipped with it.

### The console

With the [[Tool window]] installed, the [[Console]] has:

| Command | Does |
|---|---|
| `graphs` | every graph: what it answers, reads, changes and needs, its problems, and how it is going |
| `graphs reload` | puts back what the graphs changed, reads the files again and starts them: for editing a file while the game runs |
| `graphs stop <file or name>` | ends one graph for this session and puts back what it changed |

From C#: `GameGraphs.Loaded`, `GameGraphs.Reload()`, `GameGraphs.Stop(which)`, and `GameGraphs.Guid` for `[BepInDependency]`.

### Limits

A graph shares the game's frame with everything else, so:

| | |
|---|---|
| All graphs together | **1 ms** a frame (`[Graphs] FrameBudgetMs`), shared between runs; the rest waits for the next frame |
| Per run | 10,000 steps; loops at most 1,000 rounds; a wait at most 600 seconds |
| Per graph | 8 runs at once; 20 log lines a second |
| Per file | 2,000 statements, nested at most 32 deep, 256 KB |
| Failures | three in a row switches the graph off for the session, its changes put back |

A file is checked completely before anything runs: its shape, every `call` naming an operation that exists and is offered to graphs, every required argument, and every `{"var"}` and `{"event"}`. A file with a problem does not run at all, and its problems are listed on the Mods screen.

### When two graphs meet

Two graphs that change the same thing both write, and the later one wins. Nobody is left wondering why:

- The log names both, once: *X and Y both change cars/car_3 (2) active; the value from Y is used (it wrote last).*
- The mod's **Graphs** page says **Also changed**, with the member and the other graph, for each graph that met another.
- A take-back puts back only what it wrote itself. When somebody else has written the member since, it leaves that value alone and says so, and what a stop reports is what it really put back: *stopped for this session* with no number when it put nothing back.

The same holds for an overrides row and a graph on one member: both write through the same ledger, so they see each other whatever path each of them spelled.

### Content policy

A graph holds what a person wrote: the events, the steps, and the names needed to find an object. That fits the [content policy](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/CONTENT_POLICY.md) - made by hand is fine, game data copied unchanged is not.
