---
name: AvatarImage
repository: rhodist-pilot/primitives
source: packages/react/avatar/src/avatar.tsx
framework: React
written or installed: written
owner: none
score: 79.69
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components:
  - RatingStarView
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AvatarImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarImage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AvatarImage"]{1.0000, 1.0000, 0.8333, 0.0714, 0.8000, 0.7143, 0.9167, 1.0000, 0.6667, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onLoadingStatusChange, \_\_scopeAvatar, src. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Primitive.img"] --> c["AvatarImage"]
```

## Similarity

```mermaid
quadrantChart
    title AvatarImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarImage · radix-ui/react-avatar: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingStarView: [0.77, 0.45]
    AvatarImage · bits-ui: [0.74, 0.27]
    Image: [0.71, 0.46]
    RatingStarsUIStackView: [0.63, 0.39]
    RatingStar: [0.61, 0.59]
    TrailingIcon: [0.59, 0.40]
    ActiveIcon: [0.56, 0.29]
    AppIcon: [0.56, 0.03]
```

The most similar is RatingStarView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingStarView](../rhodist-pilot-spark-ios/sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | — |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | Only AvatarImage · bits-ui has room for content. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. |
| [RatingStarsUIStackView](../rhodist-pilot-spark-ios/spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can appear only sometimes, and have an image that can show an image or media. | Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media. | Only RatingStar has an image that can carry a label. |
| [TrailingIcon](../compose-material3/material3-trailingicon.md) | material3 | Jetpack Compose | 73.6 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only TrailingIcon can appear elsewhere on the page. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only ActiveIcon has an image that can carry a label. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media. | Only this one can appear only sometimes. Only AppIcon has an image that can carry a label. |
