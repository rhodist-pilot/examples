---
name: SliderThumbTrigger
repository: rhodist-pilot/primitives
source: packages/react/slider/src/slider.tsx
framework: React
written or installed: written
owner: none
score: 71.51
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.6.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SliderThumbTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderThumbTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderThumbTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.6325, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeSlider. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **File size.** The component is 858 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["SliderThumbTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title SliderThumbTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderThumbTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider · naive-ui: [0.54, 0.28]
    WaSlider: [0.44, 0.49]
    SliderConfigurationItemView: [0.42, 0.54]
    WaRating: [0.41, 0.53]
    LabelledSlider: [0.41, 0.38]
    WaColorPicker: [0.41, 0.51]
    RangeSlider: [0.41, 0.76]
    Slider · spark: [0.41, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Slider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-slider.md) | naive-ui | Vue | 58.0 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and show content. | Only this one has a slider that can carry a label and change a value. Only Slider · naive-ui can appear elsewhere on the page, and has a slider that can react to hover and be disabled. |
| [WaSlider](../rhodist-pilot-webawesome/awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 70.9 | Both are sliders. Both have a slider that can react to focus, run in a set direction, carry a label and take focus. | Only this one has a slider that can show content and change a value, and has a slider in text. Only WaSlider has a slider that can carry a description, be read-only and describe its value in words. |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can change a value, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, run in a set direction and carry a label. Only SliderConfigurationItemView can appear only sometimes, and has a slider that can move in steps. |
| [WaRating](../rhodist-pilot-webawesome/awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can carry a label, take focus, change a value and keep a value within limits. | Only this one has a slider that can react to focus, run in a set direction and show content. Only WaRating has a slider that can be pressed, be read-only and react to hover. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can change a value, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, run in a set direction and carry a label. Only LabelledSlider has a slider that can move in steps, and has text that can show content. |
| [WaColorPicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wacolorpicker.md) | @awesome.me/webawesome | Lit | 72.2 | Both are sliders. Both have a slider that can run in a set direction, carry a label, take focus and keep a value within limits. | Only this one has a slider that can change a value. Only WaColorPicker has an application that can carry a label, take focus and respond to keys. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, change a value, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, run in a set direction and carry a label. Only RangeSlider has a slider that can be disabled and move in steps, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, change a value, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, run in a set direction and carry a label. Only Slider · spark has a slider that can be disabled and move in steps, and has room for content in a slider. |
