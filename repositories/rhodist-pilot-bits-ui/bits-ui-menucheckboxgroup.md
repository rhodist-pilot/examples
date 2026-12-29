---
name: MenuCheckboxGroup
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-checkbox-group.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.68
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Combobox.Group
  - Dropdown.Group
  - MenuGroup
  - SelectGroup
  - Slider
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuCheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuCheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["MenuCheckboxGroup"]{1.0000, 1.0000, 0.7500, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, children, child, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title MenuCheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuCheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.85, 0.51]
    MenuGroup: [0.85, 0.46]
    SelectGroup: [0.85, 0.46]
    Combobox.Group: [0.83, 0.73]
    BadgeGroup: [0.78, 0.70]
    ChipGroup: [0.78, 0.83]
    Dropdown.Group: [0.78, 0.72]
    Slider: [0.76, 0.77]
```

The most similar is CheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [MenuGroup](bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [SelectGroup](bits-ui-selectgroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content, and have room for content. | Only this one can appear only sometimes, and has room for content in a group. |
