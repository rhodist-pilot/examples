---
name: OptionalPickerConfigurationItemView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/PickerConfigurationItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 72.53
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - focus management
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - pluralization
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components:
  - ColorTokensConfigurationItemView
  - EnumConfigurationItemView
  - OptionalEnumConfigurationItemView
  - PickerConfigurationItemView
  - ThemeConfigurationItemView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# OptionalPickerConfigurationItemView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OptionalPickerConfigurationItemView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["OptionalPickerConfigurationItemView"]{0.8667, 1.0000, 0.7500, 0.2857, 0.7077, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, selectedValue, values. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ConfigurationItemView"] --> c["OptionalPickerConfigurationItemView"]
  c --> u0["OptionalEnumConfigurationItemView"]
```

**Components built on OptionalPickerConfigurationItemView**

- [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md)

## Similarity

```mermaid
quadrantChart
    title OptionalPickerConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OptionalPickerConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    OptionalEnumConfigurationItemView: [0.87, 0.54]
    ColorTokensConfigurationItemView: [0.82, 0.74]
    EnumConfigurationItemView: [0.82, 0.58]
    PickerConfigurationItemView: [0.82, 0.46]
    ThemeConfigurationItemView: [0.82, 0.58]
    Dropdown: [0.44, 0.60]
    Home: [0.41, 0.04]
    TextFieldCommonConfigurationView: [0.40, 0.75]
```

The most similar is OptionalEnumConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) | SparkDemo | SwiftUI | 75.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have text in a combo box and a list in a combo box. | — |
| [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only this one has text in a combo box. |
| [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only this one has text in a combo box. |
| [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) | SparkDemo | SwiftUI | 70.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only this one has text in a combo box. |
| [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only this one has text in a combo box. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one can appear only sometimes. Only Dropdown has a menu that can open and close and show content, and has a combo box that can open and close. |
| [Home](../rhodist-pilot-headlessui/playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) | playground-react | React | 44.7 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one has text in a combo box, a list in a combo box and a combo box. Only Home can be read-only and appear elsewhere on the page, and has an option that can hold a value. |
| [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a list in a combo box. | Only this one has text in a combo box. Only TextFieldCommonConfigurationView has a text field that can ask for a kind of keyboard, and has a switch that can change a value and be on or off. |
