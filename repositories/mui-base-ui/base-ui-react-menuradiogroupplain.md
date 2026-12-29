---
name: MenuRadioGroupPlain
repository: mui/base-ui
source: menu/radio-group/MenuRadioGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.37
findings:
  - component description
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
rhodist version: source-104857db1256
---

# MenuRadioGroupPlain

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioGroupPlain
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuRadioGroupPlain"]{1.0000, 1.0000, 0.7143, 0.0000, 0.8572, 0.9167, 1.0000, 0.6667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: render, className, value, defaultValue, onValueChange, disabled, style, aria-labelledby. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: render, className, value, defaultValue, onValueChange, style, aria-labelledby. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: render, className, value, defaultValue, onValueChange, disabled, style, aria-labelledby. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    FieldsetRoot: [0.86, 0.56]
    MenuFilterRadioGroup: [0.86, 0.48]
    CheckboxGroup: [0.62, 0.51]
    MenuFilterGroup: [0.62, 0.48]
    MenuGroupPlain: [0.62, 0.37]
    SelectGroup: [0.62, 0.56]
    SliderRoot: [0.62, 0.52]
    Slider: [0.59, 0.55]
```

The most similar is FieldsetRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldsetRoot](base-ui-react-fieldsetroot.md) | @base-ui/react | React | 84.2 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [MenuFilterRadioGroup](base-ui-react-menufilterradiogroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. Only Slider has room for content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
