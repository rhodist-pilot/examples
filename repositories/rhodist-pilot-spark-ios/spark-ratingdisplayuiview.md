---
name: RatingDisplayUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/RatingDisplayUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 91.34
findings:
  - edge case coverage
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RatingDisplayUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingDisplayUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RatingDisplayUIView"]{1.0000, 1.0000, 0.7857, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["StarUIView"] --> c["RatingDisplayUIView"]
```

## Similarity

```mermaid
quadrantChart
    title RatingDisplayUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingDisplayUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplayView: [0.35, 0.42]
    StarView: [0.35, 0.54]
    SparkUIXXX: [0.29, 0.28]
    ProgressTrackerView: [0.25, 0.23]
    SparkUIRatingDisplay: [0.21, 0.29]
    RadioButtonGroupView: [0.18, 0.13]
    RadioButtonView: [0.18, 0.38]
    CheckboxView: [0.16, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words and appear only sometimes. | Not found in either: what it is for. |
| [StarView](sparkcomponentrating-starview.md) | SparkComponentRating | SwiftUI | 94.0 | Both can describe its value in words and appear only sometimes. | Not found in either: what it is for. |
| [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) | Spark | UIKit | 78.2 | Both can describe its value in words. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) | SparkComponentProgressTracker | SwiftUI | 75.2 | Both can describe its value in words and appear only sometimes. | Only ProgressTrackerView can be disabled, and has text in a list. Not found in either: what it is for. |
| [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) | Spark | UIKit | 78.8 | Both can describe its value in words and appear only sometimes. | Only SparkUIRatingDisplay has an image that can show an image or media. Not found in either: what it is for. |
| [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) | SparkComponentRadioButton | SwiftUI | 69.3 | Both can describe its value in words and appear only sometimes. | Only RadioButtonGroupView can be selected and carry a label. Not found in either: what it is for. |
| [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) | SparkComponentRadioButton | SwiftUI | 84.0 | Both can describe its value in words and appear only sometimes. | Only RadioButtonView can be selected and carry a label. Not found in either: what it is for. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both can describe its value in words and appear only sometimes. | Only CheckboxView can be selected and appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
