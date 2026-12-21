---
name: Dropdown.Group
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownGroup.tsx
framework: React
written or installed: written
owner: none
score: 79.76
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Combobox.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - SelectGroup
  - SliderRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Dropdown.Group

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.Group
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dropdown.Group"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 53380 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6846 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropdownGroupProvider"] --> c["Dropdown.Group"]
  p1["GroupContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Dropdown.Group
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.Group: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeGroup: [0.84, 0.48]
    ChipGroup: [0.84, 0.61]
    Combobox.Group: [0.80, 0.51]
    CheckboxGroup: [0.79, 0.50]
    MenuFilterGroup: [0.79, 0.49]
    MenuGroupPlain: [0.79, 0.36]
    SelectGroup: [0.79, 0.55]
    SliderRoot: [0.79, 0.53]
```

The most similar is BadgeGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Combobox.Group](spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only Combobox.Group can appear only sometimes. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) | @base-ui/react | React | 82.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
