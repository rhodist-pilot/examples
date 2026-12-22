---
name: MenuFilterRadioGroup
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
  - FieldsetRoot
  - MenuRadioGroupPlain
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MenuFilterRadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuFilterRadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["MenuFilterRadioGroup"]{1.0000, 1.0000, 0.0000, 0.8572, 0.9167, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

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
  p0["FilterDropdownGroupContext.Provider"] --> c["MenuFilterRadioGroup"]
  p1["MenuRadioGroupPlain"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MenuFilterRadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuFilterRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldsetRoot: [0.86, 0.59]
    MenuRadioGroupPlain: [0.86, 0.52]
    CheckboxGroup: [0.62, 0.53]
    MenuFilterGroup: [0.62, 0.50]
    MenuGroupPlain: [0.62, 0.39]
    SelectGroup: [0.62, 0.58]
    SliderRoot: [0.62, 0.55]
    Slider: [0.59, 0.57]
```

The most similar is FieldsetRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldsetRoot](base-ui-react-fieldsetroot.md) | @base-ui/react | React | 84.2 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) | @base-ui/react | React | 80.4 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. Only Slider has room for content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
