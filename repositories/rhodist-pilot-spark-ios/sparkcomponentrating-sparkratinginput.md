---
name: SparkRatingInput
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Input/View/SparkRatingInput.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.47
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - interaction tests
  - keyboard operability
  - pluralization
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkRatingInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkRatingInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkRatingInput"]{0.7500, 1.0000, 0.9000, 0.7857, 0.7077, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RatingStarView"] --> c["SparkRatingInput"]
  p1["SparkHStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkRatingInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkRatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TrailingIcon: [0.51, 0.43]
    RatingStarsUIStackView: [0.47, 0.43]
    FeatureTogglesView: [0.47, 0.34]
    SparkRatingDisplay: [0.43, 0.59]
    ButtonUIImageView: [0.41, 0.52]
    IconUIView: [0.41, 0.37]
    RatingStarUIView: [0.41, 0.62]
    SparkUIIcon: [0.41, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TrailingIcon](../compose-material3/material3-trailingicon.md) | material3 | Jetpack Compose | 73.6 | Both can appear elsewhere on the page, and have an image that can show an image or media. | This one is a list and TrailingIcon is an image. Only this one can appear only sometimes, and has an image in a list. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can appear only sometimes, and have an image that can show an image or media. | Only this one can appear elsewhere on the page. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [FeatureTogglesView](sparkdemo-featuretogglesview.md) | SparkDemo | SwiftUI | 67.6 | Both are lists. Both can appear only sometimes, have an image that can show an image or media, and have a list. | Only this one can appear elsewhere on the page, and has an image in a list. Only FeatureTogglesView has a button that can be pressed, and has a button in a list. |
| [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) | SparkComponentRating | SwiftUI | 82.7 | Both can appear only sometimes, have an image that can show an image or media, and have an image in a list and a list. | Only this one can appear elsewhere on the page. Only SparkRatingDisplay can carry a label. Not found in SparkRatingDisplay: what it is for. |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in SparkUIIcon: what it is for and what it is made of. |
