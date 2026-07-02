# GDScript style guide

Source: `tutorials/scripting/gdscript/gdscript_styleguide.rst`. Inspired by
PEP 8. Treat as defaults, not hard rules — consistency within a project/team
beats strict adherence when they conflict. Godot's built-in script editor
already applies most of this by default; let it.

## Canonical example

```gdscript
class_name StateMachine
extends Node
## Hierarchical State machine for the player.
##
## Initializes states and delegates engine callbacks ([method Node._physics_process],
## [method Node._unhandled_input]) to the state.

signal state_changed(previous, new)

@export var initial_state: Node
var is_active = true:
    set = set_is_active

@onready var _state = initial_state:
    set = set_state
@onready var _state_name = _state.name


func _init():
    add_to_group("state_machine")


func _enter_tree():
    print("this happens before the ready method!")


func _ready():
    state_changed.connect(_on_state_changed)
    _state.enter()


func _unhandled_input(event):
    _state.unhandled_input(event)


func _physics_process(delta):
    _state.physics_process(delta)


func transition_to(target_state_path, msg={}):
    if not has_node(target_state_path):
        return

    var target_state = get_node(target_state_path)
    assert(target_state.is_composite == false)

    _state.exit()
    self._state = target_state
    _state.enter(msg)
    Events.player_state_changed.emit(_state.name)


func set_is_active(value):
    is_active = value
    set_physics_process(value)
    set_process_unhandled_input(value)
    set_block_signals(not value)


func set_state(value):
    _state = value
    _state_name = _state.name


func _on_state_changed(previous, new):
    print("state changed")
    state_changed.emit()


class State:
    var foo = 0

    func _init():
        print("Hello!")
```

## Formatting

- **Encoding**: LF line endings, single trailing newline, UTF-8 without BOM,
  tabs (not spaces) for indentation — all editor defaults, don't fight them.
- **Indentation**: each level is exactly one greater than its containing
  block. Continuation lines (a statement wrapped across multiple lines) use
  **2** indent levels so they're visually distinct from a new block; array,
  dictionary, and enum literals are the exception and use **1** level.
  ```gdscript
  effect.interpolate_property(sprite, "transform/scale",
          sprite.get_scale(), Vector2(2.0, 2.0), 0.3,
          Tween.TRANS_QUAD, Tween.EASE_OUT)

  var party = [
      "Godot",
      "Godette",
      "Steve",
  ]
  ```
- **Trailing comma**: always on the last item of a multiline array/dict/enum
  (cleaner diffs when appending); never on single-line literals
  (`[1, 2, 3]`, not `[1, 2, 3,]`).
- **Blank lines**: two blank lines around function/class definitions; one
  blank line inside a function to separate logical sections.
- **Line length**: hard cap 100 chars; prefer staying under 80 where
  practical (helps side-by-side diffing on small screens).
- **One statement per line** — including conditionals. Sole exception is the
  ternary: `next_state = "idle" if is_on_floor() else "fall"`.
- **Wrapping long conditionals**: use parentheses (not trailing backslashes —
  a stray backslash on the last line is an easy bug), and put `and`/`or` at
  the *start* of the continuation line, not the end of the previous one.
  ```gdscript
  if (
          position.x > 200 and position.x < 400
          and position.y > 300 and position.y < 400
  ):
      pass
  ```
- **Avoid unnecessary parentheses** in expressions/conditions —
  `if is_colliding():`, not `if (is_colliding()):`.
- **Boolean operators**: `and`/`or`/`not`, never `&&`/`||`/`!`. Parens are
  fine to disambiguate long expressions: `if (foo and bar) or not baz:`.
- **Comments**: `#`/`##` need a leading space (`# comment`, not `#comment`);
  code commented *out* should NOT have that space, so it's visually
  distinguishable from a real comment. `#region`/`#endregion` markers must be
  exact, no leading space. Prefer full-line comments over inline trailing
  ones; inline is only for a few words.
- **Whitespace**: one space around operators and after commas; no space
  before `[`/`(`; single-line dict literals get a space after `{` and before
  `}` (`{ key = "value" }`) so they read differently from arrays; never align
  assignments with extra spaces.
