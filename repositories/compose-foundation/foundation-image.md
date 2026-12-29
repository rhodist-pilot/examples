---
name: Image
repository: compose/foundation
source: commonMain/androidx/compose/foundation/Image.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 77.25
findings:
  - composed content
  - few runtime dependencies
  - image name
  - input defaults
  - input naming
  - locale aware formatting
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Image

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Image"]{0.0000, 1.0000, 0.8000, 1.0000, 0.6191, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: bitmap (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Image
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Image: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarImage · radix-ui/react-avatar: [0.71, 0.54]
    RatingStarView: [0.71, 0.49]
    AvatarImage · bits-ui: [0.67, 0.31]
    TrailingIcon: [0.62, 0.44]
    ButtonUIImageView: [0.61, 0.53]
    IconUIView: [0.61, 0.38]
    RatingStarUIView: [0.61, 0.62]
    SparkUIIcon: [0.61, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both are images. Both have an image that can show an image or media. | Only AvatarImage · @radix-ui/react-avatar can appear only sometimes. |
| [RatingStarView](../rhodist-pilot-spark-ios/sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both are images. Both have an image that can show an image or media. | Only RatingStarView can appear only sometimes. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both are images. Both have an image that can show an image or media. | Only AvatarImage · bits-ui can appear only sometimes, and has room for content. |
| [TrailingIcon](../compose-material3/material3-trailingicon.md) | material3 | Jetpack Compose | 73.6 | Both are images. Both have an image that can show an image or media. | Only TrailingIcon can appear elsewhere on the page. |
| [ButtonUIImageView](../rhodist-pilot-spark-ios/spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](../rhodist-pilot-spark-ios/spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](../rhodist-pilot-spark-ios/spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](../rhodist-pilot-spark-ios/spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Not found in SparkUIIcon: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
