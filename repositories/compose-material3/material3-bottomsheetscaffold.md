---
name: BottomSheetScaffold
repository: compose/material3
source: commonMain/androidx/compose/material3/BottomSheetScaffold.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.49
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - locale aware formatting
  - no dead code
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["BottomSheetScaffold"]{1.0000, 0.7167, 0.5714, 0.5477, 0.6892, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 354 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: sheetContent (slot), sheetDragHandle (slot), topBar (slot), snackbarHost (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BottomSheetScaffoldLayout"] --> c["BottomSheetScaffold"]
  p1["CompositionLocalProvider"] --> c
  p2["StandardBottomSheet"] --> c
```

## Similarity

```mermaid
quadrantChart
    title BottomSheetScaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BottomSheetScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    StandardBottomSheet: [0.27, 0.26]
    TreeNodeContent: [0.27, 0.34]
    ButtonView: [0.24, 0.35]
    IconButtonView: [0.24, 0.40]
    SparkStepper: [0.22, 0.43]
    UploadTrigger: [0.22, 0.42]
    RouteToRebrandedIconButton: [0.21, 0.62]
    SparkIconButton: [0.21, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [StandardBottomSheet](material3-standardbottomsheet.md) | material3 | Jetpack Compose | 60.4 | Both can take drag and drop, be disabled, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TreeNodeContent](../rhodist-pilot-naive-ui/naive-ui-treenodecontent.md) | naive-ui | Vue | 64.6 | Both can take drag and drop, be pressed, appear only sometimes and show content. | Only this one can be disabled, and has room for content. Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop and show content. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop and show content. Not found in this one: what it is for. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop and show content. Only SparkStepper can be hidden. Not found in this one: what it is for. |
| [UploadTrigger](../rhodist-pilot-naive-ui/naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, be disabled, be pressed and appear only sometimes. | Only UploadTrigger has text that can carry a label and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |
| [RouteToRebrandedIconButton](../rhodist-pilot-spark-android/spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop. Not found in either: what it is for. |
| [SparkIconButton](../rhodist-pilot-spark-android/spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
