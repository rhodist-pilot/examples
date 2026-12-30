---
name: SparkButtonContrast
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 90.86
findings:
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - small files
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseSparkButton
  - SparkButtonAi
  - SparkButtonBoost
  - SparkButtonDanger
  - SparkButtonGhost
  - SparkButtonPrimary
  - SparkButtonSecondary
  - SparkButtonSuccess
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkButtonContrast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkButtonContrast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkButtonContrast"]{1.0000, 1.0000, 0.9107, 0.8875, 0.8923, 0.0000, 0.9767, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: atEnd, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 384 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSparkButton"] --> c["SparkButtonContrast"]
```

## Similarity

```mermaid
quadrantChart
    title SparkButtonContrast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkButtonContrast: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.85, 0.39]
    SparkButtonAi: [0.82, 0.45]
    SparkButtonBoost: [0.82, 0.43]
    SparkButtonDanger: [0.82, 0.37]
    SparkButtonGhost: [0.82, 0.50]
    SparkButtonPrimary: [0.82, 0.48]
    SparkButtonSecondary: [0.82, 0.48]
    SparkButtonSuccess: [0.82, 0.37]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonAi](spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [SparkButtonSuccess](spark-sparkbuttonsuccess.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
