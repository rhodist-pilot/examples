---
name: DialogScaffold
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 66.18
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - focus management
  - input documentation
  - input naming
  - rtl layout awareness
  - shadow tokens
  - small files
  - spacing tokens
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogScaffold

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogScaffold
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DialogScaffold"]{0.3333, 0.4944, 0.8572, 0.3750, 0.8923, 0.0000, 0.9039, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClose, contentPadding, snackbarHost, modifier, mainButton, supportButton, title, actions, content. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Shadow tokens.** Some shadows are hardcoded, so they won't change with the design system. Use design tokens for shadows. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 5 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Internationalization

- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 466 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseIconButton"] --> c["DialogScaffold"]
  c --> u0["ModalScaffold"]
```

**Components built on DialogScaffold**

- [ModalScaffold](spark-modalscaffold.md)

## Similarity

```mermaid
quadrantChart
    title DialogScaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    ModalScaffold: [0.62, 0.86]
    ColorPickerDialog: [0.60, 0.28]
    IconPickerDialog: [0.60, 0.42]
    PhoneLandscapeModalScaffold: [0.59, 0.51]
    PhonePortraitModalScaffold: [0.59, 0.61]
    ColorSelector: [0.50, 0.40]
    TimePickerDialog: [0.41, 0.69]
    IconPickerItem: [0.40, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only ModalScaffold has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | spark-catalog | Jetpack Compose | 52.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only ColorPickerDialog has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | spark-catalog | Jetpack Compose | 61.4 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only IconPickerDialog has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | spark | Jetpack Compose | 66.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have room for content in a navigation and a dialog. | Only this one has a navigation in a dialog and room for content in a dialog. Only PhoneLandscapeModalScaffold has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) | spark | Jetpack Compose | 73.0 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have room for content in a navigation and a dialog. | Only this one has a navigation in a dialog and room for content in a dialog. Only PhonePortraitModalScaffold has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [ColorSelector](spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only ColorSelector can be pressed, has a region that can show content, and has text that can show content. |
| [TimePickerDialog](../compose-material3/material3-timepickerdialog.md) | material3 | Jetpack Compose | 77.9 | Both are dialogs. Both can appear elsewhere on the page and show content, and have room for content in a dialog and a dialog. | Only this one has a navigation that can show content, and has a navigation in a dialog and room for content in a navigation. |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only IconPickerItem has a region that can show content, has an image that can show an image or media, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
