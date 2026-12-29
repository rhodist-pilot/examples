---
name: DropShadowItemView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 70.5
findings:
  - border tokens
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input documentation
  - style overrides
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DropShadowItemView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropShadowItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["DropShadowItemView"]{0.3756, 1.0000, 0.2857, 0.9200, 1.0000, 1.0000, 1.0000, 0.1667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: backgroundColor, itemViewModel. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DropShadowItemView"] --> u0["DropShadowView"]
```

**Components built on DropShadowItemView**

- [DropShadowView](sparkdemo-dropshadowview.md)

## Similarity

```mermaid
quadrantChart
    title DropShadowItemView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropShadowItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarLetterState: [0.65, 0.63]
    SparkAvatarUser: [0.57, 0.68]
    ClickableText: [0.55, 0.76]
    PreviewFileTexts: [0.55, 0.70]
    SparkText: [0.55, 0.41]
    Text · material3: [0.55, 0.60]
    Text · spark-core: [0.55, 0.41]
    TextFieldText: [0.55, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarLetterState](../rhodist-pilot-spark-android/spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Not found in either: what it is for. |
| [SparkAvatarUser](../rhodist-pilot-spark-android/spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both have text that can set how many lines it shows. | Only SparkAvatarUser can appear only sometimes and show content, and has room for content. Not found in either: what it is for. |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both have text that can set how many lines it shows. | Only ClickableText has text that can show content. Not found in this one: what it is for. |
| [PreviewFileTexts](../rhodist-pilot-spark-android/spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows. | Only PreviewFileTexts has text that can show content. Not found in either: what it is for. |
| [SparkText](../rhodist-pilot-spark-android/spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both have text that can set how many lines it shows. | Only SparkText has text that can show content. Not found in this one: what it is for. |
| [Text · material3](../compose-material3/material3-text.md) | material3 | Jetpack Compose | 76.5 | Both have text that can set how many lines it shows. | Only Text · material3 has text that can show content. Not found in this one: what it is for. |
| [Text · spark-core](../rhodist-pilot-spark-android/spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both have text that can set how many lines it shows. | Only Text · spark-core has text that can show content. Not found in this one: what it is for. |
| [TextFieldText](../rhodist-pilot-spark-android/spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both have text that can set how many lines it shows. | Only TextFieldText has text that can show content. Not found in this one: what it is for. |
