---
name: TabItemUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabItemUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 87.31
findings:
  - boolean input hygiene
  - edge case coverage
  - few inputs
  - input defaults
  - interaction tests
  - null tolerance
  - small files
  - usage examples
very similar components:
  - ChipUIView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabItemUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabItemUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TabItemUIView"]{1.0000, 1.0000, 0.6333, 0.7857, 0.6769, 1.0000, 0.9814, 1.0000, 1.0000, 0.4286, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isSelected / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 367 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TabItemUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabItemUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipUIView: [0.75, 0.32]
    SparkUIChip: [0.72, 0.46]
    ProgressTrackerIndicatorUIControl: [0.67, 0.37]
    TabSegmentUIControl: [0.54, 0.50]
    SparkUICheckbox: [0.53, 0.37]
    SparkUIButton: [0.53, 0.49]
    SparkUISwitch: [0.52, 0.32]
    Button: [0.52, 0.56]
```

The most similar is ChipUIView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only this one has a button that can carry a label, and has text that can show content. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, have a button that can carry a label, and have text that can be hidden. | Only this one has a button that can show content, has text that can show content, and has a menu item in a button. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can carry a label and show content, and has a menu item in a button. |
| [TabSegmentUIControl](spark-tabsegmentuicontrol.md) | Spark | UIKit | 87.2 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only this one has a button that can carry a label, has text that can show content, and has a menu item in a button. Only TabSegmentUIControl has a button that can show an image or media and be selected. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can carry a label and show content. Only SparkUICheckbox can describe its value in words. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can carry a label and show content. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has a button that can carry a label and show content. Only SparkUISwitch can describe its value in words. |
| [Button](../rhodist-pilot-known-components/acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has text that can be hidden, has a button that can show content, and has a menu item in a button. Only Button has a progress bar that can be hidden, and has a button that can describe its value in words and be disabled. |
