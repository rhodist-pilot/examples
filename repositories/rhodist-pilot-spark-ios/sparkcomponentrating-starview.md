---
name: StarView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Deprecated/View/SwiftUI/StarView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 94
findings:
  - composed content
  - edge case coverage
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StarView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StarView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["StarView"]{1.0000, 1.0000, 0.8333, 0.9200, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["StarView"] --> u0["RatingDisplayView"]
```

**Components built on StarView**

- [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md)

## Similarity

```mermaid
quadrantChart
    title StarView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StarView: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplayUIView: [0.35, 0.46]
    RatingDisplayView: [0.35, 0.38]
    SparkUIXXX: [0.29, 0.24]
    ProgressTrackerView: [0.25, 0.19]
    SparkUIRatingDisplay: [0.21, 0.25]
    RadioButtonGroupView: [0.18, 0.09]
    RadioButtonView: [0.18, 0.33]
    CheckboxView: [0.16, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplayUIView](spark-ratingdisplayuiview.md) | Spark | UIKit | 91.3 | Both can describe its value in words and appear only sometimes. | Not found in either: what it is for. |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words and appear only sometimes. | Not found in either: what it is for. |
| [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) | Spark | UIKit | 78.2 | Both can describe its value in words. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) | SparkComponentProgressTracker | SwiftUI | 75.2 | Both can describe its value in words and appear only sometimes. | Only ProgressTrackerView can be disabled, and has text in a list. Not found in either: what it is for. |
| [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) | Spark | UIKit | 78.8 | Both can describe its value in words and appear only sometimes. | Only SparkUIRatingDisplay has an image that can show an image or media. Not found in either: what it is for. |
| [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) | SparkComponentRadioButton | SwiftUI | 69.3 | Both can describe its value in words and appear only sometimes. | Only RadioButtonGroupView can be selected and carry a label. Not found in either: what it is for. |
| [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) | SparkComponentRadioButton | SwiftUI | 84.0 | Both can describe its value in words and appear only sometimes. | Only RadioButtonView can be selected and carry a label. Not found in either: what it is for. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both can describe its value in words and appear only sometimes. | Only CheckboxView can be selected and appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
