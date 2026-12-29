---
name: SparkUIRatingDisplay
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift
framework: UIKit
written or installed: written
owner: none
score: 78.77
findings:
  - color tokens
  - edge case coverage
  - few hardcoded values
  - few inputs
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkUIRatingDisplay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIRatingDisplay
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIRatingDisplay"]{0.4473, 0.7662, 0.7653, 0.9200, 1.0000, 0.9833, 1.0000, 1.0000, 0.2308, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: accessibilityLabel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RatingStarsUIStackView"] --> c["SparkUIRatingDisplay"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUIRatingDisplay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingStarsUIStackView: [0.38, 0.41]
    ButtonUIImageView: [0.33, 0.50]
    IconUIView: [0.33, 0.35]
    RatingStarUIView: [0.33, 0.60]
    SparkUIIcon: [0.33, 0.61]
    UIControlStateImageView: [0.33, 0.48]
    AvatarImage · bits-ui: [0.31, 0.28]
    AvatarImage · radix-ui/react-avatar: [0.31, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can appear only sometimes, and have an image that can show an image or media. | Only this one can describe its value in words. Not found in this one: what it is for. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Only this one can describe its value in words and appear only sometimes. Not found in this one: what it is for. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Only this one can describe its value in words and appear only sometimes. Not found in this one: what it is for. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Only this one can describe its value in words and appear only sometimes. Not found in this one: what it is for. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Only this one can describe its value in words and appear only sometimes. Not found in this one: what it is for. Not found in SparkUIIcon: what it is for and what it is made of. |
| [UIControlStateImageView](spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both have an image that can show an image or media. | Only this one can describe its value in words and appear only sometimes. Not found in this one: what it is for. Not found in UIControlStateImageView: what it is for and what it is made of. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both can appear only sometimes, and have an image that can show an image or media. | Only this one can describe its value in words, and has text. Not found in this one: what it is for. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both can appear only sometimes, and have an image that can show an image or media. | Only this one can describe its value in words, and has text. Not found in this one: what it is for. |
