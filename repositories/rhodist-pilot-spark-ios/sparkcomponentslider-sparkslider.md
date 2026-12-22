---
name: SparkSlider
repository: rhodist-pilot/spark-ios
source: Modules/Components/Slider/Sources/Core/View/SwiftUI/SparkSlider.swift
framework: SwiftUI
written or installed: written
owner: none
score: 76.88
findings:
  - accessibility tests
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - form field name
  - input defaults
  - input naming
  - interaction tests
  - null tolerance
  - simple functions
  - small files
  - style overrides
  - usage examples
very similar components:
  - LabelledSlider
  - RangeSlider
  - Slider
  - SliderConfigurationItemView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkSlider"]{0.7500, 1.0000, 0.6679, 0.7857, 0.4154, 1.0000, 0.8586, 1.0000, 0.3333, 0.7000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: maxValueLabel (slot), minValueLabel (slot), titleLabel (slot), valueLabel (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **File size.** The component is 719 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAdaptiveStack"] --> c["SparkSlider"]
  p1["SparkHStack"] --> c
  p2["SparkVStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderConfigurationItemView: [0.82, 0.45]
    LabelledSlider: [0.77, 0.29]
    RangeSlider · material3: [0.75, 0.49]
    Slider · material3: [0.75, 0.47]
    DynamicTypeConfigurationItemView: [0.66, 0.45]
    RangeSlider · spark: [0.65, 0.67]
    Slider · spark: [0.65, 0.63]
    SparkRangeSlider: [0.65, 0.57]
```

The most similar is SliderConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden. Only SliderConfigurationItemView has text. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only LabelledSlider has text that can show content. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only RangeSlider · material3 has a slider that can be disabled. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only Slider · material3 has a slider that can be disabled. |
| [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md) | SparkDemo | SwiftUI | 73.9 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden. Only DynamicTypeConfigurationItemView has text. Not found in DynamicTypeConfigurationItemView: what it is for. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only RangeSlider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only Slider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can be hidden and appear only sometimes. Only SparkRangeSlider has a slider that can show content and be disabled, and has room for content in a slider. |
