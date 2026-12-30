---
name: TextFieldIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.61
findings:
  - button name
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - BaseSparkButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextFieldIconButton"]{0.8261, 1.0000, 1.0000, 0.6875, 0.8923, 0.3334, 0.9645, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: onClick, icon, contentDescription, modifier, enabled, colors, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 428 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TextFieldIconButton"] --> u0["TextFieldWithIconButton"]
```

**Components built on TextFieldIconButton**

- [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.78, 0.44]
    SparkButtonAi: [0.74, 0.50]
    SparkButtonBoost: [0.74, 0.48]
    SparkButtonContrast: [0.74, 0.55]
    SparkButtonDanger: [0.74, 0.43]
    SparkButtonGhost: [0.74, 0.55]
    SparkButtonPrimary: [0.74, 0.54]
    SparkButtonSecondary: [0.74, 0.54]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only BaseSparkButton can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonAi](spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonAi can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonBoost can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonContrast can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonDanger can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonGhost can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonPrimary can appear only sometimes, and has a progress bar in a button and room for content in a button. |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | spark | Jetpack Compose | 89.7 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only SparkButtonSecondary can appear only sometimes, and has a progress bar in a button and room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
