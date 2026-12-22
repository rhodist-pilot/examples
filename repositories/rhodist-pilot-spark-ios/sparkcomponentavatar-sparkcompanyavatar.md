---
name: SparkCompanyAvatar
repository: rhodist-pilot/spark-ios
source: Modules/Components/Avatar/Sources/Core/View/Public/Company/SparkCompanyAvatar.swift
framework: SwiftUI
written or installed: written
owner: none
score: 69.27
findings:
  - accessibility tests
  - edge case coverage
  - image name
  - input defaults
  - input naming
  - interaction tests
  - keyboard operability
  - null tolerance
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkCompanyAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkCompanyAvatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkCompanyAvatar"]{0.3000, 1.0000, 0.6667, 0.7857, 0.4462, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: action (event), cornerView (slot), image (slot). _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Avatar"] --> c["SparkCompanyAvatar"]
```

## Similarity

```mermaid
quadrantChart
    title SparkCompanyAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkCompanyAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar: [0.74, 0.64]
    SparkUserAvatar: [0.73, 0.50]
    FloatingActionButton: [0.58, 0.74]
    LargeFloatingActionButton: [0.58, 0.74]
    SmallFloatingActionButton: [0.58, 0.74]
    SparkUITextLink: [0.54, 0.79]
    UpNavigationIcon: [0.52, 0.68]
    TextFieldSideView: [0.50, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar](sparkcomponentavatar-avatar.md) | SparkComponentAvatar | SwiftUI | 77.7 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | — |
| [SparkUserAvatar](sparkcomponentavatar-sparkuseravatar.md) | SparkComponentAvatar | SwiftUI | 69.5 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only SparkUserAvatar has text. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only LargeFloatingActionButton has an image in a button. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only SmallFloatingActionButton has an image in a button. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only SparkUITextLink can be hidden, and has text in a button. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has an image. Only UpNavigationIcon has an image that can carry a label, and has an image in a button. |
| [TextFieldSideView](sparkdemo-textfieldsideview.md) | SparkDemo | SwiftUI | 74.5 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint. Only TextFieldSideView can appear elsewhere on the page, has a button that can be disabled, and has text. |
