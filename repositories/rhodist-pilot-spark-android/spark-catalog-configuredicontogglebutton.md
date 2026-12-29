---
name: ConfiguredIconToggleButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconToggleButtonsConfigurator.kt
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

# ConfiguredIconToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredIconToggleButton"]{1.0000, 0.5382, 0.8571, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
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
- **Input documentation.** Undocumented inputs: modifier, style, contentDescription, onCheckedChange, size, intent, isChecked, isEnabled, icons. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isChecked / isEnabled. Combine them into a single input that lists the options. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["IconToggleButtonContrast"] --> c["ConfiguredIconToggleButton"]
  p1["IconToggleButtonFilled"] --> c
  p2["IconToggleButtonGhost"] --> c
  p3["IconToggleButtonOutlined"] --> c
  p4["IconToggleButtonTinted"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredIconToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredIconToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonContrast: [0.38, 0.92]
    IconToggleButtonFilled: [0.38, 0.92]
    IconToggleButtonGhost: [0.38, 0.92]
    IconToggleButtonOutlined: [0.38, 0.92]
    IconToggleButtonTinted: [0.38, 0.92]
    SparkIconToggleButton: [0.38, 0.71]
    SparkSwitch: [0.35, 0.77]
    Standalone: [0.35, 0.93]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [IconToggleButtonFilled](spark-icontogglebuttonfilled.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [IconToggleButtonGhost](spark-icontogglebuttonghost.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [IconToggleButtonTinted](spark-icontogglebuttontinted.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SparkIconToggleButton](spark-sparkicontogglebutton.md) | spark | Jetpack Compose | 78.8 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both can be on or off, change a value and be disabled. | Only this one can appear only sometimes, and has text in a tooltip and a tooltip. Not found in this one: what it is for. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both can be on or off, change a value and be disabled. | Only this one can appear only sometimes, and has text in a tooltip and a tooltip. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
