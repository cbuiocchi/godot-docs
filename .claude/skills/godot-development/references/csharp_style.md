# C# style guide

Source: `tutorials/scripting/c_sharp/c_sharp_style_guide.rst`. This is the
convention Godot's own C# contributors follow; adopt it for project C# code
unless the project already has an established, consistent alternative.
Godot currently targets **C# 12.0** (.NET 8.0 baseline) — avoid C# 13+-only
features until that baseline moves.

## Formatting

- LF line endings; single trailing newline (except `.csproj` files); UTF-8
  without BOM; **4-space soft tabs** (not literal tabs, unlike GDScript);
  consider wrapping lines past 100 chars.
- **Allman brace style** — opening brace on its own line, matching the
  control statement's indentation:
  ```csharp
  // Use this:
  if (x > 0)
  {
      DoSomething();
  }

  // Not this:
  if (x > 0) {
      DoSomething();
  }
  ```
- You *may* keep braces on one line for: simple property accessors, simple
  object/array/collection initializers, and abstract auto property/indexer/
  event declarations.
  ```csharp
  public interface MyInterface
  {
      int MyProperty { get; set; }
  }

  public class MyClass : ParentClass
  {
      public int Value
      {
          get { return 0; }
          set { ArrayValue = new [] {value}; }
      }
  }
  ```
- Blank line: after the `using` block, between method/property/inner-type
  declarations, at end of file. Group related field/constant declarations
  together, with a blank line between distinct groups.
- No blank line: right after `{`, right before `}`, after a comment block,
  or stacked adjacent to another blank line.

## Spacing

Insert a space: around binary/ternary operators; between an opening paren
and `if`/`for`/`foreach`/`catch`/`while`/`lock`/`using`; before and inside a
single-line accessor block; between accessors on one line; after a
non-trailing comma; after the `;` in a `for` header; after the colon in a
single-line `case`; around a colon in a type declaration; around a lambda
arrow; after `//` (and before it if trailing); after `{`/before `}` in a
single-line initializer.

Don't insert a space after a type-cast's closing parenthesis: `(int)MyProperty`.

## Naming conventions

- **PascalCase**: namespaces, type names, and all member-level identifiers
  (methods, properties, constants, events) — *except* private fields.
- **camelCase**: locals, method parameters.
- **`_camelCase`**: private fields (underscore prefix; not used for methods
  or properties).
- Two-letter acronyms (`UI`) stay fully uppercase where PascalCase is
  expected, fully lowercase otherwise. `Id` is *not* an acronym — treat it
  as a normal word (`Id`, not `ID`).
- Avoid type-name prefixes on identifiers (`string strText` is discouraged).
  Exception: interfaces get an `I` prefix (`IDamageable`, `IInventoryHolder`).
- Prefer descriptive names over aggressively shortened ones —
  `FindNearbyEnemy()?.Damage(weaponDamage)`, not `FindNode()?.Change(wpnDmg)`.

```csharp
namespace ExampleProject
{
    public class PlayerCharacter
    {
        public const float DefaultSpeed = 10f;
        public float CurrentSpeed { get; set; }
        protected int HitPoints;

        private Vector3 _aimingAt;

        private void CalculateWeaponDamage()
        {
        }
    }
}
```

## Member and local variables

- Don't declare a field for something only used inside one method — keep it
  local, declared as close as possible to first use.
- `var` is fine **only** when the type is obvious from the right-hand side:
  ```csharp
  var direction = new Vector2(1, 0);   // OK
  var value = (int)speed;              // OK
  var text = "Some value";             // OK

  var value = GetValue();              // avoid — type not obvious
  var velocity = direction * 1.5;      // avoid
  var value = 1.5;                     // avoid — could be float or Godot's
                                        // real_t (double or float depending
                                        // on build config); be explicit
  ```

## Other conventions

- Always use explicit access modifiers (don't rely on C#'s defaults).
- Prefer properties over public/non-private fields.
- Modifier order: `public`/`protected`/`private`/`internal`/`virtual`/
  `override`/`abstract`/`new`/`static`/`readonly`.
- Drop fully-qualified names and unnecessary `this.` when not needed to
  disambiguate.
- Remove unused `using` statements and unnecessary parentheses.
- Omit a type's default initial value when it's redundant.
- Prefer null-conditional operators / type initializers for compactness where
  they don't hurt readability.
- Use a safe cast (`as`, with a null-check) when the value's type is
  genuinely uncertain at that point; use a direct cast when it isn't.
