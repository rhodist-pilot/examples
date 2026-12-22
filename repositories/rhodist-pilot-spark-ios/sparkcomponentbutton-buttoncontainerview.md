---
name: ButtonContainerView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Internal/ButtonContainerView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.2
findings:
  - accessibility tests
  - button name
  - component description
  - composed content
  - edge case coverage
  - interaction tests
  - usage examples
very similar components:
  - ChipOutlined
  - ChipTinted
  - IconButtonView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ButtonContainerView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonContainerView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["ButtonContainerView"]{0.7895, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["ButtonContainerView"] --> u0["ButtonView"]
  c --> u1["IconButtonView"]
```

**Components built on ButtonContainerView**

- [ButtonView](sparkcomponentbutton-buttonview.md)
- [IconButtonView](sparkcomponentbutton-iconbuttonview.md)

## Similarity

```mermaid
quadrantChart
    title ButtonContainerView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonContainerView: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipOutlined: [0.82, 0.58]
    ChipTinted: [0.82, 0.58]
    IconButtonView: [0.75, 0.30]
    ButtonView: [0.72, 0.26]
    SparkStepper: [0.67, 0.32]
    ChipDashed: [0.66, 0.65]
    FilledIconButton: [0.66, 0.61]
    IconButton: [0.66, 0.61]
```

The most similar is ChipOutlined. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | — |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | — |
| [IconButtonView](sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both have a button that can be disabled and be pressed. | Only IconButtonView can appear only sometimes, and has room for content. |
| [ButtonView](sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both have a button that can be disabled and be pressed. | Only ButtonView can appear only sometimes, and has text and room for content. |
| [SparkStepper](sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both are buttons. Both have a button that can be disabled and be pressed. | Only SparkStepper can be hidden and appear only sometimes, and has room for content. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and be pressed. | Only ChipDashed has a button that can show content, and has room for content in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only FilledIconButton has a button that can show content, and has room for content in a button. |
| [IconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only IconButton has a button that can show content, and has room for content in a button. |
