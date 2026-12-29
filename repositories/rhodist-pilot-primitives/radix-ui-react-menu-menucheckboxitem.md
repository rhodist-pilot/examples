---
name: MenuCheckboxItem
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 64.52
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
  - ContextMenuCheckboxItem
  - DropdownMenuCheckboxItem
  - MenubarCheckboxItem
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuCheckboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuCheckboxItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuCheckboxItem"]{1.0000, 1.0000, 0.8214, 0.0714, 0.0000, 0.5000, 0.5667, 1.0000, 0.8333, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, onCheckedChange, onSelect, disabled, textValue, \_\_scopeMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 17 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 36.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 31 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1082 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuItem"] --> c["MenuCheckboxItem"]
  c --> u0["ContextMenuCheckboxItem"]
  c --> u1["DropdownMenuCheckboxItem"]
  c --> u2["MenubarCheckboxItem"]
```

**Components built on MenuCheckboxItem**

- [ContextMenuCheckboxItem](radix-ui-react-context-menu-contextmenucheckboxitem.md)
- [DropdownMenuCheckboxItem](radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md)
- [MenubarCheckboxItem](radix-ui-react-menubar-menubarcheckboxitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuCheckboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuCheckboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuCheckboxItem: [0.85, 0.60]
    DropdownMenuCheckboxItem: [0.85, 0.62]
    MenubarCheckboxItem: [0.85, 0.59]
    ContextMenuItem: [0.69, 0.60]
    ContextMenuRadioItem: [0.69, 0.60]
    ContextMenuSubTrigger: [0.69, 0.60]
    DropdownMenuItem: [0.69, 0.62]
    DropdownMenuRadioItem: [0.69, 0.62]
```

The most similar is ContextMenuCheckboxItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuCheckboxItem](radix-ui-react-context-menu-contextmenucheckboxitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [DropdownMenuCheckboxItem](radix-ui-react-dropdown-menu-dropdownmenucheckboxitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [MenubarCheckboxItem](radix-ui-react-menubar-menubarcheckboxitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu checkboxes. Both have a menu checkbox that can show content, have a menu item that can react to focus and react to hover, and have text that can react to focus. | — |
| [ContextMenuItem](radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuItem is a menu item. |
| [ContextMenuRadioItem](radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuRadioItem is a menu radio button. |
| [ContextMenuSubTrigger](radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and ContextMenuSubTrigger is a menu item. |
| [DropdownMenuItem](radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuItem is a menu item. |
| [DropdownMenuRadioItem](radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a menu item that can react to focus, react to hover and show content, and have text that can react to focus. | This one is a menu checkbox and DropdownMenuRadioItem is a menu radio button. |
