---
name: MenubarTrigger
repository: rhodist-pilot/primitives
source: packages/react/menubar/src/menubar.tsx
framework: React
written or installed: written
owner: none
score: 79.45
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenubarTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenubarTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenubarTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7692, 0.5000, 0.8681, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeMenubar, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **File size.** The component is 550 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `menubar.tsx:382`: Using a spread operator here creates a new object unnecessarily.
  - `menubar.tsx:639`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.Anchor"] --> c["MenubarTrigger"]
  p1["Primitive.button"] --> c
  p2["RovingFocusGroup.Item"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MenubarTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenubarTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuItem: [0.62, 0.35]
    ContextMenuSubTrigger: [0.62, 0.35]
    DropdownMenuItem: [0.62, 0.37]
    DropdownMenuSubTrigger: [0.62, 0.37]
    MenubarItem: [0.62, 0.34]
    MenubarSubTrigger: [0.62, 0.34]
    MenuItem: [0.62, 0.26]
    MenuSubTrigger: [0.62, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [ContextMenuSubTrigger](radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [DropdownMenuSubTrigger](radix-ui-react-dropdown-menu-dropdownmenusubtrigger.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [MenubarItem](radix-ui-react-menubar-menubaritem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [MenubarSubTrigger](radix-ui-react-menubar-menubarsubtrigger.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [MenuItem](radix-ui-react-menu-menuitem.md) | @radix-ui/react-menu | React | 64.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
| [MenuSubTrigger](radix-ui-react-menu-menusubtrigger.md) | @radix-ui/react-menu | React | 61.4 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | Only this one has a menu item that can respond to keys, control another part and open and close. |
