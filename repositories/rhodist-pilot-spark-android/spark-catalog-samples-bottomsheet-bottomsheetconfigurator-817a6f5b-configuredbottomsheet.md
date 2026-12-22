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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bottomSheetContentExample, openBottomSheet, isDragHandlerEnabled, onDismissRequest, onHideBottomSheetClicked, bottomSheetState. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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
