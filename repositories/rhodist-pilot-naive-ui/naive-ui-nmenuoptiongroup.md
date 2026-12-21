---
name: NMenuOptionGroup
repository: rhodist-pilot/naive-ui
source: src/menu/src/MenuOptionGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.4
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NMenuOptionGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NMenuOptionGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NMenuOptionGroup"]{1.0000, 1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'tmNode', 'tmNodes', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tmNode, tmNodes. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: tmNode, tmNodes. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 162296 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23078 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 275.7 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `MenuOptionGroup.tsx:3`: Identifier 'Fragment' is imported but never used.

## Similarity

```mermaid
quadrantChart
    title NMenuOptionGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NMenuOptionGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuGroup: [0.30, 0.61]
    ContextMenuRadioGroup: [0.30, 0.61]
    DropdownMenuGroup: [0.30, 0.62]
    DropdownMenuRadioGroup: [0.30, 0.62]
    MenubarGroup: [0.30, 0.59]
    MenubarRadioGroup: [0.30, 0.59]
    MenuGroup: [0.30, 0.42]
    MenuRadioGroup: [0.30, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both can show content, and have a group. | Only ContextMenuGroup has a group that can show content. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both can show content, and have a group. | Only ContextMenuRadioGroup has a group that can show content. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both can show content, and have a group. | Only DropdownMenuGroup has a group that can show content. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both can show content, and have a group. | Only DropdownMenuRadioGroup has a group that can show content. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both can show content, and have a group. | Only MenubarGroup has a group that can show content. |
| [MenubarRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both can show content, and have a group. | Only MenubarRadioGroup has a group that can show content. |
| [MenuGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menugroup.md) | @radix-ui/react-menu | React | 59.9 | Both are groups. Both can show content, and have a group. | Only MenuGroup has a group that can show content. |
| [MenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menuradiogroup.md) | @radix-ui/react-menu | React | 51.9 | Both are groups. Both can show content, and have a group. | Only MenuRadioGroup has a group that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
