---
name: SparkButtonImage
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/SwiftUI/SparkButtonImage.swift
framework: SwiftUI
written or installed: written
owner: none
score: 85.21
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - input naming
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkButtonImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkButtonImage
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["SparkButtonImage"]{1.0000, 0.8000, 0.7857, 0.5400, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: image (slot). _Effort: large._

## Similarity

```mermaid
quadrantChart
    title SparkButtonImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkButtonImage: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIImageView: [0.40, 0.40]
    IconUIView: [0.40, 0.24]
    RatingStarUIView: [0.40, 0.49]
    SparkUIIcon: [0.40, 0.50]
    UIControlStateImageView: [0.40, 0.37]
    RatingStarsUIStackView: [0.34, 0.30]
    Image: [0.33, 0.37]
    AvatarImage: [0.28, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both can show an image or media. | Not found in this one: what it is for. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both can show an image or media. | Not found in this one: what it is for. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both can show an image or media. | Not found in this one: what it is for. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both can show an image or media. | Not found in this one: what it is for. Not found in SparkUIIcon: what it is for and what it is made of. |
| [UIControlStateImageView](spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both can show an image or media. | Not found in this one: what it is for. Not found in UIControlStateImageView: what it is for and what it is made of. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can show an image or media. | Only RatingStarsUIStackView can appear only sometimes. Not found in this one: what it is for. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both can show an image or media. | Not found in this one: what it is for. |
| [AvatarImage](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both can show an image or media. | Only AvatarImage can appear only sometimes. Not found in this one: what it is for. |
