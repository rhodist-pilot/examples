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
rhodist version: source-253f0ffe9790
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isEnabled / isSelected / isHighlighted / isAnimated. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
