---
name: CheckboxControlUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 70.57
findings:
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - style overrides
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxControlUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxControlUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxControlUIView"]{0.3920, 1.0000, 0.4000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CheckboxControlUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxControlUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkStepper: [0.23, 0.50]
    NavProgressBar: [0.22, 0.28]
    NzTreeIndent: [0.22, 0.51]
    SegmentedGaugeSegmentUIView: [0.22, 0.71]
    SparkIcon: [0.22, 0.73]
    SparkSpinner: [0.22, 0.77]
    SparkUIProgressBar: [0.22, 0.81]
    Wave: [0.22, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkStepper](sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both can be disabled and be hidden. | Only SparkStepper can appear only sometimes, and has a button that can be pressed. Not found in this one: what it is for. |
| [NavProgressBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) | ng-zorro-antd | Angular | 57.4 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in NavProgressBar: what it is for and what it is made of. |
| [NzTreeIndent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreeindent.md) | ng-zorro-antd | Angular | 71.1 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in NzTreeIndent: what it is for and what it is made of. |
| [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) | Spark | UIKit | 82.9 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in SegmentedGaugeSegmentUIView: what it is for and what it is made of. |
| [SparkIcon](sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in SparkIcon: what it is for and what it is made of. |
| [SparkSpinner](sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in SparkSpinner: what it is for and what it is made of. |
| [SparkUIProgressBar](spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in SparkUIProgressBar: what it is for and what it is made of. |
| [Wave](../rhodist-pilot-naive-ui/naive-ui-wave.md) | naive-ui | Vue | 70.8 | Both can be hidden. | Only this one can be disabled. Not found in this one: what it is for. Not found in Wave: what it is for and what it is made of. |
