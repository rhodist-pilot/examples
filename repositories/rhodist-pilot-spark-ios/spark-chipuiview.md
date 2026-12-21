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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isEnabled / isSelected / isHighlighted. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: action (event). _Effort: large._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isEnabled, isSelected, isHighlighted, alignment, textLabel, imageView. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Code Quality

- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **File size.** The component is 400 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
