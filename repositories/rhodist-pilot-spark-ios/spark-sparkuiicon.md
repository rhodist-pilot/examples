---
name: SparkUIIcon
repository: rhodist-pilot/spark-ios
source: Modules/Components/Icon/Sources/Core/View/SparkUIIcon.swift
framework: UIKit
written or installed: written
owner: none
score: 85.18
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkUIIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIIcon"]{1.0000, 1.0000, 0.7857, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["SparkUIIcon"] --> u0["MicroAnimationContentUIView"]
```

**Components built on SparkUIIcon**

- [MicroAnimationContentUIView](spark-microanimationcontentuiview.md)

## Similarity

```mermaid
quadrantChart
    title SparkUIIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIImageView: [0.61, 0.40]
    IconUIView: [0.61, 0.24]
    Image: [0.61, 0.37]
    RatingStarUIView: [0.61, 0.49]
    UIControlStateImageView: [0.61, 0.37]
    AvatarImage · bits-ui: [0.54, 0.18]
    AvatarImage · radix-ui/react-avatar: [0.54, 0.41]
    RatingStarsUIStackView: [0.54, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [UIControlStateImageView](spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both have an image that can show an image or media. | Only AvatarImage · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both have an image that can show an image or media. | Only AvatarImage · @radix-ui/react-avatar can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both have an image that can show an image or media. | Only RatingStarsUIStackView can appear only sometimes. Not found in either: what it is for and what it is made of. |
