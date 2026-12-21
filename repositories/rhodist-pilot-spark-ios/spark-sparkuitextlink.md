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
rhodist version: source-42e1f44fabbe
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

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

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
