---
name: ClickableText
repository: compose/foundation
source: commonMain/androidx/compose/foundation/text/ClickableText.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.92
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - locale aware formatting
  - tree shakability
very similar components:
  - SparkText
  - Text · material3
  - Text · spark-core
  - TextFieldText
  - TextLink
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ClickableText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ClickableText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Composition & Integration"], a8["Security"]
  curve c["ClickableText"]{1.0000, 0.9286, 0.5714, 0.6191, 1.0000, 1.0000, 0.7500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ClickableText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ClickableText: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkText: [0.82, 0.15]
    Text · material3: [0.82, 0.34]
    Text · spark-core: [0.82, 0.15]
    TextFieldText: [0.82, 0.51]
    TextLink: [0.82, 0.41]
    PreviewFileTexts: [0.67, 0.44]
    AvatarLetterState: [0.55, 0.37]
    DropShadowItemView: [0.55, 0.24]
```

The most similar is SparkText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkText](../rhodist-pilot-spark-android/spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · spark-core](../rhodist-pilot-spark-android/spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextFieldText](../rhodist-pilot-spark-android/spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextLink](../rhodist-pilot-spark-android/spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](../rhodist-pilot-spark-android/spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
