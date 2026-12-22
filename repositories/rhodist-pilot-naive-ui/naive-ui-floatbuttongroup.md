---
name: FloatButtonGroup
repository: rhodist-pilot/naive-ui
source: src/float-button-group/src/FloatButtonGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.64
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - ButtonGroup
  - Select.Group
  - WaCarouselItem
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FloatButtonGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatButtonGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FloatButtonGroup"]{1.0000, 1.0000, 0.4667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: left, right, top, bottom, shape, position. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: left, right, top, bottom, shape, position. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 18751 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title FloatButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonGroup: [0.76, 0.56]
    Select.Group: [0.76, 0.68]
    WaCarouselItem: [0.76, 0.64]
    ContextMenuGroup: [0.71, 0.57]
    ContextMenuRadioGroup: [0.71, 0.57]
    DropdownMenuGroup: [0.71, 0.59]
    DropdownMenuRadioGroup: [0.71, 0.59]
    MenubarGroup: [0.71, 0.55]
```

The most similar is ButtonGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonGroup](naive-ui-buttongroup.md) | naive-ui | Vue | 70.0 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [Select.Group](../rhodist-pilot-spark-web/spark-ui-components-select-group.md) | @spark-ui/components | React | 77.4 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [WaCarouselItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarouselitem.md) | @awesome.me/webawesome | Lit | 75.1 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
