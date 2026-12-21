---
name: ContextMenuSubTrigger
repository: rhodist-pilot/primitives
source: packages/react/context-menu/src/context-menu.tsx
framework: React
written or installed: written
owner: none
score: 70.7
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ContextMenuItem
  - DropdownMenuItem
  - DropdownMenuSubTrigger
  - MenubarItem
  - MenubarSubTrigger
  - MenuItem
  - MenuSubTrigger
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ContextMenuSubTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuSubTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuSubTrigger"]{1.0000, 0.8000, 0.0714, 0.7400, 0.7857, 0.8642, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeContextMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 444 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `context-menu.tsx:276`: Using a spread operator here creates a new object unnecessarily.
  - `context-menu.tsx:527`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.SubTrigger"] --> c["ContextMenuSubTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title ContextMenuSubTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuSubTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuItem: [0.84, 0.50]
    DropdownMenuItem: [0.84, 0.52]
    DropdownMenuSubTrigger: [0.84, 0.52]
    MenubarItem: [0.84, 0.48]
    MenubarSubTrigger: [0.84, 0.48]
    MenuItem: [0.84, 0.40]
    MenuSubTrigger: [0.84, 0.34]
    ContextMenuCheckboxItem: [0.69, 0.50]
```

The most similar is ContextMenuItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [DropdownMenuSubTrigger](radix-ui-react-dropdown-menu-dropdownmenusubtrigger.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [MenubarItem](radix-ui-react-menubar-menubaritem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [MenubarSubTrigger](radix-ui-react-menubar-menubarsubtrigger.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [MenuItem](radix-ui-react-menu-menuitem.md) | @radix-ui/react-menu | React | 64.8 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [MenuSubTrigger](radix-ui-react-menu-menusubtrigger.md) | @radix-ui/react-menu | React | 61.4 | Both are menu items. Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | — |
| [ContextMenuCheckboxItem](radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu item and ContextMenuCheckboxItem is a menu checkbox. |
