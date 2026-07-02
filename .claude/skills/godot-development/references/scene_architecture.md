# Scene and node-tree architecture

Source: `tutorials/best_practices/scene_organization.rst`,
`scenes_versus_scripts.rst`, `autoloads_versus_regular_nodes.rst`,
`node_alternatives.rst`, `what_are_godot_classes.rst`.

## Why scenes need to be dependency-free

If a scene hardcodes assumptions about its environment (a specific parent
shape, a sibling that must exist at a specific path), reusing it anywhere else
breaks: node paths stop resolving and editor-made signal connections snap.
The fix is to keep the scene ignorant of its context and let a parent inject
what it needs — the same reasoning that motivates dependency injection in any
OOP codebase.

## Five ways to inject a dependency into a child, ranked by coupling

1. **Signal connection** (parent connects to child's signal). Safest — only
   use it to *react*, never to *start* behavior. Signal names are past-tense
   verbs (`entered`, `skill_activated`).
   ```gdscript
   # Parent
   $Child.signal_name.connect(method_on_the_object)
   # Child
   signal_name.emit()
   ```
2. **Method call** (parent tells child which method name to call). Starts
   behavior; child must own the method.
   ```gdscript
   # Parent
   $Child.method_name = "do"
   # Child
   call(method_name)
   ```
3. **Callable property** (parent hands the child a bound function). Safer
   than #2 because the method doesn't have to live on the child at all.
   ```gdscript
   # Parent
   $Child.func_property = object_with_method.method_on_the_object
   # Child
   func_property.call()
   ```
4. **Node/Object reference** (parent assigns `target = self` or another
   node). Simple, but couples the child's expectations to whatever type it
   assumes `target` is.
5. **NodePath** (parent assigns a path string, child resolves it with
   `get_node()`). Slightly more indirect than #4.

Prefer keeping data in-house over any of these when possible — even loosely
coupled dependencies mean the node expects *something* external to be true,
which becomes undocumented tribal knowledge if not enforced. If a dependency
truly can't be avoided, make the script a `@tool` script and implement
`_get_configuration_warnings()` to surface a warning icon in the Scene dock
when the dependency isn't wired up — self-documenting instead of relying on
external docs nobody reads.

The same DI reasoning applies to sibling/non-parent relationships: whichever
node owns two others should mediate the connection between them, not have
them reach for each other directly.

```gdscript
# Parent wires up siblings; Left and Right never look for each other.
$Left.target = $Right.get_node("Receiver")
```

## Choosing a node-tree shape

Start from an entry point (a `Main` node / `main.gd`) that acts as the bird's
eye view of the whole program, the way a `main()` function does in a
traditional app. Under it: a swappable `World` (Node2D/Node3D) for game
content, and a `GUI` (Control) that persists across world/level swaps.

For smaller games, a lighter alternative is a single "Game" singleton that
just calls `SceneTree.change_scene_to_file()` to swap the main scene's
content — keeps `World` as the de facto main node, but any GUI then needs to
be a singleton, a transient part of `World`, or manually parented to the
tree root so it survives scene changes.

**The organizing question for the whole tree**: does removing the parent
reasonably mean removing the child too? If yes, nest it under that parent (and
it's probably part of that parent's scene already). If no, give it its own
place as a sibling or elsewhere — Godot's node trees are an *aggregation*
relationship, not composition, so nodes are not required to move together.

For nodes that need to track a target's position without inheriting its full
transform hierarchy, use `RemoteTransform2D`/`RemoteTransform3D` rather than
reparenting on the fly. For nodes that need to *ignore* an inherited
transform entirely, either insert a plain `Node` between them (declarative)
or set `top_level = true` on a `CanvasItem`/`Node3D` (imperative) — prefer the
declarative version unless the imperative flag is the only workable option in
context.

In networked games, keep server-only and per-player-only branches of the tree
separate (e.g. don't give every client a copy of every other player's
`PlayerController` logic) — it simplifies connection management and access
control at the tree-structure level instead of requiring ad hoc checks
everywhere.

## Autoloads vs. regular nodes

The classic failure mode ("cutting audio issue"): a naive fix for
"AudioStreamPlayer cuts off when retriggered" is a global autoloaded `Sound`
manager with a pool of players, called as `Sound.play("coin.ogg")` from
anywhere. This looks convenient but introduces:

1. **Global state** — one object now owns data for the whole game; if it
   breaks or runs out of players, everything calling it breaks too.
2. **Global access** — anything can call it from anywhere, so when a bug
   shows up the blast radius for "what could have caused this" is the entire
   project.
3. **Global resource allocation** — a fixed pool sized wrong either wastes
   memory or causes contention bugs.

Contrast: give each scene its own `AudioStreamPlayer`s. Each scene manages
its own state (bugs stay local), accesses only its own nodes (easy to find
the faulty one), and allocates exactly what it needs.

**Use an autoload when a system**: (1) tracks all its own data internally,
(2) needs to be globally accessible, and (3) exists in isolation — a quest
log or dialogue system are good fits. **Don't** reach for an autoload when a
system modifies *other* systems' data; make that an explicit scene/script
dependency instead, passed in rather than reached for globally.

Since Godot 4.1, `static var`/`static func` (combined with `class_name`) let
you share functions and variables across instances of a class without an
autoload at all — for stateless helper libraries, prefer this over inventing
a singleton. Note an autoload is not automatically a singleton: nothing stops
you from instantiating additional copies of the autoloaded class yourself.
Reach an autoload from code via `get_node("/root/Sound")` (by its
autoload name).

## Scenes vs. scripts (when to use which)

- Scripts are imperative (`.new()`); scenes are declarative and instantiate
  via `.instantiate()` (different API). Prefer this signal for deciding:
  - **Game-specific concept** → scene. Scenes are easier to inspect and edit
    in the editor, and instantiate faster than an equivalent hand-built node
    tree in script, because the engine can batch-process serialized
    `PackedScene` data on the C++ side instead of paying per-instruction
    scripting-API overhead.
  - **Reusable tool/utility for other projects or non-programmer users** →
    script, registered with `class_name` (runtime + editor accessible,
    supports inheritance, shows up in the creation dialog with an optional
    icon) or via `EditorPlugin.add_custom_type` (editor-only, no runtime
    type awareness, works for any scripting language).
  - Want a *named* scene without making it a full script class? Wrap it in a
    `class_name` script that holds the scene as a `const`:
    ```gdscript
    # game.gd
    class_name Game
    extends RefCounted
    const MyScene = preload("my_scene.tscn")
    # usage: Game.MyScene.instantiate()
    ```

## Lightweight alternatives to Node

Nodes are cheap individually, but tens of thousands of complex ones strain
performance. Reach for a lighter base class when you're building an internal
data structure rather than something that needs to live in the SceneTree:

1. **`Object`** — the lightest option; manual memory management (must call
   `.free()`); use for custom trees/graphs/etc. that don't need the Node
   feature set. Watch out: a stored reference can go stale if the owner frees
   the object elsewhere.
2. **`RefCounted`** — like Object, but self-frees once no references remain.
   Right default for "just some data" custom classes (e.g. `FileAccess`-like
   objects).
3. **`Resource`** — adds serialization (save/load) and Inspector
   integration on top of RefCounted. Use when you want many lightweight
   instances that are still editable/inspectable, e.g. custom data assets.

Example custom tree node built on `Object` instead of `Node`, since a generic
tree structure doesn't need everything `Node` carries:

```gdscript
class_name TreeNode
extends Object

var _parent: TreeNode = null
var _children := []

func _notification(p_what):
    match p_what:
        NOTIFICATION_PREDELETE:
            for a_child in _children:
                a_child.free()
```
