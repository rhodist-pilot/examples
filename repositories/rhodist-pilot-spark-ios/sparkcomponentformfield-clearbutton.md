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
rhodist version: source-42e1f44fabbe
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

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: action, icon, title. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event), icon (slot). _Effort: large._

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
