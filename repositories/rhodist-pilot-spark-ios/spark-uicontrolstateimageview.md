---
name: UIControlStateImageView
repository: rhodist-pilot/spark-ios
source: Modules/Common/Sources/Core/Control/UIView/UIControlStateImageView.swift
framework: UIKit
written or installed: written
owner: none
score: 77.44
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# UIControlStateImageView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UIControlStateImageView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["UIControlStateImageView"]{1.0000, 0.8667, 0.5952, 0.5800, 1.0000, 1.0000, 1.0000, 0.0000, 0.3333, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isImage, imageChanged. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title UIControlStateImageView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UIControlStateImageView: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIImageView: [0.61, 0.52]
    IconUIView: [0.61, 0.37]
    Image: [0.61, 0.50]
    RatingStarUIView: [0.61, 0.62]
    SparkUIIcon: [0.61, 0.63]
    AvatarImage · bits-ui: [0.54, 0.30]
    AvatarImage · radix-ui/react-avatar: [0.54, 0.54]
    RatingStarsUIStackView: [0.54, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both have an image that can show an image or media. | Only AvatarImage · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both have an image that can show an image or media. | Only AvatarImage · @radix-ui/react-avatar can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both have an image that can show an image or media. | Only RatingStarsUIStackView can appear only sometimes. Not found in either: what it is for and what it is made of. |
