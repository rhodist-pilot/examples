---
name: ButtonLoadingScenario
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/ButtonScenarios.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 60.62
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BaseSparkButton
  - ButtonContrast
  - ButtonFilled
  - ButtonGhost
  - ButtonIntentScenario
  - ButtonOutlined
  - ButtonStaticScenario
  - ButtonTinted
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ButtonLoadingScenario

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonLoadingScenario
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ButtonLoadingScenario"]{1.0000, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonFilled"] --> c["ButtonLoadingScenario"]
  p1["LaunchedEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ButtonLoadingScenario
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonLoadingScenario: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.84, 0.89]
    ButtonContrast: [0.82, 0.97]
    ButtonFilled: [0.82, 0.97]
    ButtonGhost: [0.82, 0.97]
    ButtonIntentScenario: [0.82, 0.50]
    ButtonOutlined: [0.82, 0.89]
    ButtonStaticScenario: [0.82, 0.50]
    ButtonTinted: [0.82, 0.97]
```

The most similar is BaseSparkButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |
| [ButtonTinted](spark-buttontinted.md) | spark | Jetpack Compose | 91.0 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
