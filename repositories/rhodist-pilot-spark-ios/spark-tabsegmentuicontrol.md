---
name: TabSegmentUIControl
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/UIKit/Internal/TabSegmentUIControl.swift
framework: UIKit
written or installed: written
owner: none
score: 87.22
findings:
  - component description
  - edge case coverage
  - interaction tests
  - small files
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabSegmentUIControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabSegmentUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabSegmentUIControl"]{1.0000, 1.0000, 1.0000, 0.4000, 0.6769, 1.0000, 0.9997, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 301 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TabSegmentUIControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabSegmentUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerIndicatorUIControl: [0.60, 0.38]
    ChipUIView: [0.60, 0.32]
    TextLinkUIView: [0.58, 0.35]
    SparkUIChip: [0.58, 0.46]
    TabItemUIView: [0.54, 0.50]
    SparkUIButton: [0.54, 0.49]
    FormFieldUIView: [0.49, 0.28]
    SparkUICheckbox: [0.49, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can show an image or media, be selected and show content. Only ProgressTrackerIndicatorUIControl has text that can show content. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only this one has a button that can show an image or media and be selected. Only ChipUIView has a menu item in a button. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, have a button that can show an image or media and be pressed, and have an image that can show an image or media. | Only this one has a button that can be selected, has an image that can be hidden, and has text that can be hidden. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can show an image or media, be selected and show content. Only SparkUIChip has a button that can carry a label. |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can show content. | Only this one has a button that can show an image or media and be selected. Only TabItemUIView has a button that can carry a label, has text that can show content, and has a menu item in a button. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media and be selected, and has an image that can be hidden. |
| [FormFieldUIView](spark-formfielduiview.md) | Spark | UIKit | 73.8 | Both have a button that can show an image or media, have an image that can be hidden and show an image or media, and have text that can be hidden. | Only this one has a button that can be selected and show content, and has text in a button. Only FormFieldUIView has text. Not found in FormFieldUIView: what it is for. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has a button that can show an image or media and be selected, and has an image that can be hidden. Only SparkUICheckbox can describe its value in words. |
