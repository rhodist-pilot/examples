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
rhodist version: source-28849daf2d67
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

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: leftAddon (slot), leftView (slot), rightAddon (slot), rightView (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Code Quality

- **Dead code.** Remove the piece of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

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
