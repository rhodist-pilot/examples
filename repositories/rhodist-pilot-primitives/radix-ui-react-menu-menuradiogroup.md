---
name: MenuRadioGroup
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 51.9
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
  - ContextMenuGroup
  - ContextMenuRadioGroup
  - DropdownMenuGroup
  - DropdownMenuRadioGroup
  - MenubarGroup
  - MenubarRadioGroup
  - MenuGroup
  - NumberFieldGroup
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuRadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuRadioGroup"]{1.0000, 0.7857, 0.0714, 0.0000, 0.5000, 0.5667, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, onValueChange, \_\_scopeMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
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

### Impact

```mermaid
flowchart LR
  p0["MenuGroup"] --> c["MenuRadioGroup"]
  c --> u0["ContextMenuRadioGroup"]
  c --> u1["DropdownMenuRadioGroup"]
  c --> u2["MenubarRadioGroup"]
```

**Components built on MenuRadioGroup**

- [ContextMenuRadioGroup](radix-ui-react-context-menu-contextmenuradiogroup.md)
- [DropdownMenuRadioGroup](radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md)
- [MenubarRadioGroup](radix-ui-react-menubar-menubarradiogroup.md)

## Similarity

```mermaid
quadrantChart
    title MenuRadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuGroup: [0.75, 0.81]
    ContextMenuRadioGroup: [0.75, 0.81]
    DropdownMenuGroup: [0.75, 0.83]
    DropdownMenuRadioGroup: [0.75, 0.83]
    MenubarGroup: [0.75, 0.80]
    MenubarRadioGroup: [0.75, 0.80]
    MenuGroup: [0.75, 0.65]
    NumberFieldGroup: [0.75, 0.97]
```

The most similar is ContextMenuGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuGroup](radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | — |
| [ContextMenuRadioGroup](radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | — |
| [DropdownMenuGroup](radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | — |
| [DropdownMenuRadioGroup](radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | — |
| [MenubarGroup](radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | — |
| [MenubarRadioGroup](radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | — |
| [MenuGroup](radix-ui-react-menu-menugroup.md) | @radix-ui/react-menu | React | 60.7 | Both are groups. Both have a group that can show content. | — |
| [NumberFieldGroup](../mui-base-ui/base-ui-react-numberfieldgroup.md) | @base-ui/react | React | 84.6 | Both are groups. Both have a group that can show content. | — |
