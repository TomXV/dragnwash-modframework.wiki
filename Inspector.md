English | [日本語](Inspector-ja)

> **Experimental, and it stays that way.** The **Inspector** library, `DragNWash.ModFramework.Inspector.dll`, namespace `DragNWash.ModFramework.Inspector`, released with framework 1.2.0. It may change or go away, and an edit made with it can break the running session. The framework's release ships it; a mod's release can ship the [[Tool window]] without it (Drag'n Wash Localization does).

## Installing

The Inspector is not in the installers that mods ship, and Drag'n Wash Localization leaves it out, so it has to be installed by hand: download `DragNWash.ModFramework-<version>.zip` from the [framework's releases](https://github.com/TomXV/dragnwash-modframework/releases) and copy its `BepInEx/plugins/DragNWash.ModFramework.Inspector` folder into the game's `BepInEx/plugins` folder. Then turn on **Developer tools** (Options → Mods → Drag'n Wash ModFramework) and press F1. To remove it, delete that folder.

An **Inspector** tab in the Tool window (F1, with **Developer tools** on): the scene's objects, their components and materials, and every field and property, readable and editable while the game runs. What Unity's own Inspector does in the editor, for a game one only has as a build. Nothing is saved: an edit lasts until the scene reloads or the game quits.

```csharp
[BepInDependency(Inspector.Guid, BepInDependency.DependencyFlags.SoftDependency)]
```

## The tab

- **Toolbar**: ☰ Tree (the hierarchy, on demand), ◎ Pick, ↑ Parent, **Edit ▾** (Move / Rotate / Scale, Edit mesh, Reset), **View ▾** (Highlight, Bones, Wireframe, Free camera, the debug view), ◐ History, ↺ Refresh, and a search box. The menus stay inside the window and scroll when long; nothing under an open menu reacts to the pointer. Below it a breadcrumb of the selection's path; each ancestor is a button.
- **Pick**: click an object in the game. uGUI elements first, then the renderer whose screen bounds are smallest around the pointer, so no collider is needed; the mouse wheel walks through overlapping candidates, and the one that would be picked is outlined and named. **Highlight** keeps an outline and a name tag on the selection.
- **Components** as a strip of buttons over the members (a renderer's materials among them), then the **members**: public first, private behind **Show private**, read live on every repaint (**Freeze** stops that). A Transform shows position, rotation and scale first; **All members** shows the rest.

## Editing

| Type | Control |
|---|---|
| `bool` | toggle |
| numbers | a field: type and press Enter, or leave the field; or press and drag the field up or down |
| `string` | a field |
| enums | a button that cycles the values |
| `Vector2/3/4`, `Quaternion` (Euler), `Rect`, `Bounds`, `Vector2Int/3Int` | one field per component |
| `Color`, `Color32` | one field per channel, and a swatch that opens the colour picker (a saturation/value square, a hue bar, RGBA bars, hex) |
| `UnityEngine.Object` references | the name and **Go** (a texture's Go opens the [[Assets]] tab on it) |
| lists and arrays | **Expand**, then one row per element |

A material's members are its shader's properties (Float, Range with limits, Int, Color, Vector, Texture) and keywords. A setter that throws shows its error on the row.

## Code view

Each component has a **Code** view: its type and assembly, its methods, the Harmony patches mods put on them (and whose they are), its UnityEvents' listeners, and a method's IL (read with Mono.Cecil; for C#, use dnSpy or ILSpy on the game's files).

- **Copy** gives `Type:Method`, which `AccessTools.Method` and `GameHooks.Require` take as it is ([[Core API]]).
- **Patch** copies a whole Harmony patch: the `GameHooks.Require` check, the `[HarmonyPatch]` attribute (with the parameter types, and how each is passed, when the name alone is ambiguous), and a Prefix and a Postfix with `__instance`, the game's own parameter names, `ref` where the game passes by reference, and `__result`. Paste it into your mod and fill in the GUID and the feature name.

## Debug view, bones and meshes

- **Debug view** (View ▾): outlines everything of a kind at once — every renderer the camera sees, the selection's children, or what the search text matches — plus colliders, triggers and lights of active objects, of the selection or the whole scene. Colliders and lights are drawn in their own shape: a box as a box, a sphere as a sphere, a capsule as a capsule, a spot light as its cone. A convex mesh collider says so in its label.
- A **mesh collider** is drawn as its wireframe when the mesh can be read. When only the physics engine knows its shape, it is **scanned with rays** from the six sides of its bounds; that shape is an estimate, can miss thin parts and hollows, and its label says so.
- **Bones** (B) draws skinned meshes' armatures; click a joint to select the bone. **Wireframe** (N) draws the selection's meshes.
- **Edit mesh vertices** (M) is **experimental even within the Inspector**: drag a vertex of a copy of the mesh (GPU-only meshes are read back first), with History and **Reset mesh**. Skinned meshes cannot be edited, and nothing is saved.

## Gizmo and free camera

- **Move / Rotate / Scale** draw the object's local axes in the game view; drag an axis or its tip. A readout shows position, rotation and scale; **Reset** (in the toolbar) puts back what the gizmo changed.
- **Camera** (C): a copy of the game's camera, flown as in Unity's scene view with the right mouse button held (mouse look, W A S D, Q E, Shift fast, the wheel for speed). The game's camera is disabled meanwhile and put back when the free camera is turned off.

## History and Reset

- Every edit (rows, gizmo, colour picker: one entry per change) is kept in the **History** view with the value before and after; **Revert** / **Redo** per entry, **Undo last**, **Clear**.
- **Reset** on an edited row puts back what it held before its first edit. A right click on a row offers its original and previous values and Copy; a right click on one x/y/z (or r/g/b/a) field does the same for that component alone.

## Keys

While no field has the keyboard: **W / E / R** gizmo modes, **Q** off, **P** pick, **H** highlight, **T** tree, **C** camera, **B** bones, **N** wireframe, **M** edit mesh, **Ctrl+Z** undo, **Ctrl+↑** parent, **Esc** closes the menu, the pick or the gizmo.

## Console and API

- `inspect` lists the roots; `inspect <name or path> [component]` selects; `inspect set <path> <component> <member> <value>`; `inspect pick`.
- `Inspector.Inspect(UnityEngine.Object target)` opens the tab on an object, component or material from a mod's own tab. The [[Assets]] tab's **Inspect** button on a texture uses it.
- What the Inspector needs from the Tool window is public: `ToolWindow.AddOverlay` (drawing over the game while the window is open), `BlockGameInput` and `Drawable`.

Source of truth: [docs/INSPECTOR.md](https://github.com/TomXV/dragnwash-modframework/blob/main/docs/INSPECTOR.md).
