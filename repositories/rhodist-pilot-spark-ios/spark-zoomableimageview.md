---
name: ZoomableImageView
repository: rhodist-pilot/spark-ios
source: Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/Viewer/FileUploadPreviewImageViewer.swift
framework: UIKit
written or installed: written
owner: none
score: 77.95
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - interaction tests
  - loading state handling
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ZoomableImageView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ZoomableImageView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ZoomableImageView"]{1.0000, 1.0000, 1.0000, 0.4000, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkUISpinner"] --> c["ZoomableImageView"]
```

## Similarity

```mermaid
quadrantChart
    title ZoomableImageView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ZoomableImageView: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.34, 0.56]
    ButtonUIImageView: [0.30, 0.52]
    IconUIView: [0.30, 0.36]
    RatingStarUIView: [0.30, 0.61]
    SparkUIIcon: [0.30, 0.62]
    UIControlStateImageView: [0.30, 0.49]
    RatingStarsUIStackView: [0.28, 0.42]
    FloatingActionButton: [0.27, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButton](../rhodist-pilot-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be pressed, and have an image that can show an image or media. | Only IconButton has an image that can carry a label. Not found in either: what it is for. |
| [ButtonUIImageView](spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Not found in this one: what it is for. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Not found in this one: what it is for. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Not found in this one: what it is for. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Not found in this one: what it is for. Not found in SparkUIIcon: what it is for and what it is made of. |
| [UIControlStateImageView](spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Not found in this one: what it is for. Not found in UIControlStateImageView: what it is for and what it is made of. |
| [RatingStarsUIStackView](spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Only RatingStarsUIStackView can appear only sometimes. Not found in this one: what it is for. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both can be pressed, and have an image that can show an image or media. | Only this one has a scrolling area that can be pressed. Only FloatingActionButton has a button that can be pressed, and has an image in a button. Not found in this one: what it is for. |
