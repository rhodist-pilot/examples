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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onLoadingStatusChange, \_\_scopeAvatar, src. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
