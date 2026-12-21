---
name: TagView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.29
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TagView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TagView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TagView"]{1.0000, 1.0000, 0.5714, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TagView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TagView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAvatarUser: [0.46, 0.52]
    DropShadowView: [0.43, 0.47]
    ElevationView: [0.42, 0.54]
    AvatarLetterState: [0.39, 0.46]
    DropShadowItemView: [0.39, 0.34]
    SparkSegmentedControlItemRenderer: [0.34, 0.61]
    SparkTabItemRenderer: [0.34, 0.68]
    SparkCircularMeter: [0.34, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both can set how many lines it shows and appear only sometimes, and have text. | Only SparkAvatarUser can show content. Not found in either: what it is for. |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can set how many lines it shows and appear only sometimes, and have text. | Only DropShadowView has a list in a region. Not found in this one: what it is for. |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can set how many lines it shows and appear only sometimes, and have text. | Only ElevationView has a region in a list and a list in a region. Not found in this one: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both can set how many lines it shows, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DropShadowItemView](sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both can set how many lines it shows, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) | SparkComponentSegmentedControl | SwiftUI | 86.9 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) | SparkComponentTab | SwiftUI | 91.0 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) | SparkComponentCircularMeter | SwiftUI | 83.4 | Both can set how many lines it shows and appear only sometimes. | Only SparkCircularMeter can show content. Not found in either: what it is for. |
