---
name: godot-development
description: Best practices for building Godot Engine (4.x) games and tools - scene/script architecture, node tree design, GDScript and C# style conventions, performance-sensitive data/API choices, and project/version-control setup. Use whenever writing or reviewing GDScript/C# code, designing scenes and node trees, deciding between scenes vs scripts vs autoloads, or setting up a Godot project's folder structure and VCS config.
license: Complete terms in LICENSE.txt
---

# Godot development

Distilled from the official Godot docs' best-practices series and style guides
(`tutorials/best_practices/`, `tutorials/scripting/gdscript/gdscript_styleguide.rst`,
`tutorials/scripting/c_sharp/c_sharp_style_guide.rst`). Ground design and style
decisions in Object-Oriented principles: single responsibility, loose coupling,
encapsulation, DRY, KISS, YAGNI (see `doc_introduction_best_practices`).

## Core mental model

A **scene is a class**. The script attached to a scene's root node *extends*
that scene, the same way a subclass extends a parent. A node tree's structure
(which nodes exist, how they're organized, what's connected to what) is the
declarative half of the class; the script is the imperative half. Every OOP
principle that applies to a script also applies to the scene it's attached to.

## Scene and node-tree design

**Design scenes with zero dependencies on their environment.** A scene should
be able to instantiate itself anywhere without knowing anything about where
it'll be placed. When a scene *must* reach into its context, use dependency
injection instead of hardcoded internal paths (`get_node("../../Foo")`
reaching upward is a smell). See `references/scene_architecture.md` for the
five DI techniques (signals, method injection, Callable injection, node
reference injection, NodePath injection) with ranked tradeoffs.

**Node-tree structure follows relationships, not spatial convenience.** Ask:
does removing the parent reasonably imply removing the child? If yes, nest it.
If no, it deserves its own place in the tree (sibling, or elsewhere), even if
it's visually "inside" something else on screen. A typical top-level shape:

```
Main (main.gd)                 # entry point / bird's-eye controller
├── World (Node2D/3D)          # swappable game content
└── GUI (Control)              # menus/HUD, survives world swaps
```

Systems that (1) own all their own data, (2) need global access, and (3) exist
in isolation are candidates for an autoload. Systems that *modify other
systems' data* should be regular scenes/scripts passed around explicitly, not
autoloads — see `references/scene_architecture.md#autoloads-vs-regular-nodes`
for why global mutable state causes the "cutting audio" class of bugs, and
when `static var`/`static func` (4.1+) is a better fit than an autoload.

## Choosing scene vs. script vs. lightweight object

- **New concept specific to this game** → a scene (easier to inspect/edit,
  and scenes batch-instantiate faster than building the same tree in script).
- **Reusable tool/utility other projects or non-programmers will use** → a
  named script (`class_name`), optionally with an icon.
- **Data container, not a scene-tree citizen** → don't reach for `Node` by
  default. Nodes carry overhead; prefer, in order of increasing capability:
  `Object` (manual memory mgmt, lightest) → `RefCounted` (auto-freed) →
  `Resource` (adds serialization + Inspector editing). Full tradeoffs in
  `references/scene_architecture.md#lightweight-alternatives-to-node`.

## Engine lifecycle and interfaces

- `_init()` → property init values assigned → **`_init()` runs, triggers
  setters** → node enters tree → `_enter_tree()` cascades root-to-leaf →
  `_ready()` cascades leaf-to-root → exported/Inspector values overwrite
  properties *after* `_init()` (triggering setters again).
- `_process(delta)`: framerate-dependent, runs every frame regardless of
  input. `_physics_process(delta)`: framerate-independent, use for kinematics
  and transforms. Prefer `_unhandled_input()`/`_input()` over polling
  `Input.is_action_*` inside `_process` when reacting to discrete input —
  input callbacks only fire when there's actually an event.
- Set a node's properties **before** `add_child()`-ing it, not after — some
  setters do extra work that's wasted/slow once the node is already in the
  tree (matters most in procedural generation / hot loops).
