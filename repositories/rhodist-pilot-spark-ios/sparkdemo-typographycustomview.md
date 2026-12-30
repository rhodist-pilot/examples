---
name: TypographyCustomView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyCustomView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.35
findings:
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - style overrides
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TypographyCustomView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TypographyCustomView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["TypographyCustomView"]{0.6836, 1.0000, 0.4000, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["EnumConfigurationItemView"] --> c["TypographyCustomView"]
  p1["SliderConfigurationItemView"] --> c
  p2["TextFieldConfigurationItemView"] --> c
  p3["ToggleConfigurationItemView"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TypographyCustomView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TypographyCustomView: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentConfigurationView: [0.67, 0.45]
    TextFieldCommonConfigurationView: [0.43, 0.67]
    SliderSample: [0.34, 0.14]
    FileUploadFilesConfigurationView: [0.28, 0.58]
    DynamicTypeConfigurationItemView: [0.28, 0.44]
    SliderConfigurationItemView: [0.28, 0.45]
    SparkSlider: [0.27, 0.49]
    LabelledSlider: [0.26, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComponentConfigurationView](sparkdemo-componentconfigurationview.md) | SparkDemo | SwiftUI | 74.6 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | This one is a form and ComponentConfigurationView is a navigation. Only this one has a region in a form. Only ComponentConfigurationView has a button that can be pressed, and has text in a combo box. |
| [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both have a text field that can ask for a kind of keyboard, have a switch that can change a value and be on or off, and have a combo box that can change a value. | This one is a form and TextFieldCommonConfigurationView is a combo box. Only this one has a slider that can move in steps, change a value and keep a value within limits. Only TextFieldCommonConfigurationView has a switch and a text field. |
| [SliderSample](../rhodist-pilot-spark-android/spark-catalog-slidersample.md) | spark-catalog | Jetpack Compose | 55.8 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | This one is a form and SliderSample is a slider. Only this one has a text field that can ask for a kind of keyboard, and has a region in a form and a slider in a region. Only SliderSample has a slider that can be disabled, has a switch that can be disabled, and has a combo box that can open and close. |
| [FileUploadFilesConfigurationView](sparkdemo-fileuploadfilesconfigurationview.md) | SparkDemo | SwiftUI | 82.3 | Both can move in steps, have a switch that can change a value and be on or off, and have a combo box that can change a value. | This one is a form and FileUploadFilesConfigurationView is a region. Only this one has a slider that can move in steps, change a value and keep a value within limits. Only FileUploadFilesConfigurationView has a number field that can move in steps, keep a value within limits and change a value. |
| [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md) | SparkDemo | SwiftUI | 73.9 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a text field that can ask for a kind of keyboard, has a switch that can change a value, and has a combo box that can change a value. Only DynamicTypeConfigurationItemView has a slider and text. Not found in DynamicTypeConfigurationItemView: what it is for. |
| [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | This one is a form and SliderConfigurationItemView is a slider. Only this one has a text field that can ask for a kind of keyboard, has a switch that can change a value, and has a combo box that can change a value. Only SliderConfigurationItemView has text. |
| [SparkSlider](sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | This one is a form and SparkSlider is a slider. Only this one has a text field that can ask for a kind of keyboard, has a switch that can change a value, and has a combo box that can change a value. Only SparkSlider can be hidden. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | This one is a form and LabelledSlider is a slider. Only this one has a text field that can ask for a kind of keyboard, has a switch that can change a value, and has a combo box that can change a value. Only LabelledSlider has text that can show content. |
