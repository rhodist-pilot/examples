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
rhodist version: source-253f0ffe9790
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

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: sheetPeekHeight, sheetDragHandle. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: sheetContent (slot), sheetDragHandle (slot), topBar (slot), snackbarHost (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    WaDialog: [0.33, 0.41]
    WaDrawer: [0.33, 0.41]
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
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 76.8 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only WaDialog can be hidden, has a dialog that can be pressed, and has a heading that can show content. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 76.9 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only WaDrawer can be hidden, has a dialog that can be pressed, and has a heading that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one has a dialog that can show content. Only Content has a dialog that can react to focus, take focus and be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
