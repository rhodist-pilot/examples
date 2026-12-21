---
name: ProgressTrackerIndicatorUIControl
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerIndicatorUIControl.swift
framework: UIKit
written or installed: written
owner: none
score: 79.74
findings:
  - accessibility tests
  - button name
  - component description
  - edge case coverage
  - interaction tests
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ProgressTrackerIndicatorUIControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerIndicatorUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ProgressTrackerIndicatorUIControl"]{0.7500, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerIndicatorUIControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerIndicatorUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIChip: [0.72, 0.58]
    ChipUIView: [0.70, 0.44]
    SparkUIButton: [0.69, 0.61]
    TabItemUIView: [0.67, 0.63]
    SparkUITextLink: [0.61, 0.62]
    TabSegmentUIControl: [0.60, 0.62]
    SparkUICheckbox: [0.60, 0.50]
    SparkUISwitch: [0.59, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has text that can show content. Only SparkUIChip has a button that can carry a label. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has text that can show content. Only ChipUIView has a button that can show content, and has a menu item in a button. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has text that can show content. |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only TabItemUIView has a button that can carry a label and show content, and has a menu item in a button. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has text that can be hidden and show content. |
| [TabSegmentUIControl](spark-tabsegmentuicontrol.md) | Spark | UIKit | 87.2 | Both are buttons. Both have an image that can be hidden and show an image or media, have text that can be hidden, and have a button that can be pressed. | Only this one has text that can show content. Only TabSegmentUIControl has a button that can show an image or media, be selected and show content. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has text that can show content. Only SparkUICheckbox can describe its value in words. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has an image that can be hidden, and has text that can show content. Only SparkUISwitch can describe its value in words. |
