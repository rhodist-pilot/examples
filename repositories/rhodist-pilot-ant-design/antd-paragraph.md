---
name: Paragraph
repository: rhodist-pilot/ant-design
source: components/skeleton/Paragraph.tsx
framework: React
written or installed: written
owner: none
score: 71.67
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Paragraph

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Paragraph
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Paragraph"]{1.0000, 0.6400, 0.2143, 0.8800, 0.5000, 1.0000, 1.0000, 0.0000, 0.1000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, width, rows. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Paragraph"] --> u0["Skeleton"]
```

**Components built on Paragraph**

- [Skeleton](antd-skeleton.md)

## Similarity

```mermaid
quadrantChart
    title Paragraph
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Paragraph: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkDotsIndicator: [0.48, 0.60]
    SparkFileUploadPreviewGroup: [0.48, 0.67]
    AdaptativeStackIllustrationView: [0.46, 0.65]
    LayoutView: [0.45, 0.68]
    ProgressTrackerHorizontalView: [0.45, 0.50]
    BorderView: [0.44, 0.62]
    ColorSectionView: [0.43, 0.43]
    NzTimeline: [0.37, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkDotsIndicator](../rhodist-pilot-spark-ios/sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. |
| [SparkFileUploadPreviewGroup](../rhodist-pilot-spark-ios/sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. |
| [AdaptativeStackIllustrationView](../rhodist-pilot-spark-ios/sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. |
| [LayoutView](../rhodist-pilot-spark-ios/sparkdemo-layoutview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. Only LayoutView has text in a list. |
| [ProgressTrackerHorizontalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerhorizontalview.md) | SparkComponentProgressTracker | SwiftUI | 71.7 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. Only ProgressTrackerHorizontalView has text in a list. |
| [BorderView](../rhodist-pilot-spark-ios/sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. Only BorderView has a region in a list, a list in a region and text in a list. |
| [ColorSectionView](../rhodist-pilot-spark-ios/sparkdemo-colorsectionview.md) | SparkDemo | SwiftUI | 67.6 | Both are lists. Both can appear only sometimes, and have a list. | Only this one has a list item in a list. Only ColorSectionView has a region in a list, a list in a region and text in a list. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both can appear only sometimes, and have a list item in a list and a list. | Only NzTimeline has a list that can show content, and has room for content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
