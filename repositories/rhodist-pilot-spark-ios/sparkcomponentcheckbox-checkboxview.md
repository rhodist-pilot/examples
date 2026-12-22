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
rhodist version: source-28849daf2d67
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

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isEnabled, viewModel. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: checkedImage (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
