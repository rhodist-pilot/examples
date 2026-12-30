---
name: SparkUIXXX
repository: rhodist-pilot/spark-ios
source: .claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift
framework: UIKit
written or installed: written
owner: none
score: 78.16
findings:
  - color tokens
  - edge case coverage
  - few hardcoded values
  - few inputs
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUIXXX

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIXXX
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIXXX"]{0.4473, 0.7662, 0.7653, 0.9200, 1.0000, 0.9167, 1.0000, 1.0000, 0.2308, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: accessibilityLabel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 10 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["XXXStarsUIStackView"] --> c["SparkUIXXX"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUIXXX
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIXXX: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplayUIView: [0.29, 0.72]
    RatingDisplayView: [0.29, 0.64]
    StarView: [0.29, 0.76]
    ProgressTrackerView: [0.24, 0.45]
    SparkUIRatingDisplay: [0.22, 0.51]
    SparkUIRadioButton: [0.20, 0.53]
    CheckboxView: [0.18, 0.57]
    FormFieldView: [0.17, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplayUIView](spark-ratingdisplayuiview.md) | Spark | UIKit | 91.3 | Both can describe its value in words. | Only RatingDisplayUIView can appear only sometimes. Not found in either: what it is for. |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words. | Only RatingDisplayView can appear only sometimes. Not found in either: what it is for. |
| [StarView](sparkcomponentrating-starview.md) | SparkComponentRating | SwiftUI | 94.0 | Both can describe its value in words. | Only StarView can appear only sometimes. Not found in either: what it is for. |
| [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) | SparkComponentProgressTracker | SwiftUI | 75.2 | Both can describe its value in words, and have text. | Only ProgressTrackerView can be disabled and appear only sometimes. Not found in either: what it is for. |
| [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) | Spark | UIKit | 78.8 | Both can describe its value in words, and have text. | Only SparkUIRatingDisplay can appear only sometimes, and has an image that can show an image or media. Not found in either: what it is for. |
| [SparkUIRadioButton](spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both can describe its value in words, and have text. | Only SparkUIRadioButton has text that can be hidden, and has a button that can be pressed. Not found in this one: what it is for. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 82.3 | Both can describe its value in words, and have text. | Only CheckboxView can be selected and appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
| [FormFieldView](sparkcomponentformfield-formfieldview.md) | SparkComponentFormField | SwiftUI | 85.0 | Both can describe its value in words, and have text. | Only FormFieldView can react to focus and be hidden, and has text that can carry a label. Not found in either: what it is for. |
