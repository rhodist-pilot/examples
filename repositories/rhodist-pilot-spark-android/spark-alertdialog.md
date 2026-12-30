---
name: AlertDialog
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.02
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input naming
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - SparkAlertDialog
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AlertDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["AlertDialog"]{1.0000, 0.7945, 0.6250, 0.8923, 0.3334, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: confirmButton (slot), dismissButton (slot), icon (slot), title (slot), text (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAlertDialog"] --> c["AlertDialog"]
```

## Similarity

```mermaid
quadrantChart
    title AlertDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAlertDialog: [0.80, 0.29]
    AlertDialogContent: [0.32, 0.42]
    AlertDialogImpl: [0.31, 0.16]
    DatePickerDialog: [0.31, 0.31]
    AlertDialog.Content: [0.30, 0.41]
    A11yAlertDialog: [0.04, 0.11]
    SingleColorSlider: [0.03, 0.18]
    CloseButton: [0.03, 0.24]
```

The most similar is SparkAlertDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkAlertDialog](spark-sparkalertdialog.md) | spark | Jetpack Compose | 70.5 | Both are alert dialogs. Both have an alert dialog that can show content, and have room for content in an alert dialog. | — |
| [AlertDialogContent](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one has room for content in an alert dialog. Only AlertDialogContent can respond to keys and take focus, and has a dialog that can show content. |
| [AlertDialogImpl](../compose-material3/material3-alertdialogimpl.md) | material3 | Jetpack Compose | 62.5 | Both are alert dialogs. Both can show content, and have an alert dialog and room for content in an alert dialog. | Only this one has an alert dialog that can show content. Only AlertDialogImpl can appear elsewhere on the page. |
| [DatePickerDialog](../compose-material3/material3-datepickerdialog.md) | material3 | Jetpack Compose | 71.5 | Both are alert dialogs. Both can show content, and have an alert dialog and room for content in an alert dialog. | Only this one has an alert dialog that can show content. Only DatePickerDialog can appear elsewhere on the page. |
| [AlertDialog.Content](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-content.md) | @spark-ui/components | React | 77.4 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one has room for content in an alert dialog. Only AlertDialog.Content can carry a description, respond to keys and be hidden. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | Both have an alert dialog that can show content. | This one is an alert dialog and A11yAlertDialog is a region. Only this one has room for content in an alert dialog. Only A11yAlertDialog has text that can control another part, has a region that can show content, and has a button that can announce changes. |
| [SingleColorSlider](../rhodist-pilot-ant-design/antd-singlecolorslider.md) | antd | React | 64.0 | Both can show content. | Not found in SingleColorSlider: what it is for and what it is made of. |
| [CloseButton](../rhodist-pilot-headlessui/headlessui-react-closebutton.md) | @headlessui/react | React | 67.4 | Both can show content. | Only this one has room for content in an alert dialog. Not found in CloseButton: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
