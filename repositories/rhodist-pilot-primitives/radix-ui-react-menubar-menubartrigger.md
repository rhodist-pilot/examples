---
name: MenubarTrigger
repository: rhodist-pilot/primitives
source: packages/react/menubar/src/menubar.tsx
framework: React
written or installed: written
owner: none
score: 78.11
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# MenubarTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenubarTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenubarTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7692, 0.5000, 0.8681, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeMenubar, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **File size.** The component is 550 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `menubar.tsx:382`: Using a spread operator here creates a new object unnecessarily.
  - `menubar.tsx:639`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    ContextMenuItem: [0.62, 0.38]
    ContextMenuSubTrigger: [0.62, 0.38]
    DropdownMenuItem: [0.62, 0.40]
    DropdownMenuSubTrigger: [0.62, 0.40]
    MenubarItem: [0.62, 0.36]
    MenubarSubTrigger: [0.62, 0.36]
    MenuItem: [0.62, 0.28]
    MenuSubTrigger: [0.62, 0.22]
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
