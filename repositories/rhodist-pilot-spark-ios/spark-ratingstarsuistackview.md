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
rhodist version: source-42e1f44fabbe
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

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Code Quality

- **Dead code.** Remove the piece of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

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
