---
name: SliderThumbTrigger
repository: rhodist-pilot/primitives
source: packages/react/slider/src/slider.tsx
framework: React
written or installed: written
owner: none
score: 72.59
findings:
  - component description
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
rhodist version: source-104857db1256
---

# SliderThumbTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderThumbTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderThumbTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.6325, 1.0000, 0.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSlider. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **File size.** The component is 858 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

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
    Slider · naive-ui: [0.54, 0.26]
    WaSlider: [0.44, 0.47]
    SliderConfigurationItemView: [0.42, 0.53]
    WaRating: [0.41, 0.51]
    LabelledSlider: [0.41, 0.36]
    WaColorPicker: [0.41, 0.49]
    RangeSlider: [0.41, 0.75]
    Slider · spark: [0.41, 0.70]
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
