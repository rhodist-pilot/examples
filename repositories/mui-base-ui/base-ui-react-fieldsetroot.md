---
name: FieldsetRoot
repository: mui/base-ui
source: fieldset/root/FieldsetRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.21
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - MenuFilterRadioGroup
  - MenuRadioGroupPlain
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FieldsetRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FieldsetRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FieldsetRoot"]{1.0000, 1.0000, 0.8500, 0.4286, 0.8572, 0.9167, 1.0000, 0.2500, 0.7500, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FieldsetRoot.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FieldsetRoot.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FieldsetRoot.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["FieldsetRootContext.Provider"] --> c["FieldsetRoot"]
```

## Similarity

```mermaid
quadrantChart
    title FieldsetRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FieldsetRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuFilterRadioGroup: [0.86, 0.43]
    MenuRadioGroupPlain: [0.86, 0.43]
    CheckboxGroup: [0.62, 0.44]
    MenuFilterGroup: [0.62, 0.43]
    MenuGroupPlain: [0.62, 0.31]
    SelectGroup: [0.62, 0.49]
    SliderRoot: [0.62, 0.48]
    Slider: [0.59, 0.50]
```

The most similar is MenuFilterRadioGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuFilterRadioGroup](base-ui-react-menufilterradiogroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) | @base-ui/react | React | 78.8 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 82.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. Only Slider has room for content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
