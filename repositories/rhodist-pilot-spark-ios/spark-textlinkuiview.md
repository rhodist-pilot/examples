---
name: TextLinkUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 78.12
findings:
  - accessibility tests
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - few inputs
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - small files
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextLinkUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextLinkUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextLinkUIView"]{1.0000, 0.4473, 0.8400, 0.5495, 0.3846, 1.0000, 0.9889, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: accessibilityLabel. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **File size.** The component is 340 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TextLinkUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextLinkUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITextLink: [0.69, 0.65]
    SparkUIButton: [0.64, 0.64]
    SnackbarUIView: [0.60, 0.57]
    TabSegmentUIControl: [0.58, 0.65]
    SparkUICheckbox: [0.55, 0.52]
    ProgressTrackerIndicatorUIControl: [0.55, 0.53]
    SparkUISwitch: [0.54, 0.47]
    FloatingActionButton: [0.53, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media. Only SparkUIButton has text that can be hidden. |
| [SnackbarUIView](spark-snackbaruiview.md) | Spark | UIKit | 82.3 | Both can be hidden, have an image that can show an image or media, and have a button that can be pressed. | Not found in SnackbarUIView: what it is for. |
| [TabSegmentUIControl](spark-tabsegmentuicontrol.md) | Spark | UIKit | 87.2 | Both are buttons. Both can be hidden, have a button that can show an image or media and be pressed, and have an image that can show an image or media. | Only TabSegmentUIControl has a button that can be selected, has an image that can be hidden, and has text that can be hidden. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media. Only SparkUICheckbox can describe its value in words, and has text that can be hidden. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media. Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text that can be hidden and show content. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media. Only SparkUISwitch can describe its value in words, and has text that can be hidden. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can be hidden, has a button that can show an image or media, and has text in a button. Only FloatingActionButton has an image in a button. |
