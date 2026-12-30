---
name: SparkUIRatingInput
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Input/View/SparkUIRatingInput.swift
framework: UIKit
written or installed: written
owner: none
score: 77.73
findings:
  - color tokens
  - edge case coverage
  - few hardcoded values
  - input defaults
  - interaction tests
  - null tolerance
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUIRatingInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIRatingInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIRatingInput"]{1.0000, 0.2400, 0.9000, 0.7857, 0.7077, 1.0000, 1.0000, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingStarsUIStackView"] --> c["SparkUIRatingInput"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUIRatingInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIRatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICheckbox: [0.50, 0.53]
    SparkUISwitch: [0.49, 0.48]
    Button · acme-button: [0.46, 0.77]
    ProgressTrackerUIControl: [0.46, 0.64]
    CheckboxView: [0.45, 0.58]
    Button · AcmeButtonUIKit: [0.44, 0.72]
    FloatingActionButton: [0.43, 0.60]
    LargeFloatingActionButton: [0.43, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can describe its value in words, have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value. Only SparkUICheckbox has text that can be hidden, and has text in a button. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both can describe its value in words, have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value. Only SparkUISwitch has text that can be hidden, and has text in a button. |
| [Button · acme-button](../rhodist-pilot-known-components/acme-button-button.md) | acme-button | Jetpack Compose | 94.1 | Both are buttons. Both can appear only sometimes, have a button that can describe its value in words and be pressed, and have an image that can show an image or media. | Only this one has a button that can hold a value. Only Button · acme-button has a progress bar that can be hidden, and has a button that can carry a label and be disabled. |
| [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) | Spark | UIKit | 85.9 | Both are buttons. Both have a button that can describe its value in words and be pressed. | Only this one can appear only sometimes, has a button that can hold a value, and has an image that can show an image or media. Only ProgressTrackerUIControl has a button that can be selected, carry a label and show content. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 82.3 | Both are buttons. Both can appear only sometimes, and have a button that can describe its value in words and be pressed. | Only this one has a button that can hold a value, and has an image that can show an image or media. Only CheckboxView can be selected and appear elsewhere on the page, and has text in a button. |
| [Button · AcmeButtonUIKit](../rhodist-pilot-known-components/acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a button that can describe its value in words and be pressed, and have an image that can show an image or media. | Only this one can appear only sometimes, and has a button that can hold a value. Only Button · AcmeButtonUIKit has a progress bar that can be hidden, has an image that can be hidden, and has a button that can carry a label. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value and describe its value in words. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value and describe its value in words. Only LargeFloatingActionButton has an image in a button. |
