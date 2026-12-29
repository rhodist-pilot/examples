---
name: TextFieldAddons
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/Addons/View/SwiftUI/Deprecated/TextFieldAddons.swift
framework: SwiftUI
written or installed: written
owner: none
score: 79.87
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - spacing tokens
  - style overrides
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TextFieldAddons

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldAddons
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextFieldAddons"]{0.6856, 1.0000, 0.5714, 0.5400, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["TextFieldView"] --> c["TextFieldAddons"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldAddons
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldAddons: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldView: [0.64, 0.35]
    TextFieldViewInternal: [0.64, 0.44]
    ChipSuggestion: [0.46, 0.03]
    SparkTextField: [0.43, 0.40]
    TextFieldWithDropdown: [0.41, 0.14]
    TextFieldWithIconButton: [0.38, 0.09]
    ModalSample: [0.37, 0.08]
    Mentions: [0.34, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldView](sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) | SparkComponentTextInput | SwiftUI | 76.5 | Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [ChipSuggestion](../rhodist-pilot-spark-android/spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one can appear elsewhere on the page, has a text field that can show content, and has a button that can carry a label. Only ChipSuggestion has an image that can carry a label, and has an image in a text field. Not found in this one: what it is for. |
| [SparkTextField](sparkcomponenttextinput-sparktextfield.md) | SparkComponentTextInput | SwiftUI | 73.8 | Both can react to focus and appear elsewhere on the page, have a button that can carry a label, and have an image that can show an image or media. | Only this one has a text field that can show content, change a value and hold a value. Not found in either: what it is for. |
| [TextFieldWithDropdown](../rhodist-pilot-spark-android/spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithDropdown has an image that can carry a label, and has a button in a text field and an image in a text field. Not found in this one: what it is for. |
| [TextFieldWithIconButton](../rhodist-pilot-spark-android/spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithIconButton has a button that can be disabled, has an image that can carry a label, and has a button in a text field. Not found in this one: what it is for. |
| [ModalSample](../rhodist-pilot-spark-android/spark-catalog-modalsample.md) | spark-catalog | Jetpack Compose | 54.8 | Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a text field that can show content, and has a button that can carry a label. Only ModalSample can scroll, has a navigation that can show content, and has a region that can show content. Not found in this one: what it is for. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus and appear elsewhere on the page, and has an image that can show an image or media. Only Mentions has a text field that can be disabled, and has a button that can take focus and show content. Not found in either: what it is for. |
