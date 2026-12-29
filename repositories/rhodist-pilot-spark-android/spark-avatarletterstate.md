---
name: AvatarLetterState
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 78.09
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AvatarLetterState

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarLetterState
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["AvatarLetterState"]{1.0000, 0.7500, 0.3750, 0.8600, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: letter, size. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["AvatarLetterState"]
  c --> u0["SparkAvatarUser"]
```

**Components built on AvatarLetterState**

- [SparkAvatarUser](spark-sparkavataruser.md)

## Similarity

```mermaid
quadrantChart
    title AvatarLetterState
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarLetterState: [0.93, 0.50] radius: 8, color: #1a7f37
    DropShadowItemView: [0.65, 0.37]
    SparkAvatarUser: [0.57, 0.56]
    ClickableText: [0.55, 0.63]
    PreviewFileTexts: [0.55, 0.57]
    SparkText: [0.55, 0.28]
    Text · material3: [0.55, 0.47]
    Text · spark-core: [0.55, 0.28]
    TextFieldText: [0.55, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Not found in either: what it is for. |
| [SparkAvatarUser](spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both have text that can set how many lines it shows. | Only SparkAvatarUser can appear only sometimes and show content, and has room for content. Not found in either: what it is for. |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both have text that can set how many lines it shows. | Only ClickableText has text that can show content. Not found in this one: what it is for. |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows. | Only PreviewFileTexts has text that can show content. Not found in either: what it is for. |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both have text that can set how many lines it shows. | Only SparkText has text that can show content. Not found in this one: what it is for. |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both have text that can set how many lines it shows. | Only Text · material3 has text that can show content. Not found in this one: what it is for. |
| [Text · spark-core](spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both have text that can set how many lines it shows. | Only Text · spark-core has text that can show content. Not found in this one: what it is for. |
| [TextFieldText](spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both have text that can set how many lines it shows. | Only TextFieldText has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
