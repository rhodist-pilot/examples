---
name: EnumConfigurationItemView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.41
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - input documentation
  - pluralization
  - style overrides
  - usage examples
very similar components:
  - ColorTokensConfigurationItemView
  - OptionalEnumConfigurationItemView
  - OptionalPickerConfigurationItemView
  - PickerConfigurationItemView
  - ThemeConfigurationItemView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# EnumConfigurationItemView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title EnumConfigurationItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["EnumConfigurationItemView"]{1.0000, 1.0000, 0.2857, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, selectedValue, values. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PickerConfigurationItemView"] --> c["EnumConfigurationItemView"]
  c --> u0["ColorTokensConfigurationItemView"]
  c --> u1["ComponentConfigurationView"]
  c --> u2["FileUploadFilesConfigurationView"]
  c --> u3["TextFieldCommonConfigurationView"]
  c --> u4["TextFieldCommonContentSideConfigurationView"]
  c --> u5["TypographyCustomView"]
```

**Components built on EnumConfigurationItemView**

- [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md)
- [ComponentConfigurationView](sparkdemo-componentconfigurationview.md)
- [FileUploadFilesConfigurationView](sparkdemo-fileuploadfilesconfigurationview.md)
- [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md)
- [TextFieldCommonContentSideConfigurationView](sparkdemo-textfieldcommoncontentsideconfigurationview.md)
- [TypographyCustomView](sparkdemo-typographycustomview.md)

## Similarity

```mermaid
quadrantChart
    title EnumConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    EnumConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorTokensConfigurationItemView: [0.87, 0.65]
    PickerConfigurationItemView: [0.87, 0.38]
    ThemeConfigurationItemView: [0.87, 0.50]
    OptionalEnumConfigurationItemView: [0.82, 0.46]
    OptionalPickerConfigurationItemView: [0.82, 0.42]
    Dropdown: [0.44, 0.52]
    TextFieldCommonConfigurationView: [0.41, 0.67]
    Home: [0.40, 0.03]
```

The most similar is ColorTokensConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | — |
| [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) | SparkDemo | SwiftUI | 70.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | — |
| [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | — |
| [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) | SparkDemo | SwiftUI | 75.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only OptionalEnumConfigurationItemView has text in a combo box. |
| [OptionalPickerConfigurationItemView](sparkdemo-optionalpickerconfigurationitemview.md) | SparkDemo | SwiftUI | 72.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only OptionalPickerConfigurationItemView has text in a combo box. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one can appear only sometimes. Only Dropdown has a menu that can open and close and show content, and has a combo box that can open and close. |
| [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only TextFieldCommonConfigurationView has a text field that can ask for a kind of keyboard, and has a switch that can change a value and be on or off. |
| [Home](../rhodist-pilot-headlessui/playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) | playground-react | React | 44.7 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one has a list in a combo box and a combo box. Only Home can be read-only and appear elsewhere on the page, and has an option that can hold a value. |
