---
name: LabelledSlider
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/animation/ShakeConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 64.06
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - input documentation
  - locale aware formatting
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - SliderConfigurationItemView
  - SparkSlider
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# LabelledSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LabelledSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["LabelledSlider"]{0.6923, 1.0000, 0.7500, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.5000, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, value, onValueChange, valueRange, steps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title LabelledSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LabelledSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderConfigurationItemView: [0.84, 0.67]
    SparkSlider: [0.77, 0.71]
    RangeSlider · material3: [0.72, 0.70]
    Slider · material3: [0.72, 0.69]
    DynamicTypeConfigurationItemView: [0.69, 0.66]
    RangeSlider · spark: [0.64, 0.89]
    Slider · spark: [0.64, 0.84]
    SparkRangeSlider: [0.64, 0.78]
```

The most similar is SliderConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only SliderConfigurationItemView can appear only sometimes. |
| [SparkSlider](../rhodist-pilot-spark-ios/sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only SparkSlider can be hidden and appear only sometimes. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only RangeSlider · material3 has a slider that can be disabled. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only Slider · material3 has a slider that can be disabled. |
| [DynamicTypeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-dynamictypeconfigurationitemview.md) | SparkDemo | SwiftUI | 73.9 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only DynamicTypeConfigurationItemView can appear only sometimes. Not found in DynamicTypeConfigurationItemView: what it is for. |
| [RangeSlider · spark](spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only RangeSlider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [Slider · spark](spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only Slider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [SparkRangeSlider](spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text that can show content. Only SparkRangeSlider has a slider that can show content and be disabled, and has room for content in a slider. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
