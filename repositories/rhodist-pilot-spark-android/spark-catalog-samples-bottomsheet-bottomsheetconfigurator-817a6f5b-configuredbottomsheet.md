---
name: ConfiguredBottomSheet
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/bottomsheet/BottomSheetConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 51.12
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BottomSheet
  - ConfiguredBottomSheet · spark-catalog
  - SparkModalBottomSheet
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfiguredBottomSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredBottomSheet
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredBottomSheet"]{1.0000, 0.8333, 0.0714, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: bottomSheetContentExample, openBottomSheet, isDragHandlerEnabled, onDismissRequest, onHideBottomSheetClicked, bottomSheetState. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BottomSheet"] --> c["ConfiguredBottomSheet"]
  p1["IllustrationContent"] --> c
  p2["ImageContent"] --> c
  p3["ListContent"] --> c
  p4["TextContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredBottomSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredBottomSheet · spark-catalog: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomSheet: [0.83, 0.97]
    ConfiguredBottomSheet · spark-catalog: [0.83, 0.53]
    SparkModalBottomSheet: [0.83, 0.85]
    BottomSheetScaffold: [0.55, 0.97]
    TimePickerDialog: [0.48, 0.95]
    DialogScaffold: [0.39, 0.75]
    PopoverPopup: [0.33, 0.97]
    ModalScaffold: [0.33, 0.97]
```

The most similar is BottomSheet. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomSheet](spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) | spark | Jetpack Compose | 71.9 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [BottomSheetScaffold](spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can appear elsewhere on the page. Only BottomSheetScaffold can carry a label. |
| [TimePickerDialog](../compose-material3/material3-timepickerdialog.md) | material3 | Jetpack Compose | 77.9 | Both are dialogs. Both can appear elsewhere on the page and show content, and have room for content in a dialog and a dialog. | Only this one can appear only sometimes, and has a dialog that can show content. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only DialogScaffold has a navigation that can show content, and has a navigation in a dialog and room for content in a navigation. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both have a dialog that can show content. | Only this one can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. Only PopoverPopup has a dialog that can carry a description, respond to keys and carry a label. |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only ModalScaffold has a navigation that can show content, has a region that can show content, and has a navigation in a dialog. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
