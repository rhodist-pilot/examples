---
name: MenuRadioItem
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 62.92
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - ContextMenuRadioItem
  - DropdownMenuRadioItem
  - MenubarRadioItem
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuRadioItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuRadioItem"]{1.0000, 1.0000, 0.7143, 0.0714, 0.0000, 0.5000, 0.5667, 1.0000, 0.7500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onSelect, disabled, textValue, \_\_scopeMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 17 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 36253 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 31. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1082 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuItem"] --> c["MenuRadioItem"]
  c --> u0["ContextMenuRadioItem"]
  c --> u1["DropdownMenuRadioItem"]
  c --> u2["MenubarRadioItem"]
```

**Components built on MenuRadioItem**

- [ContextMenuRadioItem](radix-ui-react-context-menu-contextmenuradioitem.md)
- [DropdownMenuRadioItem](radix-ui-react-dropdown-menu-dropdownmenuradioitem.md)
- [MenubarRadioItem](radix-ui-react-menubar-menubarradioitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuRadioItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuRadioItem: [0.85, 0.63]
    DropdownMenuRadioItem: [0.85, 0.65]
    MenubarRadioItem: [0.85, 0.61]
    ContextMenuCheckboxItem: [0.69, 0.63]
    ContextMenuItem: [0.69, 0.63]
    ContextMenuSubTrigger: [0.69, 0.63]
    DropdownMenuCheckboxItem: [0.69, 0.65]
    DropdownMenuItem: [0.69, 0.65]
```

The most similar is ContextMenuRadioItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuRadioItem](radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu radio buttons. Both have a menu radio button that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [DropdownMenuRadioItem](radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu radio buttons. Both have a menu radio button that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [MenubarRadioItem](radix-ui-react-menubar-menubarradioitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu radio buttons. Both have a menu radio button that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [ContextMenuCheckboxItem](radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu radio button and ContextMenuCheckboxItem is a menu checkbox. |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu radio button and ContextMenuItem is a menu item. |
| [ContextMenuSubTrigger](radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu radio button and ContextMenuSubTrigger is a menu item. |
| [DropdownMenuCheckboxItem](radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu radio button and DropdownMenuCheckboxItem is a menu checkbox. |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu radio button and DropdownMenuItem is a menu item. |
