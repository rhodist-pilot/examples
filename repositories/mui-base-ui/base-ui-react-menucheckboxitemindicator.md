---
name: MenuCheckboxItemIndicator
repository: mui/base-ui
source: menu/checkbox-item-indicator/MenuCheckboxItemIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.86
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuCheckboxItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuCheckboxItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuCheckboxItemIndicator"]{1.0000, 1.0000, 0.8500, 0.5714, 0.8572, 1.0000, 1.0000, 0.2500, 1.0000, 1.0000}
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

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 18.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuCheckboxItemIndicator.mjs:18`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuCheckboxItemIndicator.mjs:19`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuCheckboxItemIndicator.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["MenuCheckboxItemIndicator"] --> u0["Menu.CheckboxItem"]
```

**Components built on MenuCheckboxItemIndicator**

- [Menu.CheckboxItem](../rhodist-pilot-spark-web/spark-ui-components-menu-checkboxitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuCheckboxItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuCheckboxItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Value: [0.63, 0.25]
    ComboboxIcon: [0.63, 0.46]
    ItemIndicator: [0.63, 0.42]
    MenuRadioItemIndicator: [0.63, 0.50]
    Meter.Value: [0.63, 0.30]
    MeterValue: [0.63, 0.44]
    NavigationMenuIcon: [0.63, 0.46]
    Progress.Value: [0.63, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ItemIndicator](base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuRadioItemIndicator](base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Meter.Value: what it is for. |
| [MeterValue](base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [NavigationMenuIcon](base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Progress.Value](../rhodist-pilot-spark-web/spark-ui-components-progress-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Progress.Value: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
