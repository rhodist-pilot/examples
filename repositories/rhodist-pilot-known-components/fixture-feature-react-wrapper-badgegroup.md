---
name: BadgeGroup
repository: rhodist-pilot/known-components
source: feature-react-wrapper/src/Badge/Badge.tsx
framework: React
written or installed: written
owner: none
score: 78.51
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - input documentation
  - labels from page
  - null tolerance
  - style overrides
  - usage examples
  - visual regression baseline
very similar components:
  - CheckboxGroup
  - ChipGroup
  - Combobox.Group
  - Dropdown.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - SelectGroup
  - SliderRoot
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# BadgeGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BadgeGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["BadgeGroup"]{0.7500, 1.0000, 1.0000, 0.5625, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title BadgeGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BadgeGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipGroup: [0.84, 0.63]
    Dropdown.Group: [0.84, 0.52]
    Combobox.Group: [0.80, 0.53]
    CheckboxGroup: [0.79, 0.54]
    MenuFilterGroup: [0.79, 0.51]
    MenuGroupPlain: [0.79, 0.40]
    SelectGroup: [0.79, 0.59]
    SliderRoot: [0.79, 0.55]
```

The most similar is ChipGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipGroup](fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only Combobox.Group can appear only sometimes. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |
| [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content in a group. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
