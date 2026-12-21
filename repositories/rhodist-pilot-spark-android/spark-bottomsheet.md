---
name: BottomSheet
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.34
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - pluralization
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ConfiguredBottomSheet · spark-catalog
  - ConfiguredBottomSheet · spark-catalog
  - SparkModalBottomSheet
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BottomSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BottomSheet
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BottomSheet"]{1.0000, 0.8889, 0.6875, 0.8923, 0.3334, 1.0000, 1.0000, 0.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismissRequest, dragHandle, applyTempStatusBarPadding. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: dragHandle (slot), content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkModalBottomSheet"] --> c["BottomSheet"]
  c --> u0["ConfiguredBottomSheet · spark-catalog"]
  c --> u1["ConfiguredBottomSheet · spark-catalog"]
```

**Components built on BottomSheet**

- [ConfiguredBottomSheet · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md)
- [ConfiguredBottomSheet · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md)

## Similarity

```mermaid
quadrantChart
    title BottomSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredBottomSheet · spark-catalog: [0.83, 0.03]
    ConfiguredBottomSheet · spark-catalog: [0.83, 0.03]
    SparkModalBottomSheet: [0.83, 0.34]
    BottomSheetScaffold: [0.55, 0.51]
    TimePickerDialog: [0.48, 0.44]
    DialogScaffold: [0.39, 0.25]
    PopoverPopup: [0.33, 0.47]
    ModalScaffold: [0.33, 0.61]
```

The most similar is ConfiguredBottomSheet · spark-catalog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) | spark | Jetpack Compose | 71.9 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can show content, and have room for content in a dialog. | — |
| [BottomSheetScaffold](spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can appear elsewhere on the page. Only BottomSheetScaffold can carry a label. |
| [TimePickerDialog](../compose-material3/material3-timepickerdialog.md) | material3 | Jetpack Compose | 77.9 | Both are dialogs. Both can appear elsewhere on the page and show content, and have room for content in a dialog and a dialog. | Only this one can appear only sometimes, and has a dialog that can show content. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only DialogScaffold has a navigation that can show content, and has a navigation in a dialog and room for content in a navigation. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 79.6 | Both are dialogs. Both have a dialog that can show content. | Only this one can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. Only PopoverPopup has a dialog that can carry a description, respond to keys and carry a label. |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only ModalScaffold has a navigation that can show content, has a region that can show content, and has a navigation in a dialog. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
