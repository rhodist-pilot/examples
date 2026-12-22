---
name: DisplayModeToggle
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePickerDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.79
findings:
  - button name
  - component description
  - composed content
  - few runtime dependencies
  - tree shakability
very similar components:
  - CloseIconButton
  - UpNavigationIcon
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DisplayModeToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DisplayModeToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["DisplayModeToggle"]{0.8000, 1.0000, 1.0000, 0.5714, 0.5477, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title DisplayModeToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DisplayModeToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIconButton: [0.87, 0.32]
    UpNavigationIcon: [0.77, 0.40]
    YearPickerMenuButton: [0.67, 0.20]
    TextFieldIconButton: [0.66, 0.53]
    FloatingActionButton: [0.64, 0.47]
    LargeFloatingActionButton: [0.64, 0.47]
    SmallFloatingActionButton: [0.64, 0.47]
    TextFieldClearButton: [0.64, 0.14]
```

The most similar is CloseIconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have a button that can be pressed. | — |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. |
| [YearPickerMenuButton](material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. Only YearPickerMenuButton has a button that can show content, and has room for content in a button. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page. Only TextFieldIconButton has a button that can be disabled. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both can carry a label, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one can appear elsewhere on the page, and has an image that can carry a label. Only TextFieldClearButton has a button that can carry a label. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
