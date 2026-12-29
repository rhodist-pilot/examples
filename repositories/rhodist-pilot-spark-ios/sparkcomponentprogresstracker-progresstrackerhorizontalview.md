---
name: ProgressTrackerHorizontalView
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerHorizontalView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 71.66
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - input documentation
  - no dead code
  - pluralization
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressTrackerHorizontalView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerHorizontalView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ProgressTrackerHorizontalView"]{1.0000, 1.0000, 0.2857, 0.5400, 1.0000, 0.9667, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: currentPageIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ProgressTrackerIndicatorView"] --> c["ProgressTrackerHorizontalView"]
  c --> u0["ProgressTrackerView"]
```

**Components built on ProgressTrackerHorizontalView**

- [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerHorizontalView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerHorizontalView: [0.93, 0.50] radius: 8, color: #1a7f37
    LayoutView: [0.55, 0.68]
    BorderView: [0.48, 0.62]
    SparkDotsIndicator: [0.48, 0.60]
    SparkFileUploadPreviewGroup: [0.48, 0.67]
    ColorSectionView: [0.47, 0.43]
    AdaptativeStackIllustrationView: [0.46, 0.65]
    Paragraph: [0.45, 0.50]
    TagList: [0.42, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LayoutView](sparkdemo-layoutview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | — |
| [BorderView](sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only BorderView has a region in a list and a list in a region. |
| [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has text in a list. |
| [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has text in a list. |
| [ColorSectionView](sparkdemo-colorsectionview.md) | SparkDemo | SwiftUI | 67.6 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only ColorSectionView has a region in a list, a list in a region and text in a region. |
| [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has text in a list. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has text in a list. Only Paragraph has a list item in a list. |
| [TagList](../rhodist-pilot-known-components/acmetag-taglist.md) | AcmeTag | SwiftUI | 61.7 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only TagList has text that can show content. |
