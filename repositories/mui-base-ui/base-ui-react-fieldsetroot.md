---
name: FieldsetRoot
repository: mui/base-ui
source: fieldset/root/FieldsetRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.17
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# FieldsetRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FieldsetRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FieldsetRoot"]{1.0000, 1.0000, 0.8500, 0.4286, 0.8572, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    MenuFilterRadioGroup: [0.86, 0.41]
    MenuRadioGroupPlain: [0.86, 0.44]
    CheckboxGroup: [0.62, 0.45]
    MenuFilterGroup: [0.62, 0.41]
    MenuGroupPlain: [0.62, 0.31]
    SelectGroup: [0.62, 0.49]
    SliderRoot: [0.62, 0.46]
    Slider: [0.59, 0.48]
```

The most similar is MenuFilterRadioGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuFilterRadioGroup](base-ui-react-menufilterradiogroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) | @base-ui/react | React | 80.4 | Both are groups. Both have a group that can be disabled, carry a label and show content. | — |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [SliderRoot](base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only this one has a group that can be disabled. Only Slider has room for content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
