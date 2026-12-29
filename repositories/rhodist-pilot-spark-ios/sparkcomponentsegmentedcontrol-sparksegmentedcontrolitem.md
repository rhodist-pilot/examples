---
name: SparkSegmentedControlItem
repository: rhodist-pilot/spark-ios
source: Modules/Components/SegmentedControl/Sources/Core/View/Public/SparkSegmentedControlItem.swift
framework: SwiftUI
written or installed: written
owner: none
score: 85.72
findings:
  - edge case coverage
  - input defaults
  - input naming
  - null tolerance
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkSegmentedControlItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSegmentedControlItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkSegmentedControlItem"]{1.0000, 0.6667, 0.7857, 0.8400, 1.0000, 1.0000, 1.0000, 0.3333, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), label (slot). Rename them to match. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkSegmentedControlItemAccessibilityRenderer"] --> c["SparkSegmentedControlItem"]
  p1["SparkSegmentedControlItemRenderer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkSegmentedControlItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSegmentedControlItem: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTabItem: [0.39, 0.50]
    SparkTag: [0.39, 0.43]
    DropShadowView: [0.31, 0.38]
    ElevationView: [0.31, 0.45]
    SparkAvatarUser: [0.31, 0.43]
    SparkSegmentedControlItemRenderer: [0.28, 0.52]
    SparkTabItemRenderer: [0.28, 0.59]
    TagView: [0.28, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTabItem](sparkcomponenttab-sparktabitem.md) | SparkComponentTab | SwiftUI | 85.8 | Both can set how many lines it shows, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [SparkTag](sparkcomponenttag-sparktag.md) | SparkComponentTag | SwiftUI | 81.3 | Both can set how many lines it shows, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Only DropShadowView has a list in a region and text in a list. Not found in this one: what it is for. |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Only ElevationView has a region in a list, a list in a region and text in a list. Not found in this one: what it is for. |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Only SparkAvatarUser can show content. Not found in either: what it is for. |
| [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) | SparkComponentSegmentedControl | SwiftUI | 86.9 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Not found in either: what it is for. |
| [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) | SparkComponentTab | SwiftUI | 91.0 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Not found in either: what it is for. |
| [TagView](sparkcomponenttag-tagview.md) | SparkComponentTag | SwiftUI | 80.3 | Both can set how many lines it shows and appear only sometimes. | Only this one can be hidden. Not found in either: what it is for. |
