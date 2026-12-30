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
rhodist version: source-253f0ffe9790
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

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: accessibilityLabel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **File size.** The component is 340 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
