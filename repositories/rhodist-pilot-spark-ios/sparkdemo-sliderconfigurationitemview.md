---
name: SliderConfigurationItemView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/SliderConfigurationItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 74.12
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components:
  - LabelledSlider
  - SparkSlider
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SliderConfigurationItemView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderConfigurationItemView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SliderConfigurationItemView"]{0.6923, 1.0000, 0.8333, 0.2857, 0.7077, 1.0000, 1.0000, 1.0000, 0.0000, 0.6667, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, range, selectedValue, showValue, step. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ConfigurationItemView"] --> c["SliderConfigurationItemView"]
  c --> u0["DynamicTypeConfigurationItemView"]
  c --> u1["TypographyCustomView"]
```

**Components built on SliderConfigurationItemView**

- [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md)
- [TypographyCustomView](sparkdemo-typographycustomview.md)

## Similarity

```mermaid
quadrantChart
    title SliderConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    LabelledSlider: [0.84, 0.33]
    SparkSlider: [0.82, 0.55]
    DynamicTypeConfigurationItemView: [0.74, 0.50]
    RangeSlider · material3: [0.73, 0.54]
    Slider · material3: [0.73, 0.52]
    RangeSlider · spark: [0.65, 0.72]
    Slider · spark: [0.65, 0.67]
    SparkRangeSlider: [0.65, 0.61]
```

The most similar is LabelledSlider. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes. Only LabelledSlider has text that can show content. |
| [SparkSlider](sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has text. Only SparkSlider can be hidden. |
| [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md) | SparkDemo | SwiftUI | 73.9 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Not found in DynamicTypeConfigurationItemView: what it is for. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has text. Only RangeSlider · material3 has a slider that can be disabled. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has text. Only Slider · material3 has a slider that can be disabled. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has text. Only RangeSlider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has text. Only Slider · spark has a slider that can show content and be disabled, and has room for content in a slider. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has text. Only SparkRangeSlider has a slider that can show content and be disabled, and has room for content in a slider. |
