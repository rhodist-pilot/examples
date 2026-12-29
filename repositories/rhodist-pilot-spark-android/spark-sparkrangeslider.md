---
name: SparkRangeSlider
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/slider/RangeSlider.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.01
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input documentation
  - input naming
  - locale aware formatting
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - RangeSlider · material3
  - RangeSlider · spark
  - Slider · material3
  - Slider · spark
  - SparkSlider
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkRangeSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkRangeSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkRangeSlider"]{1.0000, 1.0000, 0.8125, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, intent, onValueChange, modifier, enabled, rounded, valueRange, onValueChangeFinished, startInteractionSource, endInteractionSource, startHandle, endHandle, track, steps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: startHandle (slot), endHandle (slot), track (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkRangeSlider"] --> u0["RangeSlider"]
```

**Components built on SparkRangeSlider**

- [RangeSlider](spark-rangeslider.md)

## Similarity

```mermaid
quadrantChart
    title SparkRangeSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkRangeSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    RangeSlider · spark: [0.90, 0.61]
    Slider · spark: [0.90, 0.56]
    SparkSlider · spark: [0.90, 0.46]
    RangeSlider · material3: [0.78, 0.42]
    Slider · material3: [0.78, 0.40]
    SparkSlider · SparkComponentSlider: [0.65, 0.43]
    SliderConfigurationItemView: [0.65, 0.39]
    LabelledSlider: [0.64, 0.22]
```

The most similar is RangeSlider · spark. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RangeSlider · spark](spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [Slider · spark](spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [SparkSlider · spark](spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a slider that can show content, and has room for content in a slider. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a slider that can show content, and has room for content in a slider. |
| [SparkSlider · SparkComponentSlider](../rhodist-pilot-spark-ios/sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only SparkSlider · SparkComponentSlider can be hidden and appear only sometimes. |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only SliderConfigurationItemView can appear only sometimes, and has text. |
| [LabelledSlider](spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only LabelledSlider has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
