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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: state, peekHeight, sheetMaxWidth, sheetSwipeEnabled, shape, containerColor, contentColor, tonalElevation, shadowElevation, dragHandle, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: dragHandle (slot), content (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Accessibility attributes.** Some accessibility attributes don't exist, so screen readers ignore them. Remove them, or replace them with ones the platform defines. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 354 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
