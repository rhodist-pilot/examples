---
name: ClearButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/FormField/Sources/Core/View/SwiftUI/ClearButton.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.69
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - input documentation
  - input naming
  - interaction tests
  - text overflow handling
  - translatable text
  - usage examples
very similar components:
  - CheckboxUIView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ClearButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ClearButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ClearButton"]{1.0000, 1.0000, 0.8000, 0.2857, 0.3846, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: action, icon, title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), icon (slot). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ClearButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxUIView: [0.76, 0.49]
    ButtonSlottable · repo/ssr-testing: [0.72, 0.19]
    ButtonSlottable · repo/ssr-testing: [0.72, 0.19]
    ButtonMainUIView: [0.69, 0.57]
    NzTextCopy: [0.69, 0.37]
    ProgressTrackerAccessibilityUIControl: [0.69, 0.46]
    SparkUICard: [0.69, 0.52]
    TouchOutsideStopPropagationTest: [0.69, 0.43]
```

The most similar is CheckboxUIView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed, and have text in a button. | — |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. |
| [ButtonMainUIView](spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one has text in a button. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one has text in a button. |
| [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | Only this one has text in a button. |
| [SparkUICard](spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | Only this one has text in a button. |
| [TouchOutsideStopPropagationTest](../rhodist-pilot-bits-ui/tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both are buttons. Both have a button that can be pressed. | Only this one has text in a button. |
