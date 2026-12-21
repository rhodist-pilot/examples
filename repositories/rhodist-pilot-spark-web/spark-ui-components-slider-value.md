---
name: Slider.Value
repository: rhodist-pilot/spark-web
source: packages/components/src/slider/SliderValue.tsx
framework: React
written or installed: written
owner: none
score: 75.3
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - ComboboxEmpty
  - ComboboxStatus
  - FilterDropdownEmpty
  - MenuEmpty
  - SliderValue
  - WaRandomContent
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Slider.Value

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider.Value
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Slider.Value"]{1.0000, 0.6667, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseSlider.Value"] --> c["Slider.Value"]
```

## Similarity

```mermaid
quadrantChart
    title Slider.Value
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider.Value: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRandomContent: [0.86, 0.42]
    ComboboxEmpty: [0.83, 0.69]
    ComboboxStatus: [0.83, 0.69]
    FilterDropdownEmpty: [0.83, 0.40]
    MenuEmpty: [0.83, 0.69]
    SliderValue: [0.83, 0.63]
    Toast · fixture/feature-vue-imported-props: [0.51, 0.68]
    Toast · fixture/feature-markdown-outliers: [0.43, 0.54]
```

The most similar is WaRandomContent. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both are statuses. Both have a status that can announce changes and show content, and have room for content. | — |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 69.5 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. |
| [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) | @base-ui/react | React | 83.1 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. |
| [Toast · @fixture/feature-vue-imported-props](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has room for content. Only Toast · @fixture/feature-vue-imported-props has a button that can carry a label and be pressed, and has text that can show content. |
| [Toast · @fixture/feature-markdown-outliers](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can announce changes, and has room for content. Only Toast · @fixture/feature-markdown-outliers has room for content in a status. |
