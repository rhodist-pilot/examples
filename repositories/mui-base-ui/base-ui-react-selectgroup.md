---
name: SelectGroup
repository: mui/base-ui
source: select/group/SelectGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.8
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Dropdown.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - Slider
  - SliderRoot
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectGroup"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SelectGroup.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectGroup.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectGroup.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["SelectGroupContext.Provider"] --> c["SelectGroup"]
```

## Similarity

```mermaid
quadrantChart
    title SelectGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.84, 0.44]
    MenuFilterGroup: [0.84, 0.44]
    MenuGroupPlain: [0.84, 0.31]
    SliderRoot: [0.84, 0.48]
    Slider: [0.81, 0.51]
    BadgeGroup: [0.79, 0.43]
    ChipGroup: [0.79, 0.56]
    Dropdown.Group: [0.79, 0.45]
```

The most similar is CheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | — |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | — |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | — |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | — |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only Slider has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content. | Only BadgeGroup has room for content in a group. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content. | Only ChipGroup has room for content in a group. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content. | Only Dropdown.Group has room for content in a group. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
