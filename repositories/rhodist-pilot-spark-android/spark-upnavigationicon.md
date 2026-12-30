---
name: UpNavigationIcon
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/UpNavigationIcon.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.04
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - CloseIconButton
  - DisplayModeToggle
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# UpNavigationIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UpNavigationIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["UpNavigationIcon"]{0.8000, 1.0000, 1.0000, 0.0714, 0.8923, 0.3334, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, contentDescription, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title UpNavigationIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UpNavigationIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIconButton: [0.77, 0.42]
    DisplayModeToggle: [0.77, 0.60]
    YearPickerMenuButton: [0.74, 0.30]
    TextFieldIconButton: [0.71, 0.63]
    FloatingActionButton: [0.70, 0.56]
    LargeFloatingActionButton: [0.70, 0.56]
    SmallFloatingActionButton: [0.70, 0.56]
    TextFieldClearButton: [0.69, 0.24]
```

The most similar is CloseIconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIconButton](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only CloseIconButton can appear elsewhere on the page. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only DisplayModeToggle can appear elsewhere on the page. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only YearPickerMenuButton has a button that can show content, and has room for content in a button. |
| [TextFieldIconButton](spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only TextFieldIconButton has a button that can be disabled. |
| [FloatingActionButton](spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has an image that can carry a label. |
| [LargeFloatingActionButton](spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has an image that can carry a label. |
| [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has an image that can carry a label. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has an image that can carry a label. Only TextFieldClearButton has a button that can carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
