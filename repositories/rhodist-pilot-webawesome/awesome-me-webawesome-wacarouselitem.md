---
name: WaCarouselItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/carousel-item/carousel-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.08
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ButtonGroup
  - FloatButtonGroup
  - Select.Group
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WaCarouselItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCarouselItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaCarouselItem"]{1.0000, 1.0000, 1.0000, 0.0000, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaCarouselItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCarouselItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonGroup: [0.76, 0.42]
    FloatButtonGroup: [0.76, 0.36]
    Select.Group: [0.76, 0.54]
    ContextMenuGroup: [0.71, 0.43]
    ContextMenuRadioGroup: [0.71, 0.43]
    DropdownMenuGroup: [0.71, 0.45]
    DropdownMenuRadioGroup: [0.71, 0.45]
    MenubarGroup: [0.71, 0.41]
```

The most similar is ButtonGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonGroup](../rhodist-pilot-naive-ui/naive-ui-buttongroup.md) | naive-ui | Vue | 70.0 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [FloatButtonGroup](../rhodist-pilot-naive-ui/naive-ui-floatbuttongroup.md) | naive-ui | Vue | 66.6 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [Select.Group](../rhodist-pilot-spark-web/spark-ui-components-select-group.md) | @spark-ui/components | React | 77.4 | Both are groups. Both have a group that can show content, and have room for content in a group. | — |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | Only this one has room for content in a group. |
