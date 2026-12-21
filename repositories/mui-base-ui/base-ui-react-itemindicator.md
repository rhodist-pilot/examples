---
name: ItemIndicator
repository: mui/base-ui
source: utils/ItemIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.15
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ItemIndicator"]{1.0000, 1.0000, 0.8333, 0.3429, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: keepMounted, selected. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 17107 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `ItemIndicator.mjs:13`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ItemIndicator.mjs:14`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ItemIndicator.mjs:15`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `ItemIndicator.mjs:16`: Variable 'keepMounted' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["ItemIndicator"] --> u0["ComboboxItemIndicator"]
  c --> u1["SelectItemIndicator"]
```

**Components built on ItemIndicator**

- [ComboboxItemIndicator](base-ui-react-comboboxitemindicator.md)
- [SelectItemIndicator](base-ui-react-selectitemindicator.md)

## Similarity

```mermaid
quadrantChart
    title ItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Value: [0.63, 0.34]
    ComboboxIcon: [0.63, 0.54]
    MenuCheckboxItemIndicator: [0.63, 0.58]
    MenuRadioItemIndicator: [0.63, 0.58]
    Meter.Value: [0.63, 0.39]
    MeterValue: [0.63, 0.53]
    NavigationMenuIcon: [0.63, 0.54]
    Progress.Value: [0.63, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](base-ui-react-comboboxicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuRadioItemIndicator](base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Meter.Value: what it is for. |
| [MeterValue](base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [NavigationMenuIcon](base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Progress.Value](../rhodist-pilot-spark-web/spark-ui-components-progress-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Progress.Value: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
