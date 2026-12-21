---
name: Avatar
repository: rhodist-pilot/spark-ios
source: Modules/Components/Avatar/Sources/Core/View/Internal/Avatar.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.74
findings:
  - accessibility tests
  - button name
  - component description
  - edge case coverage
  - image name
  - input defaults
  - interaction tests
  - no dead code
  - null tolerance
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Avatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Avatar"]{0.6000, 1.0000, 0.9000, 0.5714, 0.4462, 1.0000, 0.9667, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Dead code.** Remove the piece of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Avatar"] --> u0["SparkCompanyAvatar"]
  c --> u1["SparkUserAvatar"]
```

**Components built on Avatar**

- [SparkCompanyAvatar](sparkcomponentavatar-sparkcompanyavatar.md)
- [SparkUserAvatar](sparkcomponentavatar-sparkuseravatar.md)

## Similarity

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCompanyAvatar: [0.74, 0.36]
    SparkUserAvatar: [0.73, 0.36]
    FloatingActionButton: [0.58, 0.60]
    LargeFloatingActionButton: [0.58, 0.60]
    SmallFloatingActionButton: [0.58, 0.60]
    SparkUITextLink: [0.54, 0.65]
    UpNavigationIcon: [0.52, 0.54]
    TextFieldSideView: [0.50, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkCompanyAvatar](sparkcomponentavatar-sparkcompanyavatar.md) | SparkComponentAvatar | SwiftUI | 69.3 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | — |
| [SparkUserAvatar](sparkcomponentavatar-sparkuseravatar.md) | SparkComponentAvatar | SwiftUI | 69.5 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only SparkUserAvatar has text. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only LargeFloatingActionButton has an image in a button. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only SmallFloatingActionButton has an image in a button. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only SparkUITextLink can be hidden, and has text in a button. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only UpNavigationIcon has an image that can carry a label, and has an image in a button. |
| [TextFieldSideView](sparkdemo-textfieldsideview.md) | SparkDemo | SwiftUI | 74.5 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint. Only TextFieldSideView can appear elsewhere on the page, has a button that can be disabled, and has text. |
