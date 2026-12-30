---
name: SparkUISwitch
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/Toggle/View/UIKit/SparkUISwitch.swift
framework: UIKit
written or installed: written
owner: none
score: 76.37
findings:
  - boolean input hygiene
  - button name
  - edge case coverage
  - input defaults
  - interaction tests
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - text overflow handling
  - usage examples
very similar components:
  - SparkUICheckbox
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUISwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUISwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUISwitch"]{0.5625, 1.0000, 0.6667, 0.7857, 0.6769, 1.0000, 0.8611, 1.0000, 0.6000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isOn / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 485 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkUISwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUISwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICheckbox: [0.75, 0.55]
    SparkUIButton: [0.68, 0.67]
    SparkUITextLink: [0.60, 0.68]
    SparkUIRadioButton: [0.60, 0.56]
    ProgressTrackerIndicatorUIControl: [0.59, 0.56]
    ChipUIView: [0.58, 0.50]
    SparkUIChip: [0.56, 0.64]
    TextLinkUIView: [0.54, 0.53]
```

The most similar is SparkUICheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can describe its value in words, have an image that can show an image or media, have text that can be hidden, and have a button that can be pressed. | — |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words, and has text that can be hidden. |
| [SparkUIRadioButton](spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both are buttons. Both can describe its value in words, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can show an image or media. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text that can show content. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ChipUIView has an image that can be hidden, and has a button that can show content. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only SparkUIChip has an image that can be hidden, and has a button that can carry a label. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words, and has text that can be hidden. Only TextLinkUIView has a button that can show an image or media. |
