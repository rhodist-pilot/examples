---
name: Text
repository: compose/material3
source: commonMain/androidx/compose/material3/Text.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 76.52
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - locale aware formatting
  - no dead code
  - simple functions
  - small files
  - tree shakability
very similar components:
  - ClickableText
  - SparkText
  - Text · spark-core
  - TextFieldText
  - TextLink
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Text

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Text
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Text"]{1.0000, 0.6893, 0.5714, 0.5477, 0.4333, 1.0000, 0.7500, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Code Quality

- **Deferred work.** Resolve or file issues for the 6 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 47. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2905 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Text
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Text · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.82, 0.66]
    SparkText: [0.82, 0.31]
    Text · spark-core: [0.82, 0.31]
    TextFieldText: [0.82, 0.67]
    TextLink: [0.82, 0.57]
    PreviewFileTexts: [0.67, 0.60]
    AvatarLetterState: [0.55, 0.53]
    DropShadowItemView: [0.55, 0.40]
```

The most similar is ClickableText. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [SparkText](../rhodist-pilot-spark-android/spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [Text · spark-core](../rhodist-pilot-spark-android/spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextFieldText](../rhodist-pilot-spark-android/spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [TextLink](../rhodist-pilot-spark-android/spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | — |
| [PreviewFileTexts](../rhodist-pilot-spark-android/spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows and show content. | Not found in PreviewFileTexts: what it is for. |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in AvatarLetterState: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in DropShadowItemView: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
