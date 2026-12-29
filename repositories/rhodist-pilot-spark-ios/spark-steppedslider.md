---
name: SteppedSlider
repository: rhodist-pilot/spark-ios
source: Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift
framework: UIKit
written or installed: written
owner: none
score: 78.7
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - form field name
  - form integration
  - interaction tests
  - small files
  - style overrides
  - usage examples
very similar components:
  - HueSlider
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SteppedSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SteppedSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["SteppedSlider"]{0.7500, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 0.9592, 1.0000, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **File size.** The component is 447 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SteppedSlider"] --> u0["SparkUISlider"]
```

**Components built on SteppedSlider**

- [SparkUISlider](spark-sparkuislider.md)

## Similarity

```mermaid
quadrantChart
    title SteppedSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SteppedSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    HueSlider: [0.86, 0.53]
    SparkSlider: [0.54, 0.47]
    SliderConfigurationItemView: [0.52, 0.42]
    RangeSlider · material3: [0.51, 0.46]
    Slider · material3: [0.51, 0.44]
    LabelledSlider: [0.51, 0.26]
    RangeSlider · spark: [0.44, 0.64]
    Slider · spark: [0.44, 0.60]
```

The most similar is HueSlider. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HueSlider](../skydoves-colorpicker-compose/colorpicker-compose-hueslider.md) | colorpicker-compose | Jetpack Compose | 80.4 | Both are sliders. Both have a slider that can change a value and hold a value. | — |
| [SparkSlider](sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can change a value and hold a value. | Only SparkSlider can be hidden, and has a slider that can move in steps and keep a value within limits. |
| [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can change a value and hold a value. | Only SliderConfigurationItemView can appear only sometimes, and has a slider that can move in steps and keep a value within limits. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can change a value and hold a value. | Only RangeSlider · material3 has a slider that can be disabled, move in steps and keep a value within limits. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can change a value and hold a value. | Only Slider · material3 has a slider that can be disabled, move in steps and keep a value within limits. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can change a value and hold a value. | Only LabelledSlider has a slider that can move in steps and keep a value within limits, and has text that can show content. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can change a value and hold a value. | Only RangeSlider · spark has a slider that can show content, be disabled and move in steps. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can change a value and hold a value. | Only Slider · spark has a slider that can show content, be disabled and move in steps. |
