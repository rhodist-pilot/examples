---
name: MenuRadioItemIndicator
repository: mui/base-ui
source: menu/radio-item-indicator/MenuRadioItemIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 85.9
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuRadioItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuRadioItemIndicator"]{1.0000, 1.0000, 0.8500, 0.5714, 0.8572, 1.0000, 1.0000, 0.2500, 0.7500, 1.0000}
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
- **Bundle size.** The raw bundle is 18270 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MenuRadioItemIndicator.mjs:18`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioItemIndicator.mjs:19`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioItemIndicator.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["MenuRadioItemIndicator"] --> u0["Menu.RadioItem"]
```

**Components built on MenuRadioItemIndicator**

- [Menu.RadioItem](../rhodist-pilot-spark-web/spark-ui-components-menu-radioitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuRadioItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Value: [0.63, 0.26]
    ComboboxIcon: [0.63, 0.46]
    ItemIndicator: [0.63, 0.42]
    MenuCheckboxItemIndicator: [0.63, 0.50]
    Meter.Value: [0.63, 0.31]
    MeterValue: [0.63, 0.46]
    NavigationMenuIcon: [0.63, 0.46]
    Progress.Value: [0.63, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](base-ui-react-comboboxicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ItemIndicator](base-ui-react-itemindicator.md) | @base-ui/react | React | 81.2 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Meter.Value: what it is for. |
| [MeterValue](base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [NavigationMenuIcon](base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Progress.Value](../rhodist-pilot-spark-web/spark-ui-components-progress-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Progress.Value: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
