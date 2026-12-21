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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, properties, contentPadding, snackbarHost, modifier, title, actions, mainButton, supportButton, contentWindowInsets, inEdgeToEdge, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: snackbarHost (slot), title (slot), actions (slot), mainButton (slot), supportButton (slot), content (slot). _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 466 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
