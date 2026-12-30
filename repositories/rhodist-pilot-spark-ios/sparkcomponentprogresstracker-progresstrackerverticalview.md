---
name: ProgressTrackerVerticalView
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerVerticalView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 71.98
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - input documentation
  - pluralization
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ProgressTrackerVerticalView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerVerticalView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ProgressTrackerVerticalView"]{1.0000, 1.0000, 0.2857, 0.5400, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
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

### Impact

```mermaid
flowchart LR
  p0["ProgressTrackerIndicatorView"] --> c["ProgressTrackerVerticalView"]
  c --> u0["ProgressTrackerView"]
```

**Components built on ProgressTrackerVerticalView**

- [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerVerticalView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerVerticalView: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationDefault: [0.45, 0.42]
    LayoutView: [0.37, 0.68]
    ProgressTrackerHorizontalView: [0.37, 0.49]
    AdaptativeStackIllustrationView: [0.34, 0.65]
    Paragraph: [0.34, 0.49]
    SparkDotsIndicator: [0.34, 0.60]
    SparkFileUploadPreviewGroup: [0.34, 0.67]
    TagList: [0.34, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationDefault](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list. | Only this one has text. Only NzPaginationDefault has a list item that can show content. |
| [LayoutView](sparkdemo-layoutview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, and have a list and text. | Only this one can be disabled. |
| [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md) | SparkComponentProgressTracker | SwiftUI | 71.7 | Both are lists. Both can appear only sometimes, and have a list and text. | Only this one can be disabled. |
| [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one can be disabled, and has text. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both can appear only sometimes, and have a list. | Only this one can be disabled, and has text. |
| [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both are lists. Both can appear only sometimes, and have a list. | Only this one can be disabled, and has text. |
| [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one can be disabled, and has text. |
| [TagList](../rhodist-pilot-known-components/acmetag-taglist.md) | AcmeTag | SwiftUI | 61.7 | Both are lists. Both can appear only sometimes, and have a list and text. | Only this one can be disabled. Only TagList has text that can show content. |
