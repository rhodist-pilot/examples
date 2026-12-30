---
name: ConfiguredButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/ButtonsConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 66.16
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - spacing tokens
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfiguredButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredButton"]{1.0000, 0.5382, 0.8571, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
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
- **Input documentation.** Undocumented inputs: style, buttonText, onClick, isLoading, size, intent, isEnabled, icon, iconSide, modifier. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isLoading / isEnabled. Combine them into a single input that lists the options. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ButtonContrast"] --> c["ConfiguredButton"]
  p1["ButtonFilled"] --> c
  p2["ButtonGhost"] --> c
  p3["ButtonOutlined"] --> c
  p4["ButtonTinted"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredButton: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.68, 0.80]
    ButtonContrast: [0.66, 0.91]
    ButtonFilled: [0.66, 0.95]
    ButtonGhost: [0.66, 0.94]
    ButtonIntentScenario: [0.66, 0.41]
    ButtonLoadingScenario: [0.66, 0.41]
    ButtonOutlined: [0.66, 0.79]
    ButtonStaticScenario: [0.66, 0.41]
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
