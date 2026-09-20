English | [日本語](Inspector-ja)

> **Experimental, and it stays that way.** The **Inspector** library, `DragNWash.ModFramework.Inspector.dll`, namespace `DragNWash.ModFramework.Inspector`, released with framework 1.2.0. It may change or go away, and an edit made with it can break the running session. The framework's release ships it; a mod's release can ship the [[Tool window]] without it (Drag'n Wash Localization does).

**Looking for how to turn it on?** See [Installing](#installing) just below.

## Installing

The Inspector is **not** in the installers that mods ship, and Drag'n Wash Localization leaves it out, so it has to be installed by hand:

1. Download `DragNWash.ModFramework-<version>.zip` from the [framework's releases](https://github.com/TomXV/dragnwash-modframework/releases).
2. Copy its `BepInEx/plugins/DragNWash.ModFramework.Inspector` folder into the game's `BepInEx/plugins` folder.
3. Start the game and turn on **Developer tools** (Options → Mods → Drag'n Wash ModFramework).
4. Press **F1** and open the **Inspector** tab.

To remove it, delete that folder.

## What it is

An **Inspector** tab in the Tool window (F1, with **Developer tools** on): the scene's objects, their components and materials, and every field and property, readable and editable while the game runs. What Unity's own Inspector does in the editor, for a game one only has as a build. It is for people who make mods and want to know "what is this thing, what is it called, what value does it hold", and to try a change before writing a line of code. Players never see it.

- **Find out.** The name of the object behind a sign, the component that drives the door, the material of the counter and its shader, the field that holds the scrub speed: everything a mod's `GameHooks.Require` or `AssetReplacements` needs a name for, found by looking instead of decompiling.
- **Try.** Change a value and see it in the game at once. Nothing is saved: an edit lasts until the scene reloads or the game quits. To keep edits, see [Export as overrides](#export-as-overrides).
- **Not a RuntimeUnityEditor.** No REPL, no method calls with arguments, no adding or removing components, no instantiating prefabs. RuntimeUnityEditor opens its own window and takes over the cursor and input, so it and the Tool window will fight: use one or the other, not both.

```csharp
[BepInDependency(Inspector.Guid, BepInDependency.DependencyFlags.SoftDependency)]
```

## The tab

- **Toolbar**: ☰ Tree (the hierarchy, on demand), ◎ Pick, ↑ Parent, **Edit ▾** (Move / Rotate / Scale, Edit mesh, Reset), **View ▾** (Highlight, Bones, Wireframe, Free camera, the debug view), ◐ History, ↺ Refresh, and a search box. The menus stay inside the window and scroll when long; nothing under an open menu reacts to the pointer. Below it a breadcrumb of the selection's path; each ancestor is a button.
- **Pick**: click an object in the game. uGUI elements first, then the renderer whose screen bounds are smallest around the pointer, so no collider is needed; the mouse wheel walks through overlapping candidates, and the one that would be picked is outlined and named. **Highlight** keeps an outline and a name tag on the selection.
- **Components** as a strip of buttons over the members (a renderer's materials among them), then the **members**: public first, private behind **Show private**, read live on every repaint (**Freeze** stops that). A Transform shows position, rotation and scale first; **All members** shows the rest. A value set through a private field is the mod author's own risk.

## Objects: every loaded object

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

The toolbar starts with a **Scene | Objects** switch. Scene is the tab described above; **Objects** puts an explorer of everything Unity has loaded in the left pane, like Unity's Project window, while the right side stays the same members pane.

- **Folders by kind**, each with a count: Textures, Sprites, Materials, Shaders, Meshes, Audio, Animation, Fonts, Data (a folder per ScriptableObject type, the game's own first), Objects outside the scenes, and Other. Each row carries one short fact - a texture's size and format, a mesh's vertex count, a clip's length. **Show hidden** adds what Unity marks hidden; **Close all** folds every folder.
- **Search** by name, or `t:Material` (any type name) for one kind.
- **Used by**, on the header of the selected object: every place it is used - renderers, mesh filters and colliders, sprites, audio sources, animators and controllers, materials, and the fields of scripts and ScriptableObjects that can hold it - each with **Go**. It stops at 2,000 places, and says how many objects it looked through and how long it took.
- The members, editing, **Reset** and **History** work as they do in Scene. The first edit of an object several things share (a material on many renderers) says so once. GameObjects outside the scenes are read-only: they are templates the game keeps loaded, not something in a scene.
- The list is made in one pass when you open it, on **Refresh** and after a scene load - never on a timer - and the status line says how long that took. In a level with a customer it is about 8,500 objects in 70 to 120 ms. The list keeps instance IDs, not references, so it never keeps an asset loaded by itself.
- Each view keeps its own search text and its own selection, so switching back to Scene finds what was selected there.

## Editing

| Type | Control |
|---|---|
| `bool` | toggle |
| numbers | a field: type and press Enter, or leave the field; or press and drag the field up or down. A value that cannot be read is put back and the row says why |
| `string` | a field |
| enums | a button that cycles the values |
| `Vector2/3/4`, `Quaternion` (Euler), `Rect`, `Bounds`, `Vector2Int/3Int` | one field per component |
| `Color`, `Color32` | one field per channel, and a swatch that opens the colour picker (a saturation/value square, a hue bar, RGBA bars, hex) |
| `UnityEngine.Object` references | the name and **Go** (a texture's Go opens the [[Assets]] tab on it); not editable |
| lists and arrays | **Expand**, then one row per element; no adding or removing |
| anything else | shown as text, read-only |

A property is editable only when it has a setter. A setter that throws shows its error on the row, and the tab goes on.

### Materials

A material's members are its shader's properties (Float, Range with its limits, Int, Color, Vector, Texture) and its keywords, each with a toggle. A texture property shows the texture's name, size and format and **Go** to it in the [[Assets]] tab; it is not editable here (texture replacements have their own path). Changing a material changes every renderer that shares it, and the pane says how many do.

## Code view

Each component has a **Code** view: its type and assembly, its methods, the Harmony patches mods put on them (and whose they are), its UnityEvents' listeners, and a method's IL (read with Mono.Cecil; for C#, use dnSpy or ILSpy on the game's files).

- **Copy** gives `Type:Method`, which `AccessTools.Method` and `GameHooks.Require` take as it is ([[Core API]]).
- **Patch** copies a whole Harmony patch: the `GameHooks.Require` check, the `[HarmonyPatch]` attribute (with the parameter types, and how each is passed, when the name alone is ambiguous), and a Prefix and a Postfix with `__instance`, the game's own parameter names, `ref` where the game passes by reference, and `__result`. Paste it into your mod and fill in the GUID and the feature name.

### Code graph

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

The Code view's **Graph** button (on each of the game's methods) and **Type graph** button (for the whole type) open the **code graph**: the same code as a drawing, with a method's blocks and branches, what it calls, its callers, the patches on it and the events that lead to it. It needs the [[Bridge]] library, turned on in its tab of the F1 window. See [[Code graph]].

## Debug view, bones and meshes

- **Debug view** (View ▾): outlines everything of a kind at once — every renderer the camera sees, the selection's children, or what the search text matches — plus colliders, triggers and lights of active objects, of the selection or the whole scene. Colliders and lights are drawn in their own shape: a box as a box, a sphere as a sphere, a capsule as a capsule, a spot light as its cone. A convex mesh collider says so in its label.
- A **mesh collider** is drawn as its wireframe when the mesh can be read. When only the physics engine knows its shape, it is **scanned with rays** from the six sides of its bounds; that shape is an estimate, can miss thin parts and hollows, and its label says so.
- **Bones** (B) draws skinned meshes' armatures; click a joint to select the bone. **Wireframe** (N) draws the selection's meshes.
- **Edit mesh vertices** (M) is **experimental even within the Inspector**: drag a vertex of a copy of the mesh (GPU-only meshes are read back first), with History and **Reset mesh**. Skinned meshes cannot be edited, and nothing is saved.

## Gizmo and free camera

- **Move / Rotate / Scale** draw the object's local axes in the game view; drag an axis or its tip. A readout shows position, rotation and scale; **Reset** (in the toolbar) puts back what the gizmo changed.
- **Camera** (C): a copy of the game's camera, flown as in Unity's scene view with the right mouse button held (mouse look, W A S D, Q E, Shift fast, the wheel for speed). The game's camera is disabled meanwhile and put back when the free camera is turned off.

## Rigidbodies

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

The game moves things with Rigidbodies, so the Inspector reads them, lists them and drives a few of their switches. Both `Rigidbody` and `Rigidbody2D` are covered.

- **Debug view**: View → **Rigidbodies: centre of mass and velocity** draws a cross on each body's centre of mass and an arrow for where it is heading (a quarter of a second of travel at its current velocity), with a tag giving its speed, turning speed, mass, kind (dynamic, kinematic, static) and whether it is asleep. A sleeping body is grey. **Of the selection only** limits it to the selection and its children, as for colliders and lights.
- **List**: View → **Rigidbodies list** shows every active body in the scene, or only under the selection, in place of the members: name, type and what it is doing, fastest first, with **Awake only** and a filter by name or type. **Select** opens a body and keeps the list open for going through them.
- **Controls**: a selected body gets a line saying what it is doing and buttons above its members: **Stop** (velocity and turning to zero), **Kinematic** (on and off; kept in History, so Revert puts it back), **Sleep** / **Wake**.
- **Pause physics** (experimental even within the Inspector): the bodies stay where they are, and **Step** moves the physics on by one fixed step. The game's scripts keep running, so forces they add meanwhile arrive with the next step. **Resume physics**, closing the window and turning developer tools off all put the physics back as the game had it.

## Animators

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

The game moves its characters with Animators, mostly by setting their parameters and layer weights.

- **Parameters and layer weights** are rows at the top of a selected Animator's members: drag a number, switch a Bool, set a Trigger (true) or reset it (false). They are kept in History like any member. The game sets many parameters every frame, so an edit to one of those lasts only until the game's next write.
- **What is playing**: above the rows, the base layer's line. **Layers** lists every layer in place of the members (a dragon has more than ten), each with its weight, the clips it plays (with their weights when blended), how far through the state is, and the clips it is blending to.
- **Pause animation** stops the Animator and remembers its speed; **Step** moves it on by 1/30 s, and in Layers a slider per layer puts the current state at any point. **Resume animation**, closing the window or turning developer tools off puts the speed back.
- **Clips** (a button among the Animator's): the controller's clips in place of the members, each with its length, frame rate, whether it loops, its events, and what it is swapped for. **Preview** plays a clip on the Animator over what the controller plays, with a time slider, pause and **Stop preview**. **Replace** lists every clip loaded in memory; **Use** makes the controller play that one instead, and **The game's clip** puts the original back. A swap is kept in History (Revert goes back one swap) and restarts the Animator's states.
- Not possible in the game: the state machine (states and transitions) and the curves inside a clip exist only in the Unity editor. A state is known only by a number, so the clips it plays stand for its name.

## Scenes and levels

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

View → **Scenes and levels** opens a list in place of the members. The game has a few scenes (the title, PlayGame, the scenes after certain levels, the credits) and plays its levels inside PlayGame. Everything here is read from the game's own types, so a game update that renames them turns these tools off.

- **The level running** (in PlayGame): its number, dragon, weather, the dragon's state and how clean it is. **Skip level** and **Clean the dragon** call the game's own cheats: Skip ends the level as if it was done, so the next one is saved as reached.
- **Levels**: every level with its dragon and weather; **Start** plays that level now, in place of the current one. The flags earlier levels would have set are not set, so dialogue may differ from a normal play.
- **Trial play**: the game saves "the level played + 1" when a level ends and marks a scene as seen when it ends, so a level or scene played out of order would move the save's progress back or forward. **Start**, and **Load** of a scene other than the one in use, therefore begin trial play: until the title screen loads, the game's saves are not written, and the pane says so. **Skip level** in a normal game saves as the game's cheat does (the [[Flags and saves]] library keeps a copy of every save the game writes).
- **Scenes**: the scenes loaded, and every scene of the game with **Load**, which goes through the game's loading screen as its menus do; **Reload** loads the active scene again.

## History and Reset

- Every edit (rows, gizmo, colour picker: one entry per change) is kept in the **History** view with the value before and after; **Revert** / **Redo** per entry, **Undo last**, **Clear**.
- **Reset** on an edited row puts back what it held before its first edit. A right click on a row offers its original and previous values and Copy; a right click on one x/y/z (or r/g/b/a) field does the same for that component alone.

### Export as overrides

> **Experimental**: new in framework 1.4.0. Experimental means it may change, or go away, in a later version.

With the [[Overrides]] library installed, the History view has **Export as overrides**: your edits become a mod with no code, which the Overrides library applies every time the game starts.

1. Make your edits, then open ◐ History and press **Export as overrides**.
2. The form says how many values will be written and which edits cannot be. Fill in **Name** (the mod's folder name; `My changes` at first), **Author** and **Description**, and press **Export** (**Cancel** closes the form).
3. The mod is written to `BepInEx/plugins/<name>`: `mod.json` and `overrides/main.json`. A second export into the same mod adds a file.
4. Type `overrides reload` in the [[Console]], or restart the game, to run it as a mod. It is listed on the Mods screen and can be switched off there like any mod.

One row is written per place, with the value it holds now; places back at the game's value are left out. Edits an override cannot hold are left out with the reason: list elements, mesh vertices, Animator parameters and clip swaps, GameObject rows.

## Keys

While no field has the keyboard: **W / E / R** gizmo modes, **Q** off, **P** pick, **H** highlight, **T** tree, **C** camera, **B** bones, **N** wireframe, **M** edit mesh, **Ctrl+Z** undo, **Ctrl+↑** parent, **Esc** closes the menu, the pick or the gizmo.

**The left pane's list** - the tree, the search results and the Objects explorer - is walked with the keys (experimental): **↑ ↓** a row, **Page up / Page down** a pane, **Home / End** the ends, **→** opens a folder or a node with children (and steps into an open one), **←** closes it, or goes up to the row it is in when there is nothing to close. Moving onto an object selects it, and the list scrolls only as far as it must. On the Steam Deck, and with any gamepad, the **d-pad** is those keys, and the sticks scroll.

## Safe by design

- **Developer tools only.** The tab exists only while the switch is on, like the rest of the window.
- **Nothing persists.** No file, no config, nothing replayed at startup (unless you export). The worst an edit can do is break the running session, which a restart fixes.
- **No uploads.** Reading and editing values never creates or uploads a texture, so Direct3D 12 is not a concern here. Object names are drawn through the window's guard: non-ASCII is shown as `?` on Direct3D 12, as in the [[Console]].
- **Destroyed objects.** A selected object or component that Unity has destroyed clears the selection with a note instead of an error.
- **Errors stay on their row.** Reflection failures, setter exceptions and shader queries that fail are shown on that row.

## Console and API

- `inspect` lists the roots; `inspect <name or path> [component]` selects (path segments separated by `/`; without a path, the first match by name) and opens the tab on it; `inspect set <path> <component> <member> <value>` sets one value with the same parsing as the row; `inspect pick`. Completion offers object names and, after a path, its component names.
- `bodies` lists the scene's rigidbodies, fastest first, with their speed, mass, kind and sleep; `bodies pause`, `bodies resume` and `bodies step [count]` drive the physics pause (experimental).
- `objects` lists the loaded objects by kind, `objects <kind> [filter]` one kind, `objects usedby <kind> <name>` where an object is used, and `inspect object <kind> <name>` selects one in the Objects view (experimental).
- Read operations (experimental), for the console's `op` and the [[Bridge]]: `inspector.objects.find`, `inspector.objects.children`, `inspector.components.list`, `inspector.member.get` (a component's members as the rows show them, private ones on request) and `inspector.selection.get`. The object explorer adds `inspector.loaded.kinds`, `inspector.loaded.list` and `inspector.loaded.usedby`.
- `Inspector.Inspect(UnityEngine.Object target)` selects an object, component or material and opens the tab on it, so a mod's own tab can put an **Inspect** button next to anything it lists. The [[Assets]] tab's **Inspect** button on a texture uses it (it opens the texture itself in the Objects view, whose **Used by** lists its materials and sprites).
- Nothing to declare: every object and component is shown, including a mod's own. A field with Unity's `[HideInInspector]` attribute is hidden; a mod that wants a field hidden uses that.
- What the Inspector needs from the Tool window is public: `ToolWindow.AddOverlay` (drawing over the game while the window is open), `BlockGameInput` and `Drawable`.
