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
rhodist version: source-42e1f44fabbe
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

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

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
