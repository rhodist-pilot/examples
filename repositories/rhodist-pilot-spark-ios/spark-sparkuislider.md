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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isContinuous / isFloatingValueLabel / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input count.** The component takes 24 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: accessibilityLabel, accessibilityValue. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **File size.** The component is 447 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
