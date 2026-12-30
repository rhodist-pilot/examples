---
name: TextFieldView
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 70.83
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few hardcoded values
  - input naming
  - spacing tokens
  - style overrides
  - theme compatibility
  - usage examples
very similar components:
  - TextFieldViewInternal
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextFieldView"]{0.2743, 0.8333, 0.5714, 0.5400, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: leftView (slot), rightView (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TextFieldViewInternal"] --> c["TextFieldView"]
  c --> u0["TextFieldAddons"]
```

**Components built on TextFieldView**

- [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldViewInternal: [0.83, 0.60]
    TextFieldAddons: [0.64, 0.65]
    ChipSuggestion: [0.64, 0.12]
    TextFieldWithDropdown: [0.59, 0.29]
    TextFieldWithIconButton: [0.56, 0.25]
    Editable: [0.50, 0.60]
    Input.TextArea: [0.50, 0.56]
    TextArea: [0.50, 0.59]
```

The most similar is TextFieldViewInternal. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) | SparkComponentTextInput | SwiftUI | 76.5 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | — |
| [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) | SparkComponentTextInput | SwiftUI | 79.9 | Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only TextFieldAddons can appear elsewhere on the page. Not found in TextFieldAddons: what it is for. |
| [ChipSuggestion](../rhodist-pilot-spark-android/spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a text field that can show content, has a button that can carry a label, and has an image in a button. Only ChipSuggestion has an image that can carry a label, and has an image in a text field. |
| [TextFieldWithDropdown](../rhodist-pilot-spark-android/spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithDropdown has an image that can carry a label, and has a button in a text field and an image in a text field. |
| [TextFieldWithIconButton](../rhodist-pilot-spark-android/spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a text field that can show content, and has a button that can carry a label. Only TextFieldWithIconButton has a button that can be disabled, has an image that can carry a label, and has a button in a text field. |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 77.0 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Editable has a text field that can be disabled, and has a button that can take focus and show content. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Input.TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
