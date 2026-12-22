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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onValueChange, \_\_scopeMenu. _Effort: small._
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

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
