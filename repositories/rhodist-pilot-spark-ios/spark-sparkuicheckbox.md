---
name: SparkUICheckbox
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/UIKit/SparkUICheckbox.swift
framework: UIKit
written or installed: written
owner: none
score: 79.59
findings:
  - boolean input hygiene
  - button name
  - edge case coverage
  - few inputs
  - input defaults
  - interaction tests
  - no dead code
  - null tolerance
  - small files
  - text overflow handling
  - usage examples
very similar components:
  - SparkUISwitch
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUICheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUICheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUICheckbox"]{0.7500, 1.0000, 0.6500, 0.7857, 0.6769, 1.0000, 0.9322, 1.0000, 0.6000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isSelected / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 424 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SparkUICheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUICheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISwitch: [0.75, 0.45]
    SparkUIButton: [0.71, 0.62]
    SparkUITextLink: [0.62, 0.62]
    SparkUIRadioButton: [0.62, 0.51]
    ProgressTrackerIndicatorUIControl: [0.60, 0.50]
    ChipUIView: [0.59, 0.45]
    SparkUIChip: [0.57, 0.59]
    TextLinkUIView: [0.55, 0.48]
```

The most similar is SparkUISwitch. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both can describe its value in words, have an image that can show an image or media, have text that can be hidden, and have a button that can be pressed. | — |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words, and has text that can be hidden. |
| [SparkUIRadioButton](spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both are buttons. Both can describe its value in words, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can show an image or media. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text that can show content. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ChipUIView has an image that can be hidden, and has a button that can show content. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only SparkUIChip has an image that can be hidden, and has a button that can carry a label. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words, and has text that can be hidden. Only TextLinkUIView has a button that can show an image or media. |
