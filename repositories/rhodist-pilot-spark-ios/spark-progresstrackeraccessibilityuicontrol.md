---
name: ProgressTrackerAccessibilityUIControl
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift
framework: UIKit
written or installed: written
owner: none
score: 75.39
findings:
  - accessibility tests
  - button name
  - component description
  - edge case coverage
  - interaction tests
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ProgressTrackerAccessibilityUIControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerAccessibilityUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ProgressTrackerAccessibilityUIControl"]{0.7500, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerAccessibilityUIControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerAccessibilityUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonMainUIView: [0.74, 0.61]
    NzTextCopy: [0.74, 0.40]
    SparkUICard: [0.74, 0.55]
    TouchOutsideStopPropagationTest: [0.74, 0.47]
    CollapsibleReplacementTest: [0.73, 0.41]
    ExtendedFloatingActionButton: [0.69, 0.64]
    CheckboxUIView: [0.69, 0.53]
    ClearButton: [0.69, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonMainUIView](spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | — |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | — |
| [SparkUICard](spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | — |
| [TouchOutsideStopPropagationTest](../rhodist-pilot-bits-ui/tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both are buttons. Both have a button that can be pressed. | — |
| [CollapsibleReplacementTest](../rhodist-pilot-bits-ui/tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both are buttons. Both have a button that can be pressed. | Only CollapsibleReplacementTest can show content. |
| [ExtendedFloatingActionButton](../compose-material3/material3-extendedfloatingactionbutton.md) | material3 | Jetpack Compose | 83.6 | Both are buttons. Both have a button that can be pressed. | Only ExtendedFloatingActionButton can show content, and has room for content in a button. |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed. | Only CheckboxUIView has text in a button. |
| [ClearButton](sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed. | Only ClearButton has text in a button. |
