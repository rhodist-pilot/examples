---
name: PhonePortraitModalScaffold
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 73.04
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - focus management
  - input documentation
  - input naming
  - small files
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ColorPickerDialog
  - IconPickerDialog
  - ModalScaffold
  - PhoneLandscapeModalScaffold
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PhonePortraitModalScaffold

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PhonePortraitModalScaffold
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PhonePortraitModalScaffold"]{0.3333, 1.0000, 0.8238, 0.3750, 0.8923, 0.0000, 0.9039, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClose, properties, contentPadding, snackbarHost, modifier, title, actions, mainButton, supportButton, contentWindowInsets, inEdgeToEdge, content. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: snackbarHost (slot), title (slot), actions (slot), mainButton (slot), supportButton (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 466 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BottomBarPortrait"] --> c["PhonePortraitModalScaffold"]
  p1["CloseIconButton"] --> c
  p2["SetUpEdgeToEdgeDialog"] --> c
  c --> u0["ModalScaffold"]
```

**Components built on PhonePortraitModalScaffold**

- [ModalScaffold](spark-modalscaffold.md)

## Similarity

```mermaid
quadrantChart
    title PhonePortraitModalScaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PhonePortraitModalScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    PhoneLandscapeModalScaffold: [0.86, 0.40]
    ModalScaffold: [0.83, 0.75]
    ColorPickerDialog: [0.81, 0.16]
    IconPickerDialog: [0.81, 0.31]
    ColorSelector: [0.66, 0.29]
    DialogScaffold: [0.59, 0.39]
    IconPickerItem: [0.52, 0.33]
    EdgeToEdgeExample: [0.48, 0.14]
```

The most similar is PhoneLandscapeModalScaffold. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | spark | Jetpack Compose | 66.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | — |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only ModalScaffold has a navigation in a dialog and room for content in a dialog. |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | spark-catalog | Jetpack Compose | 52.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only ColorPickerDialog has a navigation in a dialog, room for content in a dialog and a list. |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | spark-catalog | Jetpack Compose | 61.4 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only IconPickerDialog has a navigation in a dialog, room for content in a dialog and a list. |
| [ColorSelector](spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only ColorSelector can be pressed, has text that can show content, and has a navigation in a dialog. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have room for content in a navigation and a dialog. | Only this one has a region that can show content, and has a region in a dialog and a navigation in a region. Only DialogScaffold has a navigation in a dialog and room for content in a dialog. |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only IconPickerItem has an image that can show an image or media and carry a label, and has text that can show content. |
| [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) | spark-catalog | Jetpack Compose | 51.5 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only EdgeToEdgeExample can scroll, has an image that can show an image or media, and has a button that can be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
