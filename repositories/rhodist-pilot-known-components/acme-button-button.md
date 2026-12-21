---
name: Button
repository: rhodist-pilot/known-components
source: calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt
framework: Jetpack Compose
written or installed: written
owner: none
score: 94.14
findings:
  - controlled uncontrolled support
  - edge case coverage
  - input naming
  - rtl layout awareness
  - simple functions
  - visual regression baseline
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.8542, 1.0000, 0.8308, 1.0000, 0.9750, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · acme-button: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · AcmeButton: [0.72, 0.46]
    Button · AcmeButtonUIKit: [0.67, 0.45]
    AcmeButton: [0.58, 0.33]
    TextFieldIconButton: [0.55, 0.39]
    BaseSparkButton: [0.55, 0.33]
    SparkButtonAi: [0.54, 0.40]
    SparkButtonBoost: [0.54, 0.37]
    SparkButtonContrast: [0.54, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · AcmeButton](acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, carry a label and be disabled. | Only this one has an image that can show an image or media and carry a label, and has an image in a button. |
| [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a progress bar that can be hidden, have a button that can describe its value in words and carry a label, and have an image that can show an image or media. | Only this one can appear only sometimes, has an image that can carry a label, and has an image in a button. Only Button · AcmeButtonUIKit has an image that can be hidden, has text that can show content, and has text in a button. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one has a button that can carry a label, and has an image that can show an image or media and carry a label. Only AcmeButton has text that can show content, and has text in a button. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. |
| [BaseSparkButton](../rhodist-pilot-spark-android/spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. Only BaseSparkButton has a progress bar in a button. |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. Only SparkButtonAi has a progress bar in a button. |
| [SparkButtonBoost](../rhodist-pilot-spark-android/spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. Only SparkButtonBoost has a progress bar in a button. |
| [SparkButtonContrast](../rhodist-pilot-spark-android/spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words and carry a label. Only SparkButtonContrast has a progress bar in a button. |
