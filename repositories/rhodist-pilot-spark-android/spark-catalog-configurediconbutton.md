---
name: ConfiguredIconButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconButtonsConfigurator.kt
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
rhodist version: source-104857db1256
---

# ConfiguredIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredIconButton"]{1.0000, 0.5382, 0.8571, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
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
- **Input documentation.** Undocumented inputs: modifier, style, contentDescription, onClick, size, intent, isEnabled, isLoading, icon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isEnabled / isLoading. Combine them into a single input that lists the options. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["IconButtonContrast"] --> c["ConfiguredIconButton"]
  p1["IconButtonFilled"] --> c
  p2["IconButtonGhost"] --> c
  p3["IconButtonOutlined"] --> c
  p4["IconButtonTinted"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.36, 0.49]
    IconButtonView: [0.35, 0.54]
    RouteToRebrandedIconButton: [0.35, 0.76]
    SparkIconButton: [0.35, 0.70]
    IconButtonBellShakeScenario: [0.34, 0.42]
    IconButtonContrast: [0.34, 0.94]
    IconButtonFilled: [0.34, 0.93]
    IconButtonGhost: [0.34, 0.94]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can show content, and has text in a tooltip and a tooltip. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled, be pressed and appear only sometimes, and have room for content. | Only this one can show content, and has text in a tooltip and a tooltip. Not found in this one: what it is for. |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [SparkIconButton](spark-sparkiconbutton.md) | spark | Jetpack Compose | 78.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) | spark-catalog | Jetpack Compose | 61.2 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonFilled](spark-iconbuttonfilled.md) | spark | Jetpack Compose | 91.7 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |
| [IconButtonGhost](spark-iconbuttonghost.md) | spark | Jetpack Compose | 92.4 | Both can be disabled and be pressed, and have text in a tooltip and a tooltip. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
