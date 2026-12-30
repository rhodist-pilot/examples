---
name: SparkText
repository: rhodist-pilot/spark-android
source: spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 65.08
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - locale aware formatting
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components:
  - ClickableText
  - Text · material3
  - Text · spark-core
  - TextFieldText
  - TextLink
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkText"]{1.0000, 0.7190, 0.0714, 0.0000, 0.3334, 1.0000, 1.0000, 0.7500, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, modifier, color, fontSize, fontStyle, fontWeight, fontFamily, letterSpacing, textDecoration, textAlign, lineHeight, overflow, softWrap, maxLines, minLines, onTextLayout, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkText"] --> u0["Text"]
  c --> u1["TextLink"]
```

**Components built on SparkText**

- [Text](spark-core-text.md)
- [TextLink](spark-textlink.md)

## Similarity

```mermaid
quadrantChart
    title SparkText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkText: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.82, 0.85]
    Text · material3: [0.82, 0.69]
    Text · spark-core: [0.82, 0.50]
    TextFieldText: [0.82, 0.86]
    TextLink: [0.82, 0.76]
    PreviewFileTexts: [0.67, 0.79]
    AvatarLetterState: [0.55, 0.72]
    DropShadowItemView: [0.55, 0.62]
```

The most similar is ClickableText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · spark-core](spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextFieldText](spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextLink](spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 72.2 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
