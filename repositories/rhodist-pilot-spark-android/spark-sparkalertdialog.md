---
name: SparkAlertDialog
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 70.52
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - focus management
  - input documentation
  - input naming
  - locale aware formatting
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AlertDialog
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkAlertDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkAlertDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkAlertDialog"]{0.3333, 1.0000, 0.7945, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismissRequest, confirmButton, modifier, dismissButton, icon, title, text, shape, containerColor, iconContentColor, titleContentColor, textContentColor, tonalElevation, properties. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: confirmButton (slot), dismissButton (slot), icon (slot), title (slot), text (slot). _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkAlertDialog"] --> u0["AlertDialog"]
```

**Components built on SparkAlertDialog**

- [AlertDialog](spark-alertdialog.md)

## Similarity

```mermaid
quadrantChart
    title SparkAlertDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkAlertDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog: [0.80, 0.71]
    AlertDialogContent: [0.32, 0.63]
    AlertDialogImpl: [0.31, 0.37]
    DatePickerDialog: [0.31, 0.52]
    AlertDialog.Content: [0.30, 0.61]
    A11yAlertDialog: [0.04, 0.32]
    SingleColorSlider: [0.03, 0.39]
    CloseButton: [0.03, 0.45]
```

The most similar is AlertDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog](spark-alertdialog.md) | spark | Jetpack Compose | 83.0 | Both are alert dialogs. Both have an alert dialog that can show content, and have room for content in an alert dialog. | — |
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
