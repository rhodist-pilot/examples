---
name: StandardBottomSheet
repository: compose/material3
source: commonMain/androidx/compose/material3/BottomSheetScaffold.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 60.38
findings:
  - component description
  - controlled uncontrolled support
  - defined annotations
  - element access
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - no dead code
  - semantic elements
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StandardBottomSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StandardBottomSheet
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["StandardBottomSheet"]{0.6250, 1.0000, 0.5667, 0.0000, 0.4286, 0.6892, 1.0000, 0.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: state, peekHeight, sheetMaxWidth, sheetSwipeEnabled, shape, containerColor, contentColor, tonalElevation, shadowElevation, dragHandle, content. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: dragHandle (slot), content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Defined annotations.** Remove the accessibility attributes the platform does not define, or replace them with ones it does. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 354 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DragHandleWithTooltip"] --> c["StandardBottomSheet"]
  p1["SideEffect"] --> c
  c --> u0["BottomSheetScaffold"]
```

**Components built on StandardBottomSheet**

- [BottomSheetScaffold](material3-bottomsheetscaffold.md)

## Similarity

```mermaid
quadrantChart
    title StandardBottomSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StandardBottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomSheetScaffold: [0.27, 0.74]
    TreeNodeContent: [0.27, 0.57]
    AppButton: [0.19, 0.58]
    ButtonView: [0.19, 0.59]
    IconButtonView: [0.19, 0.64]
    Dropdown.Trigger: [0.19, 0.84]
    UploadTrigger: [0.18, 0.66]
    ImgCrop: [0.18, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BottomSheetScaffold](material3-bottomsheetscaffold.md) | material3 | Jetpack Compose | 74.5 | Both can take drag and drop, be disabled, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TreeNodeContent](../rhodist-pilot-naive-ui/naive-ui-treenodecontent.md) | naive-ui | Vue | 64.6 | Both can take drag and drop, be pressed, appear only sometimes and show content. | Only this one can be disabled. Not found in this one: what it is for. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both can be disabled, be pressed, appear only sometimes and show content. | Only this one can take drag and drop. Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled, be pressed and appear only sometimes. | Only this one can take drag and drop and show content. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled, be pressed and appear only sometimes. | Only this one can take drag and drop and show content. Not found in this one: what it is for. |
| [Dropdown.Trigger](../rhodist-pilot-spark-web/spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both can be disabled, be pressed, appear only sometimes and show content. | Only this one can take drag and drop. Only Dropdown.Trigger has an icon that can draw a picture. Not found in this one: what it is for. |
| [UploadTrigger](../rhodist-pilot-naive-ui/naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, be disabled, be pressed and appear only sometimes. | Only UploadTrigger has text that can carry a label and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled, be pressed, appear only sometimes and show content. | Only this one can take drag and drop. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
