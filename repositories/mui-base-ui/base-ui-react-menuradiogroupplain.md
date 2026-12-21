---
name: MenuRadioGroupPlain
repository: mui/base-ui
source: menu/radio-group/MenuRadioGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.82
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - typed inputs
very similar components:
  - FieldsetRoot
  - MenuFilterRadioGroup
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuRadioGroupPlain

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioGroupPlain
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuRadioGroupPlain"]{1.0000, 1.0000, 0.7143, 0.0000, 0.8572, 0.9167, 1.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, value, defaultValue, onValueChange, disabled, style, aria-labelledby. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'value', 'defaultValue', 'onValueChange', 'style', 'aria-labelledby', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, value, defaultValue, onValueChange, disabled, style, aria-labelledby. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MenuRadioGroup.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioGroup.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioGroup.mjs:22`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["MenuGroupContext.Provider"] --> c["MenuRadioGroupPlain"]
  p1["MenuRadioGroupContext.Provider"] --> c
  c --> u0["MenuFilterRadioGroup"]
```

**Components built on MenuRadioGroupPlain**

- [MenuFilterRadioGroup](base-ui-react-menufilterradiogroup.md)

## Similarity

```mermaid
quadrantChart
    title MenuRadioGroupPlain
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioGroupPlain: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldsetRoot: [0.86, 0.57]
    MenuFilterRadioGroup: [0.86, 0.50]
    CheckboxGroup: [0.62, 0.51]
    MenuFilterGroup: [0.62, 0.50]
    MenuGroupPlain: [0.62, 0.38]
    SelectGroup: [0.62, 0.57]
    SliderRoot: [0.62, 0.55]
    Slider: [0.59, 0.57]
```

The most similar is FieldsetRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldsetRoot](base-ui-react-fieldsetroot.md) | @base-ui/react | React | 83.2 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [MenuFilterRadioGroup](base-ui-react-menufilterradiogroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 82.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. Only Slider has room for content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
