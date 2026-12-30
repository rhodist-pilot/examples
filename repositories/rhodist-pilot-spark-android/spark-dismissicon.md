---
name: DismissIcon
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 74.71
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - focus management
  - input documentation
  - small files
  - style overrides
  - text overflow handling
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DismissIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DismissIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DismissIcon"]{0.6842, 1.0000, 0.8000, 0.5000, 0.8923, 0.0000, 0.9025, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: color, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 651 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TooltipBox"] --> c["DismissIcon"]
```

## Similarity

```mermaid
quadrantChart
    title DismissIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DismissIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.62, 0.59]
    SparkSelectTrailingIcon: [0.58, 0.59]
    CloseIconButton: [0.53, 0.51]
    DisplayModeToggle: [0.53, 0.68]
    YearPickerMenuButton: [0.53, 0.39]
    IconButton: [0.52, 0.62]
    IconButtonWithTooltip: [0.52, 0.42]
    DisplayModeToggleButton: [0.50, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has text in a tooltip, a tooltip and room for content. Not found in this one: what it is for. |
| [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has text in a tooltip, a tooltip and room for content. Only SparkSelectTrailingIcon can appear only sometimes, and has an image. Not found in this one: what it is for. |
| [CloseIconButton](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has text in a tooltip, a tooltip and room for content. Only CloseIconButton can appear elsewhere on the page. Not found in this one: what it is for. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has text in a tooltip, a tooltip and room for content. Only DisplayModeToggle can appear elsewhere on the page. Not found in this one: what it is for. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has text in a tooltip, a tooltip and room for content. Only YearPickerMenuButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [IconButton](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one can show content, and has text in a tooltip. Not found in either: what it is for. |
| [IconButtonWithTooltip](../compose-material3/material3-iconbuttonwithtooltip.md) | material3 | Jetpack Compose | 69.6 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have text in a tooltip. | Only this one has room for content. Only IconButtonWithTooltip has a button that can be disabled, and has text that can show content. Not found in either: what it is for. |
| [DisplayModeToggleButton](../compose-material3/material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have text in a tooltip. | Only this one has room for content. Only DisplayModeToggleButton can appear only sometimes, has a button that can be disabled, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
