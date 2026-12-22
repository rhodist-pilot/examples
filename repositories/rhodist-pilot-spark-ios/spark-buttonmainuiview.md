---
name: ButtonMainUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 81.74
findings:
  - accessibility tests
  - boolean input hygiene
  - edge case coverage
  - input defaults
  - interaction tests
  - null tolerance
  - simple functions
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ButtonMainUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonMainUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ButtonMainUIView"]{1.0000, 1.0000, 0.7500, 0.7857, 0.4154, 1.0000, 0.9875, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isEnabled / isSelected / isHighlighted / isAnimated. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ButtonMainUIView"] --> u0["ButtonUIView"]
```

**Components built on ButtonMainUIView**

- [ButtonUIView](spark-buttonuiview.md)

## Similarity

```mermaid
quadrantChart
    title ButtonMainUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonMainUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTextCopy: [0.74, 0.30]
    ProgressTrackerAccessibilityUIControl: [0.74, 0.39]
    SparkUICard: [0.74, 0.45]
    TouchOutsideStopPropagationTest: [0.74, 0.36]
    CollapsibleReplacementTest: [0.73, 0.30]
    ExtendedFloatingActionButton: [0.69, 0.53]
    CheckboxUIView: [0.69, 0.42]
    ClearButton: [0.69, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | — |
| [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | — |
| [SparkUICard](spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | — |
| [TouchOutsideStopPropagationTest](../rhodist-pilot-bits-ui/tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both are buttons. Both have a button that can be pressed. | — |
| [CollapsibleReplacementTest](../rhodist-pilot-bits-ui/tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both are buttons. Both have a button that can be pressed. | Only CollapsibleReplacementTest can show content. |
| [ExtendedFloatingActionButton](../compose-material3/material3-extendedfloatingactionbutton.md) | material3 | Jetpack Compose | 83.6 | Both are buttons. Both have a button that can be pressed. | Only ExtendedFloatingActionButton can show content, and has room for content in a button. |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed. | Only CheckboxUIView has text in a button. |
| [ClearButton](sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed. | Only ClearButton has text in a button. |
