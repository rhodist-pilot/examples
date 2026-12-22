---
name: Text
repository: rhodist-pilot/spark-android
source: spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 64.92
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - locale aware formatting
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components:
  - ClickableText
  - SparkText
  - Text · material3
  - TextFieldText
  - TextLink
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Text

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Text
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Text"]{1.0000, 0.7190, 0.3571, 0.0000, 0.3334, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SparkText"] --> c["Text"]
```

## Similarity

```mermaid
quadrantChart
    title Text
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Text · spark-core: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.82, 0.85]
    SparkText: [0.82, 0.50]
    Text · material3: [0.82, 0.69]
    TextFieldText: [0.82, 0.86]
    TextLink: [0.82, 0.76]
    PreviewFileTexts: [0.67, 0.79]
    AvatarLetterState: [0.55, 0.72]
    DropShadowItemView: [0.55, 0.59]
```

The most similar is ClickableText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextFieldText](spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextLink](spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
