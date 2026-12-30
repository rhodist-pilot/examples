---
name: SparkTabItemRenderer
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift
framework: SwiftUI
written or installed: written
owner: none
score: 90.95
findings:
  - component description
  - composed content
  - edge case coverage
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkTabItemRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkTabItemRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkTabItemRenderer"]{1.0000, 1.0000, 0.5714, 0.8800, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkTabItemRenderer"] --> u0["SparkTabItem"]
```

**Components built on SparkTabItemRenderer**

- [SparkTabItem](sparkcomponenttab-sparktabitem.md)

## Similarity

```mermaid
quadrantChart
    title SparkTabItemRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkTabItemRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    DropShadowView: [0.40, 0.30]
    ElevationView: [0.40, 0.36]
    SparkAvatarUser: [0.39, 0.34]
    SparkSegmentedControlItemRenderer: [0.34, 0.43]
    TagView: [0.34, 0.32]
    SparkCircularMeter: [0.34, 0.37]
    AvatarLetterState: [0.32, 0.29]
    DropShadowItemView: [0.32, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can set how many lines it shows and appear only sometimes. | Only DropShadowView has a list in a region and text in a list. Not found in this one: what it is for. |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can set how many lines it shows and appear only sometimes. | Only ElevationView has a region in a list, a list in a region and text in a list. Not found in this one: what it is for. |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both can set how many lines it shows and appear only sometimes. | Only SparkAvatarUser can show content. Not found in either: what it is for. |
| [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) | SparkComponentSegmentedControl | SwiftUI | 86.9 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [TagView](sparkcomponenttag-tagview.md) | SparkComponentTag | SwiftUI | 80.3 | Both can set how many lines it shows and appear only sometimes. | Not found in either: what it is for. |
| [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) | SparkComponentCircularMeter | SwiftUI | 83.4 | Both can set how many lines it shows and appear only sometimes. | Only SparkCircularMeter can show content. Not found in either: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both can set how many lines it shows. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DropShadowItemView](sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 72.2 | Both can set how many lines it shows. | Only this one can appear only sometimes. Not found in either: what it is for. |
