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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, contentPadding, snackbarHost, modifier, mainButton, supportButton, title, actions, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (5 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 466 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
