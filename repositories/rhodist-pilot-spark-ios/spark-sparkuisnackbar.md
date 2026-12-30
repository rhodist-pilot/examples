---
name: SparkUISnackbar
repository: rhodist-pilot/spark-ios
source: Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift
framework: UIKit
written or installed: written
owner: none
score: 84.92
findings:
  - accessibility tests
  - edge case coverage
  - input defaults
  - null tolerance
  - small files
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUISnackbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUISnackbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUISnackbar"]{1.0000, 0.8444, 0.7857, 0.5000, 1.0000, 0.9892, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 339 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAdaptiveUIStackView"] --> c["SparkUISnackbar"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUISnackbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUISnackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITag: [0.69, 0.52]
    ProgressTrackerIndicatorUIControl: [0.44, 0.41]
    FormFieldUIView: [0.43, 0.31]
    ChipUIView: [0.42, 0.36]
    SparkUIChip: [0.40, 0.50]
    MicroAnimationContentUIView: [0.35, 0.38]
    SparkUIButton: [0.35, 0.53]
    TabItemUIView: [0.33, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUITag](spark-sparkuitag.md) | Spark | UIKit | 86.2 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Not found in either: what it is for. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Only this one has text. Only ProgressTrackerIndicatorUIControl has a button that can be pressed, has text that can show content, and has text in a button. Not found in this one: what it is for. |
| [FormFieldUIView](spark-formfielduiview.md) | Spark | UIKit | 73.8 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Only FormFieldUIView has a button that can show an image or media and be pressed. Not found in either: what it is for. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Only this one has text. Only ChipUIView has a button that can show content and be pressed, and has a menu item in a button. Not found in this one: what it is for. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Only this one has text. Only SparkUIChip has a button that can carry a label and be pressed, and has text in a button. Not found in this one: what it is for. |
| [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) | Spark | UIKit | 78.0 | Both have an image that can show an image or media, and have text that can be hidden. | Only this one has an image that can be hidden, and has text. Only MicroAnimationContentUIView has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both have an image that can show an image or media, and have text that can be hidden. | Only this one has an image that can be hidden, and has text. Only SparkUIButton has a button that can be pressed, and has text in a button. Not found in this one: what it is for. |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both have an image that can be hidden and show an image or media, and have text that can be hidden. | Only this one has text. Only TabItemUIView has a button that can carry a label, show content and be pressed. Not found in this one: what it is for. |
