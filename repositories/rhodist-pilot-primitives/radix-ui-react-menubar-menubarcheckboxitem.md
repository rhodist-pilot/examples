---
name: MenubarCheckboxItem
repository: rhodist-pilot/primitives
source: packages/react/menubar/src/menubar.tsx
framework: React
written or installed: written
owner: none
score: 69.76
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
very similar components:
  - ContextMenuCheckboxItem
  - DropdownMenuCheckboxItem
  - MenuCheckboxItem
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenubarCheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenubarCheckboxItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenubarCheckboxItem"]{1.0000, 0.8000, 0.0714, 0.7000, 0.5000, 0.8681, 1.0000, 0.0000, 0.7500, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeMenubar. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 17447 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 550 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `menubar.tsx:382`: Using a spread operator here creates a new object unnecessarily.
  - `menubar.tsx:639`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.CheckboxItem"] --> c["MenubarCheckboxItem"]
```

## Similarity

```mermaid
quadrantChart
    title MenubarCheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenubarCheckboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuCheckboxItem: [0.85, 0.52]
    DropdownMenuCheckboxItem: [0.85, 0.54]
    MenuCheckboxItem: [0.85, 0.41]
    ContextMenuItem: [0.69, 0.52]
    ContextMenuRadioItem: [0.69, 0.52]
    ContextMenuSubTrigger: [0.69, 0.52]
    DropdownMenuItem: [0.69, 0.54]
    DropdownMenuRadioItem: [0.69, 0.54]
```

The most similar is ContextMenuCheckboxItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuCheckboxItem](radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [DropdownMenuCheckboxItem](radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [MenuCheckboxItem](radix-ui-react-menu-menucheckboxitem.md) | @radix-ui/react-menu | React | 64.5 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuItem is a menu item. |
| [ContextMenuRadioItem](radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuRadioItem is a menu radio button. |
| [ContextMenuSubTrigger](radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuSubTrigger is a menu item. |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuItem is a menu item. |
| [DropdownMenuRadioItem](radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuRadioItem is a menu radio button. |
