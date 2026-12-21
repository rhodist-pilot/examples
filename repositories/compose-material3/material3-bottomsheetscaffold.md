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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 354 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: sheetContent (slot), sheetDragHandle (slot), topBar (slot), snackbarHost (slot), content (slot). _Effort: large._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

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
    SparkStepper: [0.22, 0.42]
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
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop and show content. Only SparkStepper can be hidden. Not found in this one: what it is for. |
| [UploadTrigger](../rhodist-pilot-naive-ui/naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, be disabled, be pressed and appear only sometimes. | Only UploadTrigger has text that can carry a label and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |
| [RouteToRebrandedIconButton](../rhodist-pilot-spark-android/spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop. Not found in either: what it is for. |
| [SparkIconButton](../rhodist-pilot-spark-android/spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
