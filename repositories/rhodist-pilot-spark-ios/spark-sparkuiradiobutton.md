---
name: SparkUIRadioButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/UIKit/SparkUIRadioButton.swift
framework: UIKit
written or installed: written
owner: none
score: 79.99
findings:
  - boolean input hygiene
  - button name
  - edge case coverage
  - input defaults
  - interaction tests
  - null tolerance
  - simple functions
  - small files
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkUIRadioButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIRadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIRadioButton"]{0.7500, 1.0000, 0.6667, 0.7857, 0.6769, 1.0000, 0.9622, 1.0000, 0.6000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isSelected / isEnabled. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **File size.** The component is 391 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkUIRadioButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIRadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICheckbox: [0.62, 0.49]
    SparkUISwitch: [0.60, 0.44]
    SparkUIButton: [0.53, 0.61]
    AcmeButton: [0.49, 0.57]
    CheckboxView: [0.47, 0.51]
    ProgressTrackerIndicatorUIControl: [0.47, 0.50]
    ChipUIView: [0.47, 0.44]
    ButtonUIView: [0.46, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can describe its value in words, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only SparkUICheckbox has an image that can show an image or media. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both can describe its value in words, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only SparkUISwitch has an image that can show an image or media. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only SparkUIButton has an image that can show an image or media. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both are buttons. Both can describe its value in words and be hidden, have a button that can be pressed, and have text in a button. | Only this one has text that can be hidden. Only AcmeButton has a progress bar that can be hidden, has a button that can be disabled, and has text that can show content. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both are buttons. Both can describe its value in words, have a button that can be pressed, and have text in a button. | Only this one has text that can be hidden. Only CheckboxView can be selected, appear elsewhere on the page and appear only sometimes. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ProgressTrackerIndicatorUIControl has an image that can be hidden and show an image or media, and has text that can show content. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ChipUIView has an image that can be hidden and show an image or media, and has a button that can show content. |
| [ButtonUIView](spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, have a button that can be pressed, and have text. | Only this one can describe its value in words, has text that can be hidden, and has text in a button. Only ButtonUIView has text. |
