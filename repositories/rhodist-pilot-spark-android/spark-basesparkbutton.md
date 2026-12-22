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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClick, colors, modifier, size, enabled, elevation, shape, border, icon, iconSide, isLoading, contentPadding, interactionSource, atEnd, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 3330 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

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
