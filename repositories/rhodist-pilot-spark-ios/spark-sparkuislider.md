---
name: SparkUISlider
repository: rhodist-pilot/spark-ios
source: Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift
framework: UIKit
written or installed: written
owner: none
score: 82.13
findings:
  - accessibility tests
  - boolean input hygiene
  - edge case coverage
  - few inputs
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - small files
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkUISlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUISlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUISlider"]{1.0000, 1.0000, 0.5185, 0.7619, 0.4154, 1.0000, 0.9592, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isContinuous / isFloatingValueLabel / isEnabled. _Effort: large._
- **Input count.** The component takes 24 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: accessibilityLabel, accessibilityValue. _Effort: small._

#### Code Quality

- **File size.** The component is 447 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAdaptiveUIStackView"] --> c["SparkUISlider"]
  p1["SteppedSlider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkUISlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUISlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIRadioButton: [0.43, 0.46]
    SparkUIChip: [0.41, 0.54]
    SparkUICheckbox: [0.40, 0.46]
    SparkUISwitch: [0.40, 0.40]
    TextFieldAddonsUIView: [0.39, 0.36]
    TabItemUIView: [0.39, 0.59]
    SparkTextLink: [0.38, 0.52]
    SparkUIButton: [0.38, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIRadioButton](spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can carry a label, and has a slider that can change a value and hold a value. Only SparkUIRadioButton can describe its value in words. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both can carry a label, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has a slider that can change a value and hold a value, and has a slider in a button. Only SparkUIChip has an image that can show an image or media. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can carry a label, and has a slider that can change a value and hold a value. Only SparkUICheckbox can describe its value in words, and has an image that can show an image or media. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can carry a label, and has a slider that can change a value and hold a value. Only SparkUISwitch can describe its value in words, and has an image that can show an image or media. |
| [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) | Spark | UIKit | 73.5 | Both are buttons. Both can hold a value, change a value and be hidden, and have a button that can be pressed. | Only this one has a slider that can change a value and hold a value, and has text that can be hidden. Only TextFieldAddonsUIView has a text field that can change a value and hold a value. |
| [TabItemUIView](spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both can carry a label, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one has a slider that can change a value and hold a value, and has a slider in a button. Only TabItemUIView has an image that can show an image or media, has a button that can show content, and has text that can show content. |
| [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can be hidden and carry a label, have a button that can be pressed, and have text in a button. | Only this one has a slider that can change a value and hold a value, and has text that can be hidden. Only SparkTextLink can appear only sometimes. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both are buttons. Both have text that can be hidden, have a button that can be pressed, and have text in a button. | Only this one can carry a label, and has a slider that can change a value and hold a value. Only SparkUIButton has an image that can show an image or media. |
