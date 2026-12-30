---
name: ChipUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Chip/Sources/Core/View/Deprecated/ChipUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 76.3
findings:
  - accessibility tests
  - boolean input hygiene
  - button name
  - edge case coverage
  - few inputs
  - input defaults
  - input documentation
  - input naming
  - interaction tests
  - no dead code
  - null tolerance
  - small files
  - usage examples
very similar components:
  - TabItemUIView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ChipUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ChipUIView"]{0.7500, 1.0000, 0.5286, 0.6539, 0.4154, 1.0000, 0.9056, 1.0000, 1.0000, 0.2000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isEnabled / isSelected / isHighlighted. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: action (event). Rename them to match. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: isEnabled, isSelected, isHighlighted, alignment, textLabel, imageView. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Code Quality

- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 400 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    TabItemUIView: [0.75, 0.68]
    ProgressTrackerIndicatorUIControl: [0.70, 0.56]
    SparkUIChip: [0.65, 0.64]
    SparkUIButton: [0.62, 0.67]
    TabSegmentUIControl: [0.60, 0.68]
    SparkUICheckbox: [0.59, 0.55]
    SparkUISwitch: [0.58, 0.50]
    SparkUITextLink: [0.54, 0.68]
```

The most similar is TabItemUIView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only TabItemUIView has a button that can carry a label, and has text that can show content. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can show content, and has a menu item in a button. Only ProgressTrackerIndicatorUIControl has text that can show content. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can show content, and has a menu item in a button. Only SparkUIChip has a button that can carry a label. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, has a button that can show content, and has a menu item in a button. |
| [TabSegmentUIControl](spark-tabsegmentuicontrol.md) | Spark | UIKit | 87.2 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only this one has a menu item in a button. Only TabSegmentUIControl has a button that can show an image or media and be selected. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can show content. Only SparkUICheckbox can describe its value in words. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can show content. Only SparkUISwitch can describe its value in words. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, has text that can be hidden, and has a button that can show content. |
