---
name: BottomSheetScaffold
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 82.06
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - input naming
  - locale aware formatting
  - pluralization
  - rtl layout awareness
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# BottomSheetScaffold

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BottomSheetScaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BottomSheetScaffold"]{1.0000, 0.8333, 0.7569, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: sheetPeekHeight, sheetDragHandle. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: sheetContent (slot), sheetDragHandle (slot), topBar (slot), snackbarHost (slot), content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DragHandle"] --> c["BottomSheetScaffold"]
```

## Similarity

```mermaid
quadrantChart
    title BottomSheetScaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BottomSheetScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomSheet: [0.55, 0.49]
    ConfiguredBottomSheet · spark-catalog: [0.55, 0.03]
    ConfiguredBottomSheet · spark-catalog: [0.55, 0.03]
    SparkModalBottomSheet: [0.55, 0.33]
    PopoverPopup: [0.38, 0.48]
    WaDialog: [0.33, 0.36]
    WaDrawer: [0.33, 0.36]
    Content: [0.32, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomSheet](spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can carry a label. Only BottomSheet can appear elsewhere on the page. |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can carry a label. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page. |
| [ConfiguredBottomSheet · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can carry a label. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page. |
| [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) | spark | Jetpack Compose | 71.9 | Both are dialogs. Both can appear only sometimes, have a dialog that can show content, and have room for content in a dialog. | Only this one can carry a label. Only SparkModalBottomSheet can appear elsewhere on the page. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both can carry a label, and have a dialog that can show content. | Only this one can appear only sometimes, and has room for content in a dialog. Only PopoverPopup has a dialog that can carry a description and respond to keys. |
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 73.7 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only WaDialog can be hidden, has a dialog that can be pressed, and has a heading that can show content. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 73.8 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only WaDrawer can be hidden, has a dialog that can be pressed, and has a heading that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only Content has a dialog that can react to focus, take focus and be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
