---
name: TextFieldViewInternal
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldViewInternal.swift
framework: SwiftUI
written or installed: written
owner: none
score: 76.55
findings:
  - accessibility tests
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - form field name
  - form integration
  - image name
  - interaction tests
  - theme compatibility
  - usage examples
very similar components:
  - TextFieldView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldViewInternal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldViewInternal
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TextFieldViewInternal"]{0.6667, 0.7867, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000}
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
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TextFieldViewInternal"] --> u0["TextFieldView"]
```

**Components built on TextFieldViewInternal**

- [TextFieldView](sparkcomponenttextinput-textfieldview.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldViewInternal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldViewInternal: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldView: [0.83, 0.40]
    TextFieldAddons: [0.64, 0.56]
    ChipSuggestion: [0.64, 0.03]
    TextFieldWithDropdown: [0.59, 0.19]
    TextFieldWithIconButton: [0.56, 0.15]
    Editable: [0.50, 0.51]
    Input.TextArea: [0.50, 0.47]
    TextArea: [0.50, 0.49]
```

The most similar is TextFieldView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldView](sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | — |
| [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) | SparkComponentTextInput | SwiftUI | 79.9 | Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only TextFieldAddons can appear elsewhere on the page. Not found in TextFieldAddons: what it is for. |
| [ChipSuggestion](../rhodist-pilot-spark-android/spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a text field that can show content, has a button that can carry a label, and has an image in a button. Only ChipSuggestion has an image that can carry a label, and has an image in a text field. |
| [TextFieldWithDropdown](../rhodist-pilot-spark-android/spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithDropdown has an image that can carry a label, and has a button in a text field and an image in a text field. |
| [TextFieldWithIconButton](../rhodist-pilot-spark-android/spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithIconButton has a button that can be disabled, has an image that can carry a label, and has a button in a text field. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 77.0 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Editable has a text field that can be disabled, and has a button that can take focus and show content. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Input.TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