- **Quotes**: double quotes by default; switch to single quotes only when it
  avoids escaping (`'hello "world"'`); on a tie, prefer double.
- **Numbers**: never drop the leading/trailing zero (`0.234`, `13.0`, not
  `.234`/`13.`); lowercase hex digits (`0xfb8c0b`); use `_` separators for
  large literals (`1_234_567_890`), skip them under ~1,000,000.

## Naming conventions

| Type | Convention | Example |
|---|---|---|
| File names | snake_case | `yaml_parser.gd` |
| Class names | PascalCase | `class_name YAMLParser` |
| Node names | PascalCase | `Camera3D`, `Player` |
| Functions | snake_case | `func load_level():` |
| Variables | snake_case | `var particle_effect` |
| Signals | snake_case, past tense | `signal door_opened` |
| Constants | CONSTANT_CASE | `const MAX_SPEED = 200` |
| Enum names | PascalCase, singular | `enum Element` |
| Enum members | CONSTANT_CASE | `EARTH, WATER, AIR, FIRE` |

- File name for a named class is the snake_case of its `class_name`
  (`class_name Weapon` → `weapon.gd`) — mirrors how the engine's own C++
  files are named, and sidesteps Windows→other-OS case-sensitivity bugs on
  export.
- Loading a class into a constant/variable still uses PascalCase, since it's
  standing in for a type: `const Weapon = preload("res://weapon.gd")`.
- Prefix a single underscore on virtual methods meant to be overridden,
  private functions, and private variables: `var _counter`, `func
  _recalculate_path():`.
- Enums: one member per line (not `{ EARTH, WATER, AIR, FIRE }` on one line)
  — makes room for per-item doc comments and produces cleaner diffs when
  members are added/removed later.

## Code order

```
01. @tool, @icon, @static_unload
02. class_name
03. extends
04. ## doc comment

05. signals
06. enums
07. constants
08. static variables
09. @export variables
10. remaining regular variables
11. @onready variables

12. _static_init()
13. remaining static methods
14. overridden built-in virtual methods:
    1. _init()
    2. _enter_tree()
    3. _ready()
    4. _process()
    5. _physics_process()
    6. remaining virtual methods
15. overridden custom methods
16. remaining methods
17. inner classes
```

Within methods and variables, public comes before private. The rationale:
properties/signals before methods, public before private, virtual callbacks
before the rest of the interface, and construction (`_init`/`_ready`) before
anything that mutates the object at runtime — reading top-to-bottom should
tell a new reader how the object comes into existence before it tells them
how it behaves later.

- Class declaration order: `@tool` (if editor-run) → `@icon` → `@abstract`
  (if applicable, right before `class_name`) → `class_name` → `extends` →
  doc comment block.
- Don't declare a member variable for something only used inside one method —
  keep it local, declared as close as possible to first use.
- `_init()` then `_ready()` come before other virtual callbacks
  (`_unhandled_input`, `_physics_process`, ...), which come before the rest
  of the class's public/private interface.

## Static typing

- Explicit type hint: `var health: int = 0`. Return type: `func
  heal(amount: int) -> void:`.
- Inferred type (`:=`): use when the type is unambiguous from the RHS
  (`var direction := Vector3(1, 2, 3)`). Don't use it where the type could be
  read multiple ways (`var health := 0` — int or float intended?) — be
  explicit there instead.
- Skip a redundant type hint when `:=` already makes it obvious
  (`var direction: Vector3 = Vector3(1, 2, 3)` repeats itself for nothing).
- Some calls (notably `get_node()`) can't be inferred without the target
  scene/script already loaded in memory and will silently type as `Node`
  instead of the real subtype — pin the type explicitly, or use `as` to cast
  and let inference pick it up from there:
  ```gdscript
  @onready var health_bar: ProgressBar = get_node("UI/LifeBar")
  # or
  @onready var health_bar := get_node("UI/LifeBar") as ProgressBar
  ```
  Note `as` is more "type-safe" in the static-analysis sense but less
  null-safe at runtime — a failed cast silently becomes `null` rather than
  raising an error/warning.
