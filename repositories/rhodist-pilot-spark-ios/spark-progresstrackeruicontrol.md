---
name: ProgressTrackerUIControl
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerUIControl.swift
framework: UIKit
written or installed: written
owner: none
score: 85.87
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - interaction tests
  - small files
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressTrackerUIControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ProgressTrackerUIControl"]{1.0000, 1.0000, 0.9833, 0.5714, 0.4154, 1.0000, 0.8892, 1.0000, 0.5556, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 699 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerUIControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxView: [0.55, 0.41]
    ToggleItem: [0.54, 0.22]
    AddButton: [0.51, 0.28]
    Button: [0.49, 0.60]
    IconButton: [0.48, 0.10]
    Carousel.PageIndicator: [0.48, 0.45]
    SparkUIRatingInput: [0.46, 0.36]
    CopyCodeButton: [0.45, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both are buttons. Both can be selected, and have a button that can describe its value in words and be pressed. | Only this one has a button that can carry a label and show content. Only CheckboxView can appear elsewhere on the page and appear only sometimes, and has text in a button. |
| [ToggleItem](../compose-material3/material3-toggleitem.md) | material3 | Jetpack Compose | 69.1 | Both are buttons. Both have a button that can be selected, show content and be pressed. | Only this one has a button that can describe its value in words and carry a label. Only ToggleItem has room for content in a button. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has a button that can describe its value in words and be selected. Only AddButton can appear only sometimes. |
| [Button](../rhodist-pilot-known-components/acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both are buttons. Both have a button that can describe its value in words, carry a label and be pressed. | Only this one has a button that can be selected and show content. Only Button can appear only sometimes, has a progress bar that can be hidden, and has a button that can be disabled. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has a button that can describe its value in words and be selected. Only IconButton has a button that can be disabled. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has a button that can describe its value in words and be selected. Only Carousel.PageIndicator has room for content in a button. |
| [SparkUIRatingInput](spark-sparkuiratinginput.md) | Spark | UIKit | 77.7 | Both are buttons. Both have a button that can describe its value in words and be pressed. | Only this one has a button that can be selected, carry a label and show content. Only SparkUIRatingInput can appear only sometimes, has a button that can hold a value, and has an image that can show an image or media. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has a button that can describe its value in words, be selected and show content. Only CopyCodeButton can appear only sometimes. |
