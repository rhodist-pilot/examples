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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 54.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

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
    CheckboxGroup · base-ui/react: [0.75, 0.51]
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
| [CheckboxGroup · @base-ui/react](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a group. |
