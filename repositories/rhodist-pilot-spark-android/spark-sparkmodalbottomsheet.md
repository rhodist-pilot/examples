---
name: SparkModalBottomSheet
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 71.89
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - input documentation
  - input naming
  - loading state handling
  - pluralization
  - rtl layout awareness
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - BottomSheet
  - ConfiguredBottomSheet · spark-catalog
  - ConfiguredBottomSheet · spark-catalog
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkModalBottomSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkModalBottomSheet
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkModalBottomSheet"]{0.3333, 1.0000, 0.8583, 0.7443, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: contentWindowInsets, properties, applyTempStatusBarPadding. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: dragHandle (slot), contentWindowInsets (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkModalBottomSheet"] --> u0["BottomSheet"]
```

**Components built on SparkModalBottomSheet**

- [BottomSheet](spark-bottomsheet.md)

## Similarity

```mermaid
quadrantChart
    title SparkModalBottomSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkModalBottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomSheet: [0.83, 0.66]
    ConfiguredBottomSheet · spark-catalog: [0.83, 0.15]
    ConfiguredBottomSheet · spark-catalog: [0.83, 0.18]
    BottomSheetScaffold: [0.55, 0.67]
    TimePickerDialog: [0.48, 0.60]
    DialogScaffold: [0.39, 0.40]
    PopoverPopup: [0.33, 0.64]
    ModalScaffold: [0.33, 0.77]
```

The most similar is BottomSheet. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomSheet](spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [BottomSheetScaffold](spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can appear elsewhere on the page. Only BottomSheetScaffold can carry a label. |
| [TimePickerDialog](../compose-material3/material3-timepickerdialog.md) | material3 | Jetpack Compose | 77.9 | Both are dialogs. Both can appear elsewhere on the page and show content, and have room for content in a dialog and a dialog. | Only this one can appear only sometimes, and has a dialog that can show content. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only DialogScaffold has a navigation that can show content, and has a navigation in a dialog and room for content in a navigation. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both have a dialog that can show content. | Only this one can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. Only PopoverPopup has a dialog that can carry a description, respond to keys and carry a label. |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only ModalScaffold has a navigation that can show content, has a region that can show content, and has a navigation in a dialog. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
