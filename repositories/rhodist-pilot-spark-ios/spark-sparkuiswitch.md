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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isOn / isEnabled. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 485 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
