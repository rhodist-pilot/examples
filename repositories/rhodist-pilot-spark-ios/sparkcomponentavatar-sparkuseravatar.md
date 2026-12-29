---
name: SparkUserAvatar
repository: rhodist-pilot/spark-ios
source: Modules/Components/Avatar/Sources/Core/View/Public/User/SparkUserAvatar.swift
framework: SwiftUI
written or installed: written
owner: none
score: 69.5
findings:
  - accessibility tests
  - edge case coverage
  - input defaults
  - input naming
  - interaction tests
  - keyboard operability
  - null tolerance
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkUserAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUserAvatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUserAvatar"]{0.5000, 1.0000, 0.6667, 0.7857, 0.4462, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), cornerView (slot), image (slot). Rename them to match. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Avatar"] --> c["SparkUserAvatar"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUserAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUserAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar: [0.73, 0.64]
    SparkCompanyAvatar: [0.73, 0.50]
    FloatingActionButton: [0.57, 0.74]
    LargeFloatingActionButton: [0.57, 0.74]
    SmallFloatingActionButton: [0.57, 0.74]
    SparkUITextLink: [0.54, 0.79]
    TextFieldSideView: [0.53, 0.58]
    UpNavigationIcon: [0.50, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar](sparkcomponentavatar-avatar.md) | SparkComponentAvatar | SwiftUI | 77.7 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only this one has text. |
| [SparkCompanyAvatar](sparkcomponentavatar-sparkcompanyavatar.md) | SparkComponentAvatar | SwiftUI | 69.3 | Both are buttons. Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only this one has text. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has text. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has text. Only LargeFloatingActionButton has an image in a button. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has text. Only SmallFloatingActionButton has an image in a button. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have text. | Only this one can show a hint and appear only sometimes, and has text. Only SparkUITextLink can be hidden, and has text in a button. |
| [TextFieldSideView](sparkdemo-textfieldsideview.md) | SparkDemo | SwiftUI | 74.5 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint. Only TextFieldSideView can appear elsewhere on the page, has a button that can be disabled, and has room for content. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can show a hint and appear only sometimes, and has text. Only UpNavigationIcon has an image that can carry a label, and has an image in a button. |
