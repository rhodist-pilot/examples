---
name: MenuFilterGroup
repository: mui/base-ui
source: menu/filter-root/MenuFilterGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.96
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - style overrides
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Dropdown.Group
  - MenuGroupPlain
  - SelectGroup
  - Slider
  - SliderRoot
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuFilterGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuFilterGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["MenuFilterGroup"]{1.0000, 1.0000, 0.0000, 0.8572, 0.9167, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 19715 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 12.1 KB of code from outside its repository, most of it from use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FilterDropdownGroupContext.Provider"] --> c["MenuFilterGroup"]
  p1["MenuGroupPlain"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MenuFilterGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuFilterGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.84, 0.51]
    MenuGroupPlain: [0.84, 0.38]
    SelectGroup: [0.84, 0.56]
    SliderRoot: [0.84, 0.55]
    Slider: [0.81, 0.57]
    BadgeGroup: [0.79, 0.49]
    ChipGroup: [0.79, 0.62]
    Dropdown.Group: [0.79, 0.51]
```

The most similar is CheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | — |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | — |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 82.8 | Both are groups. Both have a group that can carry a label and show content. | — |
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
