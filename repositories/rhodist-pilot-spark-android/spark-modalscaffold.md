---
name: ModalScaffold
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.89
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - small files
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ColorPickerDialog
  - IconPickerDialog
  - PhoneLandscapeModalScaffold
  - PhonePortraitModalScaffold
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ModalScaffold

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModalScaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ModalScaffold"]{1.0000, 0.7918, 0.7670, 0.8923, 0.3334, 0.9039, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: contentPadding, contentWindowInsets. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 466 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogScaffold"] --> c["ModalScaffold"]
  p1["PhoneLandscapeModalScaffold"] --> c
  p2["PhonePortraitModalScaffold"] --> c
  c --> u0["ColorPickerDialog"]
  c --> u1["EdgeToEdgeExample"]
  c --> u2["IconPickerDialog"]
  c --> u3["ModalSample"]
```

**Components built on ModalScaffold**

- [ColorPickerDialog](spark-catalog-colorpickerdialog.md)
- [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md)
- [IconPickerDialog](spark-catalog-iconpickerdialog.md)
- [ModalSample](spark-catalog-modalsample.md)

## Similarity

```mermaid
quadrantChart
    title ModalScaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModalScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPickerDialog: [0.84, 0.03]
    IconPickerDialog: [0.84, 0.06]
    PhoneLandscapeModalScaffold: [0.83, 0.15]
    PhonePortraitModalScaffold: [0.83, 0.25]
    ColorSelector: [0.68, 0.04]
    DialogScaffold: [0.62, 0.14]
    IconPickerItem: [0.54, 0.08]
    EdgeToEdgeExample: [0.50, 0.03]
```

The most similar is ColorPickerDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | spark-catalog | Jetpack Compose | 52.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only ColorPickerDialog has a list and text. |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | spark-catalog | Jetpack Compose | 61.4 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only IconPickerDialog has a list and text. |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | spark | Jetpack Compose | 66.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only this one has a navigation in a dialog and room for content in a dialog. |
| [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) | spark | Jetpack Compose | 73.0 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only this one has a navigation in a dialog and room for content in a dialog. |
| [ColorSelector](spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only ColorSelector can be pressed, has text that can show content, and has a list. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only this one has a region that can show content, and has a region in a dialog and a navigation in a region. |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only IconPickerItem has an image that can show an image or media and carry a label, and has text that can show content. |
| [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) | spark-catalog | Jetpack Compose | 51.5 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only EdgeToEdgeExample can scroll, has an image that can show an image or media, and has a button that can be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
