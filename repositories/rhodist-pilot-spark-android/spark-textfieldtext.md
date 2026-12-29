---
name: TextFieldText
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 86.53
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - ClickableText
  - SparkText
  - Text · material3
  - Text · spark-core
  - TextLink
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TextFieldText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextFieldText"]{1.0000, 1.0000, 0.5000, 0.8600, 0.3334, 0.9645, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, modifier. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 428 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TextFieldText"] --> u0["TextFieldWithPrefixSuffixButton"]
```

**Components built on TextFieldText**

- [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldText: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.82, 0.49]
    SparkText: [0.82, 0.14]
    Text · material3: [0.82, 0.33]
    Text · spark-core: [0.82, 0.14]
    TextLink: [0.82, 0.40]
    PreviewFileTexts: [0.67, 0.43]
    AvatarLetterState: [0.55, 0.36]
    DropShadowItemView: [0.55, 0.23]
```

The most similar is ClickableText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · spark-core](spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextLink](spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
