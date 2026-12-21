---
name: Button
repository: rhodist-pilot/known-components
source: calibration-views/acme-button-views/src/main/kotlin/com/acme/design/Button.kt
framework: Android Views
written or installed: written
owner: none
score: 92.99
findings:
  - accessibility tests
  - edge case coverage
  - few hardcoded values
  - theme compatibility
  - typography tokens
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
  curve c["Button"]{1.0000, 0.8337, 1.0000, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · acme-button-views: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · AcmeButtonUIKit: [0.59, 0.47]
    Button · acme-button: [0.51, 0.52]
    SparkUIChip: [0.51, 0.36]
    Button · AcmeButton: [0.48, 0.48]
    RepeatableIconButton: [0.48, 0.21]
    IconButton: [0.47, 0.03]
    TextFieldIconButton: [0.45, 0.41]
    TabItemUIView: [0.45, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a progress bar that can be hidden, have an image that can be hidden and show an image or media, and have a button that can carry a label. | Only this one has a button that can set how many lines it shows. Only Button · AcmeButtonUIKit has a button that can describe its value in words, has text that can show content, and has text in a button. |
| [Button · acme-button](acme-button-button.md) | acme-button | Jetpack Compose | 94.1 | Both are buttons. Both have a progress bar that can be hidden, have a button that can carry a label and be disabled, and have an image that can show an image or media. | Only this one has a button that can set how many lines it shows, and has an image that can be hidden. Only Button · acme-button has a button that can describe its value in words, has an image that can carry a label, and has an image in a button. |
| [SparkUIChip](../rhodist-pilot-spark-ios/spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has a button that can set how many lines it shows and be disabled, and has a progress bar that can be hidden. Only SparkUIChip has text that can be hidden, and has text in a button. |
| [Button · AcmeButton](acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can carry a label, be disabled and be pressed. | Only this one has a button that can set how many lines it shows, and has an image that can be hidden and show an image or media. Only Button · AcmeButton can appear only sometimes, has a button that can describe its value in words, and has room for content in a button. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only this one has a button that can set how many lines it shows, has a progress bar that can be hidden, and has an image that can be hidden. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only this one has a button that can set how many lines it shows, has a progress bar that can be hidden, and has an image that can be hidden. Only IconButton has a button that can show content. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both can carry a label, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one has a button that can set how many lines it shows, has a progress bar that can be hidden, and has an image that can be hidden. Only TextFieldIconButton has an image that can carry a label, and has an image in a button. |
| [TabItemUIView](../rhodist-pilot-spark-ios/spark-tabitemuiview.md) | Spark | UIKit | 87.3 | Both are buttons. Both have an image that can be hidden and show an image or media, and have a button that can carry a label and be pressed. | Only this one has a button that can set how many lines it shows and be disabled, and has a progress bar that can be hidden. Only TabItemUIView has text that can be hidden and show content, and has a button that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
