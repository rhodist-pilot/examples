---
name: IconUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 69.83
findings:
  - accessibility tests
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - input defaults
  - null tolerance
  - rtl layout awareness
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconUIView"]{0.6897, 0.8000, 0.5714, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Right-to-left layout.** The layout has 4 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title IconUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonUIImageView: [0.61, 0.65]
    Image: [0.61, 0.62]
    RatingStarUIView: [0.61, 0.75]
    SparkUIIcon: [0.61, 0.76]
    UIControlStateImageView: [0.61, 0.63]
    AvatarImage · bits-ui: [0.54, 0.43]
    AvatarImage · radix-ui/react-avatar: [0.54, 0.66]
    RatingStarsUIStackView: [0.54, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both have an image that can show an image or media. | Not found in this one: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [UIControlStateImageView](spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both have an image that can show an image or media. | Not found in either: what it is for and what it is made of. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both have an image that can show an image or media. | Only AvatarImage · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both have an image that can show an image or media. | Only AvatarImage · @radix-ui/react-avatar can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both have an image that can show an image or media. | Only RatingStarsUIStackView can appear only sometimes. Not found in either: what it is for and what it is made of. |
