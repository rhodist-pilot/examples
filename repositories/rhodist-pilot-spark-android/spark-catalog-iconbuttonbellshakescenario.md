---
name: IconButtonBellShakeScenario
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/IconButtonScenarios.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 61.22
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconButtonBellShakeScenario

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButtonBellShakeScenario
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["IconButtonBellShakeScenario"]{1.0000, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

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

### Impact

```mermaid
flowchart LR
  p0["IconButtonFilled"] --> c["IconButtonBellShakeScenario"]
```

## Similarity

```mermaid
quadrantChart
    title IconButtonBellShakeScenario
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButtonBellShakeScenario: [0.93, 0.50] radius: 8, color: #1a7f37
    RouteToRebrandedIconButton: [0.38, 0.84]
    SparkIconButton: [0.38, 0.78]
    IconButtonContrast: [0.38, 0.97]
    IconButtonFilled: [0.38, 0.97]
    IconButtonGhost: [0.38, 0.97]
    IconButtonOutlined: [0.38, 0.97]
    IconButtonTinted: [0.38, 0.97]
    Popover: [0.38, 0.87]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [SparkIconButton](spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonFilled](spark-iconbuttonfilled.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonGhost](spark-iconbuttonghost.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonTinted](spark-iconbuttontinted.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [Popover](spark-popover.md) | spark | Jetpack Compose | 83.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
