---
name: PreviewFileTexts
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 82.3
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - simple functions
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PreviewFileTexts

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PreviewFileTexts
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["PreviewFileTexts"]{1.0000, 1.0000, 0.3750, 0.8600, 0.0000, 0.9625, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: file, modifier. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["EmphasizeDim1"] --> c["PreviewFileTexts"]
  c --> u0["PreviewFile"]
```

**Components built on PreviewFileTexts**

- [PreviewFile](spark-previewfile.md)

## Similarity

```mermaid
quadrantChart
    title PreviewFileTexts
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PreviewFileTexts: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.67, 0.56]
    SparkText: [0.67, 0.21]
    Text · material3: [0.67, 0.40]
    Text · spark-core: [0.67, 0.21]
    TextFieldText: [0.67, 0.57]
    TextLink: [0.67, 0.47]
    AvatarLetterState: [0.55, 0.43]
    DropShadowItemView: [0.55, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [Text · spark-core](spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [TextFieldText](spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [TextLink](spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both have text that can set how many lines it shows and show content. | Not found in this one: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in either: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
