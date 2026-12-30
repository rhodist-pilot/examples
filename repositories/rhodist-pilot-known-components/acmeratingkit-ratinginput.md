---
name: RatingInput
repository: rhodist-pilot/known-components
source: feature-uikit-subviews/Sources/AcmeRating/RatingInput.swift
framework: UIKit
written or installed: written
owner: none
score: 74.87
findings:
  - changelog
  - edge case coverage
  - style overrides
  - test existence
  - text overflow handling
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RatingInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RatingInput"]{1.0000, 1.0000, 0.6000, 0.7500, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: showsValue. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Marker"] --> c["RatingInput"]
```

## Similarity

```mermaid
quadrantChart
    title RatingInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldClearButton: [0.54, 0.32]
    SparkSelectTrailingIcon: [0.54, 0.58]
    UpNavigationIcon: [0.50, 0.59]
    DismissIcon: [0.48, 0.50]
    CloseIconButton: [0.44, 0.50]
    DisplayModeToggle: [0.44, 0.68]
    YearPickerMenuButton: [0.43, 0.39]
    IconButton: [0.43, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both have a button that can carry a label and be pressed, and have an image that can show an image or media. | Only this one can appear only sometimes, has an image that can carry a label, and has text. Only TextFieldClearButton has an image in a button. Not found in this one: what it is for. |
| [SparkSelectTrailingIcon](../rhodist-pilot-spark-android/spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one has a button that can carry a label, and has text. Only SparkSelectTrailingIcon has an image in a button. Not found in this one: what it is for. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, has a button that can carry a label, and has text. Only UpNavigationIcon has an image in a button. Not found in this one: what it is for. |
| [DismissIcon](../rhodist-pilot-spark-android/spark-dismissicon.md) | spark | Jetpack Compose | 74.7 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, has a button that can carry a label, and has text. Only DismissIcon has text in a tooltip, a tooltip and an image in a button. Not found in either: what it is for. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, has a button that can carry a label, and has text. Only CloseIconButton can appear elsewhere on the page, and has an image in a button. Not found in this one: what it is for. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, has a button that can carry a label, and has text. Only DisplayModeToggle can appear elsewhere on the page, and has an image in a button. Not found in this one: what it is for. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, has a button that can carry a label, and has text. Only YearPickerMenuButton has a button that can show content, and has an image in a button and room for content in a button. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in either: what it is for. |
