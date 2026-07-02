# Engine interfaces, lifecycle, and data-structure choices

Source: `tutorials/best_practices/godot_interfaces.rst`,
`godot_notifications.rst`, `data_preferences.rst`, `logic_preferences.rst`.

## Acquiring object references

Ranked fastest → slowest for looking up a child node from a script:

```gdscript
extends Node

# Slow: dynamic string-based lookup every call.
func dynamic_lookup_with_dynamic_nodepath():
    print(get_node("Child"))

# Faster: GDScript-only shorthand, still a lookup.
func dynamic_lookup_with_cached_nodepath():
    print($Child)

# Fastest: resolved once, cached. Doesn't break if the node moves later
# (NodePath is looked up once at @onready time, then held as a reference).
@onready var child = $Child
func lookup_and_cache_for_future_access():
    print(child)

# Also fastest, and editor-configurable: doesn't break if reparented in the
# Scene dock, since it's set explicitly via the Inspector.
@export var child: Node
```

Resources loaded via `load()`/`preload()` return the engine's *cached*
instance — to get an independent copy, `duplicate()` it or build one with
`new()`.

Delegating reference assignment to an external source (parent sets `prop`
after construction) keeps the node structure-agnostic, at the cost of needing
a validation check before first use — fail silently, fail with
`printerr()`, or fail loudly with `assert()` depending on how load-bearing
the invariant is.

## Duck-typed access and how the engine resolves it

Godot's scripting API resolves a property/method access by checking, in
order: (1) the script's own definition (lets a script override a property
of its base class), (2) the base class + inherited classes via `ClassDB`,
(3) `script`/`meta` special properties, (4) a `_set`/`_get`/
`_get_property_list` fallback implementation. This chain of lookups is *why*
GDScript (and any script touching engine internals from C#) is slower than
compiled engine code — every operation pays for this resolution, whereas C++
knows exactly where to go.

Ways to perform safe dynamic access, roughly in order of how much you trust
the target's shape:

- `obj.set("visible", false)` / `obj.visible = false` — duck-typed property
  access, halts execution if unsupported.
- `obj.has_method("set_visible")` guard before calling — checks method
  existence first.
- `obj is CanvasItem` cast-check, then direct calls — good when you're about
  to make several calls you know the type supports; avoid for user-defined
  types since it adds a hard dependency.
- `assert(obj.has_method(...))` / `assert(obj is CanvasItem)` — fails loudly
  and immediately if the invariant doesn't hold (note: asserts don't run in
  release export templates, so they're a dev-time safety net, not a
  production guard).
- Node **names** or **groups** as an informal interface: "any node named
  `Quest` (or in the `quest` group) is assumed to expose `.text` and
  `.complete()`". This is a project-specific convention that only works if
  documented and consistently followed — no compiler enforcement.
- Outsource to a `Callable` property set by an external context, when you
  want the *lowest* possible coupling (the child doesn't even need to know
  the method exists on itself).

## Lifecycle order

Property values are set in this sequence when a node comes from a scene:

1. **Initial value assignment** — the declared/default value, setter *not*
   triggered.
2. **`_init()` assignment** — any value set inside `_init()` replaces it,
   *triggering* the setter.
3. **Exported value assignment** — Inspector-set values replace it again,
   triggering the setter once more.

So an `@export var test := "one": set(v): test = v + "!"` that's also
assigned in `_init()` and set via the Inspector will end up going through the
setter twice by the time the node is ready — know this before assuming a
setter only runs once.

Scene instantiation cascades `_init()` bottom-up as nodes are constructed,
then `_enter_tree()` top-down (root to leaves) as the tree is assembled, then
`_ready()` bottom-up (leaves to root) once each node's children are all
ready. Instantiating a bare script (no scene) or a detached scene only runs
`_init()` — `_enter_tree()`/`_ready()` fire later, once actually added to the
live SceneTree.

For behavior that must trigger on reparenting regardless of whether the node
is part of the active scene tree yet, use `_notification()` with
`NOTIFICATION_PARENTED`/`NOTIFICATION_UNPARENTED` instead of `_enter_tree()`/
`_exit_tree()` — useful for data-centric nodes created purely at runtime that
need to safely (dis)connect to a parent's signal without erroring if the
signal doesn't exist yet.

```gdscript
func _notification(what):
    match what:
        NOTIFICATION_PARENTED:
            parent_cache = get_parent()
            if parent_cache.has_user_signal("interacted_with"):
                parent_cache.interacted_with.connect(_on_parent_interacted_with)
        NOTIFICATION_UNPARENTED:
            if parent_cache and parent_cache.has_user_signal("interacted_with"):
                parent_cache.interacted_with.disconnect(_on_parent_interacted_with)
```

## `_process` vs `_physics_process` vs `*_input`

- `_process(delta)`: framerate-dependent delta; fires every rendered frame
  regardless of whether anything happened. Use for per-frame visual
  updates/recurring checks. If the check doesn't need to run every single
  frame, a `Timer` timeout loop is cheaper.
- `_physics_process(delta)`: framerate-independent delta; fires on the fixed
  physics tick. Use for kinematics and transform updates that need
  consistent timing regardless of render framerate.
- Avoid polling `Input.is_action_*` inside either of the above for
  performance-sensitive code — `_process`/`_physics_process` run on every
  tick unconditionally, whereas `_unhandled_input(event)`/`_input(event)`
  only fire when the engine actually detected an event. If you need delta
  time inside an input callback, pull it from `get_process_delta_time()`
  rather than waiting for the next `_process` call.

