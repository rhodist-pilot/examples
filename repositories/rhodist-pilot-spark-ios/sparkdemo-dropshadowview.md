---
name: DropShadowView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 78.77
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

# DropShadowView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropShadowView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropShadowView"]{1.0000, 1.0000, 0.4000, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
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
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropShadowItemView"] --> c["DropShadowView"]
  c --> u0["ElevationView"]
```

**Components built on DropShadowView**

- [ElevationView](sparkdemo-elevationview.md)

## Similarity

```mermaid
quadrantChart
    title DropShadowView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropShadowView: [0.93, 0.50] radius: 8, color: #1a7f37
    ElevationView: [0.63, 0.57]
    SparkAvatarUser: [0.55, 0.54]
    AvatarLetterState: [0.50, 0.49]
    DropShadowItemView: [0.50, 0.36]
    TagView: [0.43, 0.53]
    ClickableText: [0.42, 0.62]
    PreviewFileTexts: [0.42, 0.56]
    SparkText: [0.42, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can appear only sometimes, have text that can set how many lines it shows, and have a list in a region and text in a list. | This one is a region and ElevationView is a list. Only ElevationView has a region in a list. |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both can appear only sometimes, and have text that can set how many lines it shows. | Only this one has a list in a region, text in a list and a region. Only SparkAvatarUser can show content, and has text and room for content. Not found in SparkAvatarUser: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one can appear only sometimes, and has a list in a region and text in a list. Only AvatarLetterState has text. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one can appear only sometimes, and has a list in a region and text in a list. Only DropShadowItemView has text. Not found in DropShadowItemView: what it is for. |
| [TagView](sparkcomponenttag-tagview.md) | SparkComponentTag | SwiftUI | 80.3 | Both can set how many lines it shows and appear only sometimes, and have text. | Only this one has a list in a region. Not found in TagView: what it is for. |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both have text that can set how many lines it shows. | This one is a region and ClickableText is text. Only this one can appear only sometimes, and has a list in a region and text in a list. Only ClickableText has text that can show content. |
| [PreviewFileTexts](../rhodist-pilot-spark-android/spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows. | Only this one can appear only sometimes, and has a list in a region and text in a list. Only PreviewFileTexts has text that can show content. Not found in PreviewFileTexts: what it is for. |
| [SparkText](../rhodist-pilot-spark-android/spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both have text that can set how many lines it shows. | This one is a region and SparkText is text. Only this one can appear only sometimes, and has a list in a region and text in a list. Only SparkText has text that can show content. |
