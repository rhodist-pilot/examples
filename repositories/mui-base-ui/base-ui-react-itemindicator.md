---
name: ItemIndicator
repository: mui/base-ui
source: utils/ItemIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.11
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ItemIndicator"]{1.0000, 1.0000, 0.8333, 0.3429, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: keepMounted, selected. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 17.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    CircularMeter.Value: [0.63, 0.33]
    ComboboxIcon: [0.63, 0.54]
    MenuCheckboxItemIndicator: [0.63, 0.58]
    MenuRadioItemIndicator: [0.63, 0.58]
    Meter.Value: [0.63, 0.38]
    MeterValue: [0.63, 0.52]
    NavigationMenuIcon: [0.63, 0.54]
    Progress.Value: [0.63, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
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
