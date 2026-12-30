---
name: ContextMenuCheckboxItem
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
  - DropdownMenuCheckboxItem
  - MenubarCheckboxItem
  - MenuCheckboxItem
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ContextMenuCheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuCheckboxItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuCheckboxItem"]{1.0000, 0.8000, 0.0714, 0.7400, 0.7857, 0.8642, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeContextMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 444 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `context-menu.tsx:276`: Using a spread operator here creates a new object unnecessarily.
  - `context-menu.tsx:527`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.CheckboxItem"] --> c["ContextMenuCheckboxItem"]
```

## Similarity

```mermaid
quadrantChart
    title ContextMenuCheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuCheckboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuCheckboxItem: [0.85, 0.52]
    MenubarCheckboxItem: [0.85, 0.48]
    MenuCheckboxItem: [0.85, 0.40]
    ContextMenuItem: [0.69, 0.50]
    ContextMenuRadioItem: [0.69, 0.50]
    ContextMenuSubTrigger: [0.69, 0.50]
    DropdownMenuItem: [0.69, 0.52]
    DropdownMenuRadioItem: [0.69, 0.52]
```

The most similar is DropdownMenuCheckboxItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenuCheckboxItem](radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [MenubarCheckboxItem](radix-ui-react-menubar-menubarcheckboxitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [MenuCheckboxItem](radix-ui-react-menu-menucheckboxitem.md) | @radix-ui/react-menu | React | 64.5 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuItem is a menu item. |
| [ContextMenuRadioItem](radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuRadioItem is a menu radio button. |
| [ContextMenuSubTrigger](radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuSubTrigger is a menu item. |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuItem is a menu item. |
| [DropdownMenuRadioItem](radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuRadioItem is a menu radio button. |
