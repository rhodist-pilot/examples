---
name: SparkAvatarUser
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.41
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkAvatarUser

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkAvatarUser
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkAvatarUser"]{1.0000, 0.8055, 0.3750, 0.8600, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: username, modifier, transform, size, contentScale, fillParentSize, model, addon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: addon (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AvatarLetterState"] --> c["SparkAvatarUser"]
  p1["SparkAvatar"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkAvatarUser
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkAvatarUser: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarLetterState: [0.57, 0.44]
    DropShadowItemView: [0.57, 0.32]
    DropShadowView: [0.55, 0.46]
    ElevationView: [0.55, 0.52]
    ClickableText: [0.50, 0.58]
    PreviewFileTexts: [0.50, 0.51]
    SparkText: [0.50, 0.23]
    Text: [0.50, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one can appear only sometimes and show content, and has room for content. Not found in either: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one can appear only sometimes and show content, and has room for content. Not found in either: what it is for. |
| [DropShadowView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes, and have text that can set how many lines it shows. | Only this one can show content, and has text and room for content. Only DropShadowView has a list in a region, text in a list and a region. Not found in this one: what it is for. |
| [ElevationView](../rhodist-pilot-spark-ios/sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can appear only sometimes, and have text that can set how many lines it shows. | Only this one can show content, and has text and room for content. Only ElevationView has a region in a list, a list in a region and text in a list. Not found in this one: what it is for. |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both can show content, and have text that can set how many lines it shows. | Only this one can appear only sometimes, and has room for content. Only ClickableText has text that can show content. Not found in this one: what it is for. |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both can show content, and have text that can set how many lines it shows. | Only this one can appear only sometimes, and has room for content. Only PreviewFileTexts has text that can show content. Not found in either: what it is for. |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both can show content, and have text that can set how many lines it shows. | Only this one can appear only sometimes, and has room for content. Only SparkText has text that can show content. Not found in this one: what it is for. |
| [Text](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both can show content, and have text that can set how many lines it shows. | Only this one can appear only sometimes, and has room for content. Only Text has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
