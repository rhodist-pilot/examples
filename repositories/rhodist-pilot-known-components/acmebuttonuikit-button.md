---
name: Button
repository: rhodist-pilot/known-components
source: calibration-uikit/Sources/AcmeButtonUIKit/Button.swift
framework: UIKit
written or installed: written
owner: none
score: 91.12
findings:
  - border tokens
  - edge case coverage
  - few hardcoded values
  - input defaults
  - interaction tests
  - null tolerance
  - style overrides
  - theme compatibility
  - visual regression baseline
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 0.9274, 0.9762, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8333, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · AcmeButtonUIKit: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme-button: [0.67, 0.55]
    AcmeButton: [0.67, 0.38]
    Button · AcmeButton: [0.63, 0.51]
    Button · acme-button-views: [0.59, 0.53]
    SparkUIChip: [0.57, 0.39]
    ProgressTrackerIndicatorUIControl: [0.54, 0.31]
    TabItemUIView: [0.52, 0.44]
    SparkUICheckbox: [0.50, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · acme-button](acme-button-button.md) | acme-button | Jetpack Compose | 94.1 | Both are buttons. Both have a progress bar that can be hidden, have a button that can describe its value in words and carry a label, and have an image that can show an image or media. | Only this one has an image that can be hidden, has text that can show content, and has text in a button. Only Button · acme-button can appear only sometimes, has an image that can carry a label, and has an image in a button. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one has an image that can be hidden and show an image or media, and has a button that can carry a label. Only AcmeButton can appear only sometimes. |
| [Button · AcmeButton](acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, carry a label and be disabled. | Only this one has an image that can be hidden and show an image or media, and has text that can show content. Only Button · AcmeButton can appear only sometimes, and has room for content in a button. |
| [Button · acme-button-views](acme-button-views-button.md) | acme-button-views | Android Views | 93.0 | Both are buttons. Both have a progress bar that can be hidden, have an image that can be hidden and show an image or media, and have a button that can carry a label. | Only this one has a button that can describe its value in words, has text that can show content, and has text in a button. Only Button · acme-button-views has a button that can set how many lines it shows. |
| [SparkUIChip](../rhodist-pilot-spark-ios/spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and be disabled. Only SparkUIChip has text that can be hidden. |
| [ProgressTrackerIndicatorUIControl](../rhodist-pilot-spark-ios/spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can be hidden and show an image or media, have a button that can be pressed, and have text that can show content. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. Only ProgressTrackerIndicatorUIControl has text that can be hidden. |
| [TabItemUIView](../rhodist-pilot-spark-ios/spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and be disabled. Only TabItemUIView has text that can be hidden, has a button that can show content, and has a menu item in a button. |
| [SparkUICheckbox](../rhodist-pilot-spark-ios/spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both can describe its value in words and be hidden, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a progress bar that can be hidden, has an image that can be hidden, and has a button that can carry a label. Only SparkUICheckbox has text that can be hidden. |
