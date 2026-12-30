---
name: ComboboxStatus
repository: mui/base-ui
source: combobox/status/ComboboxStatus.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.57
findings:
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
very similar components:
  - ComboboxEmpty
  - FilterDropdownEmpty
  - MenuEmpty
  - Slider.Value
  - SliderValue
  - WaRandomContent
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxStatus

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxStatus
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxStatus"]{0.8333, 1.0000, 0.8333, 0.8571, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxStatus.mjs:20`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxStatus.mjs:21`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxStatus.mjs:22`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title ComboboxStatus
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxStatus: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxEmpty: [0.85, 0.50]
    FilterDropdownEmpty: [0.85, 0.23]
    MenuEmpty: [0.85, 0.50]
    SliderValue: [0.85, 0.44]
    Slider.Value: [0.83, 0.31]
    WaRandomContent: [0.83, 0.23]
    Toast · fixture/feature-vue-imported-props: [0.51, 0.49]
    Toast · fixture/feature-markdown-outliers: [0.44, 0.35]
```

The most similar is ComboboxEmpty. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxEmpty](base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [FilterDropdownEmpty](base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 70.5 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [MenuEmpty](base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [SliderValue](base-ui-react-slidervalue.md) | @base-ui/react | React | 83.1 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both are statuses. Both have a status that can announce changes and show content. | Only Slider.Value has room for content. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both are statuses. Both have a status that can announce changes and show content. | Only WaRandomContent has room for content. |
| [Toast · @fixture/feature-vue-imported-props](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both are statuses. Both have a status that can announce changes and show content. | Only Toast · @fixture/feature-vue-imported-props has a button that can carry a label and be pressed, and has text that can show content. |
| [Toast · @fixture/feature-markdown-outliers](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can announce changes. Only Toast · @fixture/feature-markdown-outliers has room for content in a status. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