- Full notification list, duck-typed access patterns (`has_method`, groups as
  informal interfaces, `Callable` injection), and the `_ready`/`_enter_tree`/
  `NOTIFICATION_PARENTED` distinctions are in `references/engine_patterns.md`.

## Performance-sensitive choices

- **Array**: fast iteration, fast get/set by index, slow insert/erase/find
  except at the end.
- **Dictionary**: fast iteration, insert, erase, get/set by key; preserves
  insertion order; no built-in find-by-value.
- **Object property access is the slowest option** (chained lookups through
  script → ClassDB → inherited classes) — this is *why* GDScript feels slow
  relative to typed C#/C++, not a flaw specific to any one language.
- `preload()` front-loads a resource at script-load time (good for
  dependencies you always need; useless on `@export` fields since the
  Inspector value overwrites it anyway — export `null`/empty defaults
  instead). `load()` loads on-demand (good when you're not sure you'll need
  it, or want to free it later by nulling the reference).
- Enum as int (fast, constant-time compares) vs. `@export_enum` string
  (self-printing, no lookup table needed) — pick based on whether you need to
  print the value often.
- See `references/engine_patterns.md` for the full data-structure and
  animation-class (`AnimatedTexture` vs `AnimatedSprite2D` vs
  `AnimationPlayer` vs `AnimationTree`) decision guides.

## GDScript style (quick reference)

| Element | Convention | Example |
|---|---|---|
| File names | snake_case | `yaml_parser.gd` |
| Class / node names | PascalCase | `class_name YAMLParser` |
| Functions / variables | snake_case | `func load_level():` |
| Signals | snake_case, past tense | `signal door_opened` |
| Constants | CONSTANT_CASE | `const MAX_SPEED = 200` |
| Enum names | PascalCase, singular | `enum Element` |
| Enum members | CONSTANT_CASE | `EARTH, WATER, AIR, FIRE` |
| Private members | leading underscore | `var _counter`, `func _recalc():` |

Formatting essentials: tabs for indentation, 2 indent levels for wrapped
continuation lines (1 level for array/dict/enum literals), trailing commas on
multiline literals, `and`/`or`/`not` instead of `&&`/`||`/`!`, one statement
per line (ternary is the sole exception), double quotes unless single quotes
avoid escaping, explicit type hints when the type isn't obvious from the RHS
(`:=` only when it is). Class member order — signals → enums → constants →
static vars → `@export` vars → regular vars → `@onready` vars → static
methods → `_init`/`_enter_tree`/`_ready`/`_process`/`_physics_process` →
other overrides → public methods → private methods → inner classes — with
public before private throughout. Full rules, rationale, and the canonical
example class are in `references/gdscript_style.md`.

## C# style (quick reference)

PascalCase for namespaces, types, and all member-level identifiers (methods,
properties, constants, events) except private fields; camelCase for locals
and parameters; `_camelCase` for private fields. Allman brace style (opening
brace on its own line). 4-space soft-tab indentation, 100-char soft line
limit. `I`-prefix for interfaces (`IDamageable`); avoid Hungarian-style type
prefixes otherwise. `var` only when the type is obvious from the RHS. Full
guide (spacing rules, blank-line placement, modifier ordering) in
`references/csharp_style.md`.

## Project structure and version control

Group assets close to the scenes that use them rather than by asset type
globally; snake_case for all folders/files (C# scripts excepted — PascalCase
matching the class name) to dodge case-sensitivity export bugs; PascalCase for
node names. Keep third-party content under a top-level `addons/` folder unless
it's tightly coupled to one in-house asset (e.g., a purchased character rig).

Ignore `.godot/` and `*.translation` from VCS. Use Git LFS for binary assets
(models, textures, audio) — set it up *before* the first commit of those
files. Full folder-layout example, `.gdignore` usage, case-sensitivity
gotchas, and a ready-to-use Git LFS `.gitattributes` block are in
`references/project_setup.md`.
