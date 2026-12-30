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
rhodist version: source-253f0ffe9790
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, width, rows. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    NzTimeline: [0.37, 0.48]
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
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 70.5 | Both are lists. Both can appear only sometimes, and have a list item in a list and a list. | Only NzTimeline has a list that can show content, and has room for content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
