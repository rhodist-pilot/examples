---
name: MeterValue
repository: mui/base-ui
source: meter/value/MeterValue.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.21
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MeterValue

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MeterValue
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MeterValue"]{1.0000, 1.0000, 0.8333, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MeterValue.mjs:15`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MeterValue.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MeterValue.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["MeterValue"] --> u0["CircularMeter.Value"]
  c --> u1["Meter.Value"]
```

**Components built on MeterValue**

- [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md)
- [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md)

## Similarity

```mermaid
quadrantChart
    title MeterValue
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MeterValue: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Value: [0.63, 0.31]
    ComboboxIcon: [0.63, 0.51]
    ItemIndicator: [0.63, 0.47]
    MenuCheckboxItemIndicator: [0.63, 0.54]
    MenuRadioItemIndicator: [0.63, 0.54]
    Meter.Value: [0.63, 0.36]
    NavigationMenuIcon: [0.63, 0.51]
    Progress.Value: [0.63, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](base-ui-react-comboboxicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ItemIndicator](base-ui-react-itemindicator.md) | @base-ui/react | React | 81.2 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuRadioItemIndicator](base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Meter.Value: what it is for. |
| [NavigationMenuIcon](base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Progress.Value](../rhodist-pilot-spark-web/spark-ui-components-progress-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Progress.Value: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
