---
name: TextLink
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.66
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ClickableText
  - SparkText
  - Text · material3
  - Text · spark-core
  - TextFieldText
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextLink"]{1.0000, 1.0000, 0.6786, 0.5000, 0.8923, 0.3334, 1.0000, 1.0000, 0.0000, 0.7500, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: color, fontSize, fontStyle, fontWeight, fontFamily, letterSpacing, textDecoration, textAlign, lineHeight, inlineContent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkText"] --> c["TextLink"]
```

## Similarity

```mermaid
quadrantChart
    title TextLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.82, 0.59]
    SparkText: [0.82, 0.24]
    Text · material3: [0.82, 0.43]
    Text · spark-core: [0.82, 0.24]
    TextFieldText: [0.82, 0.60]
    PreviewFileTexts: [0.67, 0.53]
    AvatarLetterState: [0.55, 0.46]
    DropShadowItemView: [0.55, 0.36]
```

The most similar is ClickableText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · spark-core](spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextFieldText](spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 72.2 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
