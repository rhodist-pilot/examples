---
name: SparkButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.87
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - simple functions
  - small files
  - text overflow handling
  - usage guidance
  - visual regression baseline
very similar components:
  - Button
  - SnackbarAction
  - SparkButtonAi
  - SparkButtonBoost
  - SparkButtonContrast
  - SparkButtonDanger
  - SparkButtonGhost
  - TextLinkButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkButton"]{1.0000, 1.0000, 0.8125, 0.5000, 0.8923, 0.0000, 0.7708, 1.0000, 0.6667, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, onClick, colors, modifier, size, enabled, elevation, border, icon, iconSide, isLoading, interactionSource, atEnd. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **File size.** The component is 3330 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSparkButton"] --> c["SparkButton"]
```

## Similarity

```mermaid
quadrantChart
    title SparkButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.89, 0.60]
    SnackbarAction: [0.89, 0.40]
    TextLinkButton: [0.89, 0.58]
    SparkButtonAi: [0.80, 0.60]
    SparkButtonBoost: [0.80, 0.57]
    SparkButtonContrast: [0.80, 0.65]
    SparkButtonDanger: [0.80, 0.52]
    SparkButtonGhost: [0.80, 0.65]
```

The most similar is Button. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | — |
| [SnackbarAction](spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | — |
| [TextLinkButton](spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | — |
| [SparkButtonAi](spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button. Only SparkButtonAi has room for content in a button. |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button. Only SparkButtonBoost has room for content in a button. |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button. Only SparkButtonContrast has room for content in a button. |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button. Only SparkButtonDanger has room for content in a button. |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button. Only SparkButtonGhost has room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
