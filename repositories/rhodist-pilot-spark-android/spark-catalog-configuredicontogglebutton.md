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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, style, contentDescription, onCheckedChange, size, intent, isChecked, isEnabled, icons. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isChecked / isEnabled. _Effort: large._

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
