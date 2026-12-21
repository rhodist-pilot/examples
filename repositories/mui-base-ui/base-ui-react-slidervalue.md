---
name: SliderValue
repository: mui/base-ui
source: slider/value/SliderValue.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.08
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - ComboboxEmpty
  - ComboboxStatus
  - FilterDropdownEmpty
  - MenuEmpty
  - Slider.Value
  - WaRandomContent
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SliderValue

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderValue
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SliderValue"]{1.0000, 1.0000, 0.8750, 0.3429, 0.8572, 0.9167, 1.0000, 0.2000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, aria-live. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SliderValue.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SliderValue.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SliderValue.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["SliderValue"] --> u0["Slider.Value"]
```

**Components built on SliderValue**

- [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md)

## Similarity

```mermaid
quadrantChart
    title SliderValue
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderValue: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxEmpty: [0.85, 0.56]
    ComboboxStatus: [0.85, 0.56]
    FilterDropdownEmpty: [0.85, 0.27]
    MenuEmpty: [0.85, 0.56]
    Slider.Value: [0.83, 0.37]
    WaRandomContent: [0.83, 0.29]
    Toast · fixture/feature-vue-imported-props: [0.51, 0.55]
    Toast · fixture/feature-markdown-outliers: [0.44, 0.41]
```

The most similar is ComboboxEmpty. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxEmpty](base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [ComboboxStatus](base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [FilterDropdownEmpty](base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 69.5 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [MenuEmpty](base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | — |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both are statuses. Both have a status that can announce changes and show content. | Only Slider.Value has room for content. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both are statuses. Both have a status that can announce changes and show content. | Only WaRandomContent has room for content. |
| [Toast · @fixture/feature-vue-imported-props](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both are statuses. Both have a status that can announce changes and show content. | Only Toast · @fixture/feature-vue-imported-props has a button that can carry a label and be pressed, and has text that can show content. |
| [Toast · @fixture/feature-markdown-outliers](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can announce changes. Only Toast · @fixture/feature-markdown-outliers has room for content in a status. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
