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
rhodist version: source-28849daf2d67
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

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: leftView (slot), rightView (slot). _Effort: large._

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
    Editable: [0.50, 0.55]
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
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Editable has a text field that can be disabled, and has a button that can take focus and show content. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only Input.TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content, change a value and hold a value, and have a button that can carry a label. | Only this one can react to focus, has an image that can show an image or media, and has an image in a button. Only TextArea has a text field that can be disabled, and has a button that can take focus and show content. |
