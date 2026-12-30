---
name: ButtonToggle
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 69.62
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ButtonToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ButtonToggle"]{1.0000, 1.0000, 0.9286, 0.0714, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, text, enabled, icon, iconSide, isLoading. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ButtonFilled"] --> c["ButtonToggle"]
  p1["ButtonOutlined"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ButtonToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.68, 0.74]
    ButtonContrast: [0.66, 0.85]
    ButtonFilled: [0.66, 0.90]
    ButtonGhost: [0.66, 0.89]
    ButtonIntentScenario: [0.66, 0.35]
    ButtonLoadingScenario: [0.66, 0.35]
    ButtonOutlined: [0.66, 0.74]
    ButtonStaticScenario: [0.66, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