## Setting properties before `add_child()`

Set a newly created node's properties (name, initial state, etc.) *before*
adding it to the tree, not after. Some property setters run extra
side-effecting logic that's more expensive once the node is already parented
— usually negligible, but can tank performance in procedural generation or
other hot loops that spawn many nodes per frame. (Exception: some values,
like global position, genuinely can't be set correctly until the node is in
the tree.)

## Array vs. Dictionary vs. Object for data

Godot's `Array` is a contiguous `Vector<Variant>`:

- Iterate: fastest (pure pointer increment).
- Get/set by index: fastest.
- Insert/erase/move: fast only at the end; slow in the middle; slowest at the
  front (shifts every subsequent element). Doing many front insertions?
  Invert the array, do the ops at the end, invert back — two full copies
  (constant-time-ish) instead of ~N/2 average shifts (linear-time).
- Find (by value): slowest — must scan and compare. Keeping the array sorted
  and writing a binary-search-aware find brings this to logarithmic time, at
  the cost of needing to re-sort on every edit.

`Dictionary` is a `HashMap` (starts at 8 slots, doubles on growth), and
remembers insertion order for reliable iteration:

- Iterate: fast.
- Insert/erase/move/get/set by key: fastest (hash + O(1) lookup, plus
  bookkeeping for ordering/capacity).
- Find (by value, not key): slowest, and not built in — Godot doesn't ship a
  reverse lookup because dictionaries aren't meant for that access pattern.

`Object` (and its subclasses) is the slowest of the three for raw data
access, because every property read/write walks the duck-typed resolution
chain described above (script → ClassDB → inherited classes). Reach for an
Object-derived type anyway when you need: **control** (encapsulate
invariants, expose signals for reactive behavior), **clarity** (a reliable,
named data source instead of stringly-keyed dict access), or **convenience**
(you're already extending something with the shape you need). Don't build
custom tree/graph/list structures on `Node` — it carries scene-tree-specific
overhead irrelevant to a pure data structure; extend `Object`/`RefCounted`
instead (see `scene_architecture.md#lightweight-alternatives-to-node`).

## Enums: int vs. string

GDScript enums can be plain ints or (via `@export_enum`) strings — this is a
GDScript-only affordance, not a general engine concept. Ints compare in
constant time and match other languages' conventions; strings compare in
linear time but print meaningfully without a separate lookup Dictionary.
Default to int; switch to string only when printing the value is a primary
use case and you don't want to maintain a parallel print-name map.

## Animation class selection

- **`AnimatedTexture`**: a `Resource` that loops through texture regions at a
  set FPS with zero extra script logic; usable as a `Sprite2D` texture or as
  `TileSet` tiles for batched, auto-animating backgrounds. Least control of
  the options.
- **`AnimatedSprite2D` + `SpriteFrames`**: 2D frame-based animation with
  named sequences, flipping, speed/offset control. Good default for
  character/sprite animation with no auxiliary effects.
- **`AnimationPlayer`**: needed once you must trigger *other* effects
  alongside frame changes (particles, function calls, non-sprite property
  edits), or for cut-out/2D-mesh-skeleton animation that isn't just texture
  swapping.
- **`AnimationTree`**: needed on top of `AnimationPlayer` once you need to
  blend between multiple animations or express a hierarchical relationship
  between them (state-machine-like transitions).

## Loading vs. preloading

`preload(path)` resolves at **script-load time** (parse time), front-loading
the cost so it doesn't hit mid-gameplay; `load(path)` (alias for
`ResourceLoader.load(path)`) resolves **when execution reaches the
statement**, in-place — usable from any scripting language, including C#
(which has no `preload` equivalent at all).

```gdscript
# Preloaded into a constant: loads as soon as this script loads, editor gets
# autocompletion since the path must be static. Good default for a hard
# dependency you always need.
const BuildingScn = preload("res://building.tscn")

# Preloading into an *exported* property is usually wasted effort: scene
# instantiation overwrites the preloaded value with whatever the Inspector
# has, and instantiating the script standalone re-triggers load() from the
# default anyway. Prefer null/empty defaults on exports instead.
@export var a_building: PackedScene = preload("office.tscn")  # usually pointless

# load() into a plain var: resolves only when the constructor/`_ready` runs.
var office_scn = load("res://office.tscn")
```

Decision points:

- If you can't predict *when* the script will load, preloading a scene/script
  dependency can front-load an unwanted, variable-length delay. Prefer
  `load()` deferred to when you actually need it.
- If the dependency is liable to change at runtime or be swapped via export,
  it should be a plain property (`@export` or `load()`), not a preloaded
  constant.
- If a script has many heavy dependencies and you want to free some at
  runtime, load them into properties (nullable, garbage-collected once
  references drop) rather than constants (which can only be released by
  unloading the whole script).

## Static vs. dynamic level loading

No universal answer — "when performance requires it." Always break large
scenes into smaller reusable ones regardless of which strategy you pick.
Rough sizing guide:

1. **Small game**: static levels, load everything up front. Simplest, no
   extra failure surface.
2. **Medium/large game with time to invest**: build (or adopt) a
   loader/streamer plugin that manages spawning/despawning content
   dynamically — pays off across multiple projects if refined over time.
3. **Medium/large game, tight on time**: dynamic loading with ad hoc logic
   now, accept the added bug surface, and plan to refactor into a proper
   plugin later if it becomes a maintenance burden.
