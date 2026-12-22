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
rhodist version: source-28849daf2d67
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

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    CheckboxView: [0.45, 0.55]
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
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both are buttons. Both can appear only sometimes, and have a button that can describe its value in words and be pressed. | Only this one has a button that can hold a value, and has an image that can show an image or media. Only CheckboxView can be selected and appear elsewhere on the page, and has text in a button. |
| [Button · AcmeButtonUIKit](../rhodist-pilot-known-components/acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a button that can describe its value in words and be pressed, and have an image that can show an image or media. | Only this one can appear only sometimes, and has a button that can hold a value. Only Button · AcmeButtonUIKit has a progress bar that can be hidden, has an image that can be hidden, and has a button that can carry a label. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value and describe its value in words. Only FloatingActionButton has an image in a button. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one can appear only sometimes, and has a button that can hold a value and describe its value in words. Only LargeFloatingActionButton has an image in a button. |
