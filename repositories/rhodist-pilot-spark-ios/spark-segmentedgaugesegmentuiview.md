---
name: SegmentedGaugeSegmentUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/Subview/SegmentedGaugeSegmentUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 82.88
findings:
  - component description
  - edge case coverage
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SegmentedGaugeSegmentUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedGaugeSegmentUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SegmentedGaugeSegmentUIView"]{1.0000, 1.0000, 0.4000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SegmentedGaugeSegmentMarkerUIView"] --> c["SegmentedGaugeSegmentUIView"]
```

## Similarity

```mermaid
quadrantChart
    title SegmentedGaugeSegmentUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedGaugeSegmentUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    NavProgressBar: [0.45, 0.08]
    NzTreeIndent: [0.45, 0.30]
    SparkIcon: [0.45, 0.53]
    SparkSpinner: [0.45, 0.56]
    SparkUIProgressBar: [0.45, 0.60]
    Wave: [0.45, 0.30]
    AlertDialog.Overlay: [0.44, 0.36]
    Avatar.Placeholder: [0.44, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavProgressBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) | ng-zorro-antd | Angular | 57.4 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [NzTreeIndent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreeindent.md) | ng-zorro-antd | Angular | 71.1 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkIcon](sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkSpinner](sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkUIProgressBar](spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [Wave](../rhodist-pilot-naive-ui/naive-ui-wave.md) | naive-ui | Vue | 70.8 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden. | Only AlertDialog.Overlay can show content. Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden. | Only Avatar.Placeholder can show content. Not found in either: what it is for and what it is made of. |
