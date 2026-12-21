---
name: SparkProgressBarIndeterminate
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressBar/Sources/Core/Indeterminate/View/SwiftUI/SparkProgressBarIndeterminate.swift
framework: SwiftUI
written or installed: written
owner: none
score: 92.27
findings:
  - composed content
  - edge case coverage
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkProgressBarIndeterminate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkProgressBarIndeterminate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkProgressBarIndeterminate"]{1.0000, 1.0000, 0.7857, 0.8000, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkProgressBarIndeterminate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkProgressBarIndeterminate: [0.93, 0.50] radius: 8, color: #1a7f37
    AcmeButton: [0.18, 0.36]
    NavProgressBar: [0.18, 0.03]
    NzTreeIndent: [0.18, 0.15]
    SegmentedGaugeSegmentUIView: [0.18, 0.34]
    SparkIcon: [0.18, 0.37]
    SparkSpinner: [0.18, 0.41]
    SparkUIProgressBar: [0.18, 0.44]
    Wave: [0.18, 0.14]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both have a progress bar that can be hidden. | Only AcmeButton has a button that can describe its value in words, be disabled and be pressed. Not found in this one: what it is for and what it is made of. |
| [NavProgressBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) | ng-zorro-antd | Angular | 57.4 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [NzTreeIndent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreeindent.md) | ng-zorro-antd | Angular | 71.1 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) | Spark | UIKit | 82.9 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [SparkIcon](sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [SparkSpinner](sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [SparkUIProgressBar](spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
| [Wave](../rhodist-pilot-naive-ui/naive-ui-wave.md) | naive-ui | Vue | 70.8 | Both can be hidden. | Only this one has a progress bar that can be hidden. Not found in either: what it is for and what it is made of. |
