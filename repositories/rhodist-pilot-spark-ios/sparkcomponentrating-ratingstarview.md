---
name: RatingStarView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Common/View/SwiftUI/RatingStarView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 76.5
findings:
  - component description
  - composed content
  - edge case coverage
  - image name
  - input documentation
  - style overrides
  - usage examples
very similar components:
  - AvatarImage
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RatingStarView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingStarView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["RatingStarView"]{0.0000, 1.0000, 1.0000, 0.2857, 0.9200, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: colors, ratio. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RatingStarView"] --> u0["SparkRatingDisplay"]
  c --> u1["SparkRatingInput"]
```

**Components built on RatingStarView**

- [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md)
- [SparkRatingInput](sparkcomponentrating-sparkratinginput.md)

## Similarity

```mermaid
quadrantChart
    title RatingStarView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingStarView: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarImage · radix-ui/react-avatar: [0.77, 0.55]
    AvatarImage · bits-ui: [0.74, 0.32]
    Image: [0.71, 0.51]
    RatingStarsUIStackView: [0.63, 0.44]
    RatingStar: [0.61, 0.65]
    TrailingIcon: [0.59, 0.45]
    ActiveIcon: [0.56, 0.34]
    AppIcon: [0.56, 0.04]
```

The most similar is AvatarImage · @radix-ui/react-avatar. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | — |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | Only AvatarImage · bits-ui has room for content. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can appear only sometimes, and have an image that can show an image or media. | Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | Only RatingStar has an image that can carry a label. |
| [TrailingIcon](../compose-material3/material3-trailingicon.md) | material3 | Jetpack Compose | 73.6 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only TrailingIcon can appear elsewhere on the page. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only ActiveIcon has an image that can carry a label. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only AppIcon has an image that can carry a label. |
