---
name: CheckboxView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Checkbox/Sources/Core/View/SwiftUI/CheckboxView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.54
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - input defaults
  - input documentation
  - input naming
  - interaction tests
  - null tolerance
  - semantic elements
  - spacing tokens
  - theme compatibility
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CheckboxView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CheckboxView"]{0.9211, 0.7386, 0.7500, 0.5000, 0.6154, 1.0000, 1.0000, 1.0000, 0.5556, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: isEnabled, viewModel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: checkedImage (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CheckboxView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerUIControl: [0.55, 0.59]
    AcmeButton: [0.51, 0.56]
    ChipView: [0.48, 0.36]
    SparkUIRadioButton: [0.47, 0.49]
    SparkUIRatingInput: [0.45, 0.45]
    TabItemViewDeprecated: [0.43, 0.51]
    TabSingleItemDeprecated: [0.43, 0.59]
    SparkUICheckbox: [0.43, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) | Spark | UIKit | 85.9 | Both are buttons. Both can be selected, and have a button that can describe its value in words and be pressed. | Only this one can appear elsewhere on the page and appear only sometimes, and has text in a button. Only ProgressTrackerUIControl has a button that can carry a label and show content. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both are buttons. Both can appear only sometimes, have a button that can describe its value in words and be pressed, and have text in a button. | Only this one can be selected and appear elsewhere on the page. Only AcmeButton has a progress bar that can be hidden, has a button that can be disabled, and has text that can show content. |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, have a button that can be pressed, and have text in a button. | Only this one can be selected, and has a button that can describe its value in words. |
| [SparkUIRadioButton](spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both are buttons. Both can describe its value in words, have a button that can be pressed, and have text in a button. | Only this one can be selected, appear elsewhere on the page and appear only sometimes. Only SparkUIRadioButton has text that can be hidden. |
| [SparkUIRatingInput](spark-sparkuiratinginput.md) | Spark | UIKit | 77.7 | Both are buttons. Both can appear only sometimes, and have a button that can describe its value in words and be pressed. | Only this one can be selected and appear elsewhere on the page, and has text in a button. Only SparkUIRatingInput has a button that can hold a value, and has an image that can show an image or media. |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can be selected, and has a button that can describe its value in words. Only TabItemViewDeprecated can carry a label. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can be selected, and has a button that can describe its value in words. Only TabSingleItemDeprecated can carry a label. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can describe its value in words, have a button that can be pressed, and have text in a button. | Only this one can be selected, appear elsewhere on the page and appear only sometimes. Only SparkUICheckbox has an image that can show an image or media, and has text that can be hidden. |
