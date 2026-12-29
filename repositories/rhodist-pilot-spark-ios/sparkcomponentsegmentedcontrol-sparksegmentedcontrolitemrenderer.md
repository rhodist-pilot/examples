---
name: SparkSegmentedControlItemRenderer
repository: rhodist-pilot/spark-ios
source: Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemRenderer.swift
framework: SwiftUI
written or installed: written
owner: none
score: 86.94
findings:
  - component description
  - composed content
  - edge case coverage
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkSegmentedControlItemRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSegmentedControlItemRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SparkSegmentedControlItemRenderer"]{1.0000, 1.0000, 0.4000, 0.8400, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkSegmentedControlItemRenderer"] --> u0["SparkSegmentedControlItem"]
```

**Components built on SparkSegmentedControlItemRenderer**

- [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md)

## Similarity

```mermaid
quadrantChart
    title SparkSegmentedControlItemRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSegmentedControlItemRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    DropShadowView: [0.40, 0.36]
    ElevationView: [0.40, 0.43]
    SparkAvatarUser: [0.39, 0.41]
    SparkTabItemRenderer: [0.34, 0.57]
    TagView: [0.34, 0.39]
    SparkCircularMeter: [0.34, 0.44]
    AvatarLetterState: [0.32, 0.35]
    DropShadowItemView: [0.32, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can set how many lines it shows and appear only sometimes. | Only DropShadowView has a list in a region and text in a list. Not found in this one: what it is for. |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can set how many lines it shows and appear only sometimes. | Only ElevationView has a region in a list, a list in a region and text in a list. Not found in this one: what it is for. |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both can set how many lines it shows and appear only sometimes. | Only SparkAvatarUser can show content. Not found in either: what it is for. |
| [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) | SparkComponentTab | SwiftUI | 91.0 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [TagView](sparkcomponenttag-tagview.md) | SparkComponentTag | SwiftUI | 80.3 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) | SparkComponentCircularMeter | SwiftUI | 83.4 | Both can set how many lines it shows and appear only sometimes. | Only SparkCircularMeter can show content. Not found in either: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both can set how many lines it shows. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DropShadowItemView](sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both can set how many lines it shows. | Only this one can appear only sometimes. Not found in either: what it is for. |
