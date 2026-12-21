---
name: Combobox.Group
repository: rhodist-pilot/spark-web
source: packages/components/src/combobox/ComboboxGroup.tsx
framework: React
written or installed: written
owner: none
score: 80.25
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
  - CheckboxGroup · @base-ui/react
  - CheckboxGroup · bits-ui
  - ChipGroup
  - Dropdown.Group
  - MenuCheckboxGroup
  - MenuGroup
  - SelectGroup
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Combobox.Group

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox.Group
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Group"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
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
- **Bundle size.** The raw bundle is 54193 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6986 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxGroupProvider"] --> c["Combobox.Group"]
  p1["GroupContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Combobox.Group
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox.Group: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup · bits-ui: [0.83, 0.28]
    MenuCheckboxGroup: [0.83, 0.27]
    MenuGroup: [0.83, 0.24]
    SelectGroup: [0.83, 0.24]
    BadgeGroup: [0.80, 0.47]
    ChipGroup: [0.80, 0.60]
    Dropdown.Group: [0.80, 0.49]
    CheckboxGroup · base-ui/react: [0.75, 0.49]
```

The most similar is CheckboxGroup · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only CheckboxGroup · bits-ui has room for content. |
| [MenuCheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only MenuCheckboxGroup has room for content. |
| [MenuGroup](../rhodist-pilot-bits-ui/bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only MenuGroup has room for content. |
| [SelectGroup](../rhodist-pilot-bits-ui/bits-ui-selectgroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only SelectGroup has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes. |
| [CheckboxGroup · @base-ui/react](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a group. |
