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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: maxValueLabel (slot), minValueLabel (slot), titleLabel (slot), valueLabel (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 719 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
