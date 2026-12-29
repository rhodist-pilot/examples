---
name: AdaptativeStackIllustrationView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Components/AdaptativeStack/Illustration/AdaptativeStackIllustrationView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.95
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - pluralization
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AdaptativeStackIllustrationView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AdaptativeStackIllustrationView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AdaptativeStackIllustrationView"]{1.0000, 1.0000, 0.5833, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title AdaptativeStackIllustrationView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AdaptativeStackIllustrationView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkDotsIndicator: [0.49, 0.45]
    SparkFileUploadPreviewGroup: [0.49, 0.52]
    LayoutView: [0.46, 0.53]
    ProgressTrackerHorizontalView: [0.46, 0.35]
    Paragraph: [0.46, 0.35]
    BorderView: [0.44, 0.46]
    ColorSectionView: [0.44, 0.28]
    ProgressTrackerVerticalView: [0.34, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both are lists. Both can appear only sometimes, and have a list. | — |
| [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both are lists. Both can appear only sometimes, and have a list. | — |
| [LayoutView](sparkdemo-layoutview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, and have a list. | Only LayoutView has text in a list. |
| [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md) | SparkComponentProgressTracker | SwiftUI | 71.7 | Both are lists. Both can appear only sometimes, and have a list. | Only ProgressTrackerHorizontalView has text in a list. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both can appear only sometimes, and have a list. | Only Paragraph has a list item in a list. |
| [BorderView](sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both are lists. Both can appear only sometimes, and have a list. | Only BorderView has a region in a list, a list in a region and text in a list. |
| [ColorSectionView](sparkdemo-colorsectionview.md) | SparkDemo | SwiftUI | 67.6 | Both are lists. Both can appear only sometimes, and have a list. | Only ColorSectionView has a region in a list, a list in a region and text in a list. |
| [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can appear only sometimes, and have a list. | Only ProgressTrackerVerticalView can be disabled, and has text. |
