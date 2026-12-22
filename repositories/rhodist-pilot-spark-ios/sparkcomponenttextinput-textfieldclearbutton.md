---
name: TextFieldClearButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Internal/TextFieldClearButton.swift
framework: SwiftUI
written or installed: written
owner: none
score: 64.31
findings:
  - accessibility tests
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - image name
  - input documentation
  - input naming
  - interaction tests
  - style overrides
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TextFieldClearButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldClearButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldClearButton"]{0.8000, 0.2400, 0.8000, 0.2857, 0.4154, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: action. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event). _Effort: large._

### Impact

```mermaid
flowchart LR
  c["TextFieldClearButton"] --> u0["SparkTextField"]
```

**Components built on TextFieldClearButton**

- [SparkTextField](sparkcomponenttextinput-sparktextfield.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldClearButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.69, 0.76]
    FloatingActionButton: [0.67, 0.82]
    LargeFloatingActionButton: [0.67, 0.82]
    SmallFloatingActionButton: [0.67, 0.82]
    CloseIconButton: [0.64, 0.68]
    DisplayModeToggle: [0.64, 0.86]
    YearPickerMenuButton: [0.60, 0.56]
    TextFieldIconButton: [0.60, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. Only UpNavigationIcon has an image that can carry a label. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. Only CloseIconButton can appear elsewhere on the page, and has an image that can carry a label. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. Only DisplayModeToggle can appear elsewhere on the page, and has an image that can carry a label. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. Only YearPickerMenuButton has a button that can show content, has an image that can carry a label, and has room for content in a button. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button that can carry a label. Only TextFieldIconButton has a button that can be disabled, and has an image that can carry a label. |
