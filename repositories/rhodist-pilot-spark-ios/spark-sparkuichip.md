---
name: SparkUIChip
repository: rhodist-pilot/spark-ios
source: Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift
framework: UIKit
written or installed: written
owner: none
score: 84.76
findings:
  - accessibility tests
  - boolean input hygiene
  - edge case coverage
  - few inputs
  - input defaults
  - interaction tests
  - null tolerance
  - small files
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkUIChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIChip"]{1.0000, 1.0000, 0.6907, 0.7857, 0.4154, 1.0000, 0.9731, 1.0000, 1.0000, 0.4444, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isSelected / isHighlighted / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 397 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkUIChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIChip: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerIndicatorUIControl: [0.72, 0.42]
    TabItemUIView: [0.72, 0.54]
    ChipUIView: [0.65, 0.36]
    SparkUIButton: [0.65, 0.53]
    TabSegmentUIControl: [0.58, 0.54]
    SparkUITextLink: [0.58, 0.54]
    Button: [0.57, 0.61]
    SparkUICheckbox: [0.57, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can carry a label. Only ProgressTrackerIndicatorUIControl has text that can show content. |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have a button that can carry a label, and have text that can be hidden. | Only TabItemUIView has a button that can show content, has text that can show content, and has a menu item in a button. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can carry a label. Only ChipUIView has a button that can show content, and has a menu item in a button. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can carry a label. |
| [TabSegmentUIControl](spark-tabsegmentuicontrol.md) | Spark | UIKit | 87.2 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can carry a label. Only TabSegmentUIControl has a button that can show an image or media, be selected and show content. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, has a button that can carry a label, and has text that can be hidden. |
| [Button](../rhodist-pilot-known-components/acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has text that can be hidden. Only Button has a progress bar that can be hidden, and has a button that can describe its value in words and be disabled. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can carry a label. Only SparkUICheckbox can describe its value in words. |
