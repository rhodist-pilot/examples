---
name: SparkTextField
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/SparkTextField.swift
framework: SwiftUI
written or installed: written
owner: none
score: 73.82
findings:
  - accessibility tests
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - few inputs
  - input defaults
  - input naming
  - interaction tests
  - keyboard operability
  - no dead code
  - null tolerance
  - spacing tokens
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkTextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkTextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkTextField"]{0.5000, 0.8004, 0.6000, 0.7857, 0.4154, 1.0000, 0.9667, 1.0000, 1.0000, 0.4286, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: leftAddon (slot), leftView (slot), rightAddon (slot), rightView (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ScaledHStack"] --> c["SparkTextField"]
  p1["TextFieldClearButton"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkTextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldClearButton: [0.46, 0.34]
    TextFieldAddons: [0.43, 0.60]
    RatingInput: [0.42, 0.52]
    CloseIconButton: [0.42, 0.52]
    DisplayModeToggle: [0.42, 0.70]
    TextFieldView: [0.39, 0.45]
    TextFieldViewInternal: [0.39, 0.55]
    SparkSelectTrailingIcon: [0.37, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both have a button that can carry a label and be pressed, have an image that can show an image or media, and have an image in a button. | Only this one can react to focus and appear elsewhere on the page, and has a separator. Not found in this one: what it is for. |
| [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) | SparkComponentTextInput | SwiftUI | 79.9 | Both can react to focus and appear elsewhere on the page, have a button that can carry a label, and have an image that can show an image or media. | Only TextFieldAddons has a text field that can show content, change a value and hold a value. Not found in either: what it is for. |
| [RatingInput](../rhodist-pilot-known-components/acmeratingkit-ratinginput.md) | AcmeRatingKit | UIKit | 74.9 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have an image that can show an image or media. | Only this one can react to focus and appear elsewhere on the page, and has a separator. Only RatingInput has an image that can carry a label. Not found in either: what it is for. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both can appear elsewhere on the page and carry a label, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a button that can carry a label, and has a separator. Only CloseIconButton has an image that can carry a label. Not found in this one: what it is for. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both can appear elsewhere on the page and carry a label, have an image that can show an image or media, and have a button that can be pressed. | Only this one can react to focus, has a button that can carry a label, and has a separator. Only DisplayModeToggle has an image that can carry a label. Not found in this one: what it is for. |
| [TextFieldView](sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both can react to focus, have a button that can carry a label and be pressed, and have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only TextFieldView has a text field that can show content, change a value and hold a value. Not found in this one: what it is for. |
| [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) | SparkComponentTextInput | SwiftUI | 76.5 | Both can react to focus, have a button that can carry a label and be pressed, and have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only TextFieldViewInternal has a text field that can show content, change a value and hold a value. Not found in this one: what it is for. |
| [SparkSelectTrailingIcon](../rhodist-pilot-spark-android/spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can react to focus and appear elsewhere on the page, and has a button that can carry a label. Only SparkSelectTrailingIcon has an image that can carry a label. Not found in this one: what it is for. |
