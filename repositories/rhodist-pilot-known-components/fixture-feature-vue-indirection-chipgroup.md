---
name: ChipGroup
repository: rhodist-pilot/known-components
source: feature-vue-indirection/src/Chip/Chip.ts
framework: Vue
written or installed: written
owner: none
score: 86.31
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - typed inputs
  - usage examples
  - visual regression baseline
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - Combobox.Group
  - Dropdown.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - SelectGroup
  - SliderRoot
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ChipGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ChipGroup"]{1.0000, 1.0000, 0.8000, 0.6875, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tone. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeGroup: [0.84, 0.37]
    Dropdown.Group: [0.84, 0.39]
    Combobox.Group: [0.80, 0.40]
    CheckboxGroup: [0.79, 0.41]
    MenuFilterGroup: [0.79, 0.38]
    MenuGroupPlain: [0.79, 0.27]
    SelectGroup: [0.79, 0.46]
    SliderRoot: [0.79, 0.42]
```

The most similar is BadgeGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeGroup](fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only Combobox.Group can appear only sometimes. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
