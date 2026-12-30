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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isSelected / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 391 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
    CheckboxView: [0.47, 0.54]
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
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 82.3 | Both are buttons. Both can describe its value in words, have a button that can be pressed, and have text in a button. | Only this one has text that can be hidden. Only CheckboxView can be selected, appear elsewhere on the page and appear only sometimes. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ProgressTrackerIndicatorUIControl has an image that can be hidden and show an image or media, and has text that can show content. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can describe its value in words. Only ChipUIView has an image that can be hidden and show an image or media, and has a button that can show content. |
| [ButtonUIView](spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both are buttons. Both can be hidden, have a button that can be pressed, and have text. | Only this one can describe its value in words, has text that can be hidden, and has text in a button. Only ButtonUIView has text. |
