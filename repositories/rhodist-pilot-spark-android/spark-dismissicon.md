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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, onClick. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 651 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
