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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 466 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
