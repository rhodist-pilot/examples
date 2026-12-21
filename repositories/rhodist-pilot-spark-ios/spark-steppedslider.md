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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Code Quality

- **File size.** The component is 447 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
