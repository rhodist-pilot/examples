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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, contentDescription, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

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
