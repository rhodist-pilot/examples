---
name: RatingStarsUIStackView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Common/View/UIKit/RatingStarsUIStackView.swift
framework: UIKit
written or installed: written
owner: none
score: 73.17
findings:
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - no dead code
  - style overrides
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RatingStarsUIStackView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingStarsUIStackView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RatingStarsUIStackView"]{0.4473, 1.0000, 0.4000, 0.9200, 1.0000, 0.9667, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RatingStarUIView"] --> c["RatingStarsUIStackView"]
  c --> u0["SparkUIRatingDisplay"]
  c --> u1["SparkUIRatingInput"]
```

**Components built on RatingStarsUIStackView**

- [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md)
- [SparkUIRatingInput](spark-sparkuiratinginput.md)

## Similarity

```mermaid
quadrantChart
    title RatingStarsUIStackView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingStarsUIStackView: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarImage · bits-ui: [0.63, 0.38]
    AvatarImage · radix-ui/react-avatar: [0.63, 0.61]
    RatingStarView: [0.63, 0.56]
    ButtonUIImageView: [0.54, 0.60]
    IconUIView: [0.54, 0.44]
    Image: [0.54, 0.57]
    RatingStarUIView: [0.54, 0.69]
    SparkUIIcon: [0.54, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both can appear only sometimes, and have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both can appear only sometimes, and have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [RatingStarView](sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both can appear only sometimes, and have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both have an image that can show an image or media. | Only this one can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
