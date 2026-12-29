---
name: BaseSparkButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.09
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - simple functions
  - small files
  - usage guidance
  - visual regression baseline
very similar components:
  - SparkButtonAi
  - SparkButtonBoost
  - SparkButtonContrast
  - SparkButtonDanger
  - SparkButtonGhost
  - SparkButtonPrimary
  - SparkButtonSecondary
  - SparkButtonSuccess
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# BaseSparkButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BaseSparkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BaseSparkButton"]{1.0000, 1.0000, 0.8333, 0.5000, 0.8923, 0.0000, 0.7708, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClick, colors, modifier, size, enabled, elevation, shape, border, icon, iconSide, isLoading, contentPadding, interactionSource, atEnd, content. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **File size.** The component is 3330 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["BaseSparkButton"]
  p1["ProvideTextStyle"] --> c
  c --> u0["ButtonContrast"]
  c --> u1["ButtonFilled"]
  c --> u2["ButtonGhost"]
  c --> u3["ButtonOutlined"]
  c --> u4["ButtonTinted"]
  c --> u5["SnackbarAction"]
  c --> u6["SparkButton"]
  c --> u7["SparkButtonAi"]
  c --> u8["SparkButtonBoost"]
  c --> u9["SparkButtonContrast"]
  c --> u10["9 more"]
```

**Components built on BaseSparkButton**

- [ButtonContrast](spark-buttoncontrast.md)
- [ButtonFilled](spark-buttonfilled.md)
- [ButtonGhost](spark-buttonghost.md)
- [ButtonOutlined](spark-buttonoutlined.md)
- [ButtonTinted](spark-buttontinted.md)
- [SnackbarAction](spark-snackbaraction.md)
- [SparkButton](spark-sparkbutton.md)
- [SparkButtonAi](spark-sparkbuttonai.md)
- [SparkButtonBoost](spark-sparkbuttonboost.md)
- [SparkButtonContrast](spark-sparkbuttoncontrast.md)

<details>
<summary>9 more</summary>

- [SparkButtonDanger](spark-sparkbuttondanger.md)
- [SparkButtonGhost](spark-sparkbuttonghost.md)
- [SparkButtonPrimary](spark-sparkbuttonprimary.md)
- [SparkButtonSecondary](spark-sparkbuttonsecondary.md)
- [SparkButtonSuccess](spark-sparkbuttonsuccess.md)
- [SparkButtonTertiary](spark-sparkbuttontertiary.md)
- [SparkButtonText](spark-sparkbuttontext.md)
- [SparkButtonUnderlined](spark-sparkbuttonunderlined.md)
- [TextLinkButton](spark-textlinkbutton.md)

</details>

## Similarity

```mermaid
quadrantChart
    title BaseSparkButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BaseSparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkButtonAi: [0.85, 0.56]
    SparkButtonBoost: [0.85, 0.54]
    SparkButtonContrast: [0.85, 0.61]
    SparkButtonDanger: [0.85, 0.49]
    SparkButtonGhost: [0.85, 0.61]
    SparkButtonPrimary: [0.85, 0.59]
    SparkButtonSecondary: [0.85, 0.59]
    SparkButtonSuccess: [0.85, 0.49]
```

The most similar is SparkButtonAi. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkButtonAi](spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonSuccess](spark-sparkbuttonsuccess.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
