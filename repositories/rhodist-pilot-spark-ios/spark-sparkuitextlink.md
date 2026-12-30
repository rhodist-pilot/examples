---
name: SparkUITextLink
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift
framework: UIKit
written or installed: written
owner: none
score: 86.94
findings:
  - accessibility tests
  - edge case coverage
  - few inputs
  - input defaults
  - interaction tests
  - null tolerance
  - usage examples
very similar components:
  - SparkUIButton
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUITextLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUITextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUITextLink"]{1.0000, 1.0000, 0.8689, 0.7857, 0.3846, 1.0000, 1.0000, 1.0000, 1.0000, 0.5556, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title SparkUITextLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUITextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIButton: [0.75, 0.49]
    TextLinkUIView: [0.69, 0.35]
    FloatingActionButton: [0.67, 0.45]
    LargeFloatingActionButton: [0.67, 0.45]
    SmallFloatingActionButton: [0.67, 0.45]
    SparkUICheckbox: [0.62, 0.38]
    ProgressTrackerIndicatorUIControl: [0.61, 0.38]
    SnackbarUIView: [0.60, 0.42]
```

The most similar is SparkUIButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only SparkUIButton has text that can be hidden. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only TextLinkUIView has a button that can show an image or media. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can be hidden, and has text in a button. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can be hidden, and has text in a button. Only LargeFloatingActionButton has an image in a button. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can be hidden, and has text in a button. Only SmallFloatingActionButton has an image in a button. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only SparkUICheckbox can describe its value in words, and has text that can be hidden. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text that can be hidden and show content. |
| [SnackbarUIView](spark-snackbaruiview.md) | Spark | UIKit | 82.3 | Both can be hidden, have an image that can show an image or media, and have a button that can be pressed. | Not found in SnackbarUIView: what it is for. |
