---
name: CloseIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 75.04
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - few todos
  - input documentation
  - small files
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - DisplayModeToggle
  - UpNavigationIcon
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CloseIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CloseIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["CloseIconButton"]{0.7647, 1.0000, 0.8000, 0.3750, 0.8923, 0.0000, 0.9039, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClose. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 466 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CloseIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CloseIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    DisplayModeToggle: [0.87, 0.68]
    UpNavigationIcon: [0.77, 0.58]
    YearPickerMenuButton: [0.67, 0.38]
    TextFieldIconButton: [0.66, 0.71]
    FloatingActionButton: [0.64, 0.64]
    LargeFloatingActionButton: [0.64, 0.64]
    SmallFloatingActionButton: [0.64, 0.64]
    TextFieldClearButton: [0.64, 0.32]
```

The most similar is DisplayModeToggle. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have a button that can be pressed. | — |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. Only YearPickerMenuButton has a button that can show content, and has room for content in a button. |
| [TextFieldIconButton](spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. Only TextFieldIconButton has a button that can be disabled. |
| [FloatingActionButton](spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [LargeFloatingActionButton](spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. Only TextFieldClearButton has a button that can carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
