---
name: IconToggleButtonContrast
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonContrast.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 91.06
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# IconToggleButtonContrast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconToggleButtonContrast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconToggleButtonContrast"]{1.0000, 1.0000, 0.9167, 0.8125, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkIconToggleButton"] --> c["IconToggleButtonContrast"]
  c --> u0["ConfiguredIconToggleButton"]
```

**Components built on IconToggleButtonContrast**

- [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md)

## Similarity

```mermaid
quadrantChart
    title IconToggleButtonContrast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconToggleButtonContrast: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonFilled: [0.42, 0.50]
    IconToggleButtonGhost: [0.42, 0.50]
    IconToggleButtonOutlined: [0.42, 0.50]
    IconToggleButtonTinted: [0.42, 0.50]
    SparkIconToggleButton: [0.42, 0.30]
    ConfiguredIconToggleButton: [0.38, 0.08]
    SparkSwitch: [0.38, 0.36]
    Standalone: [0.38, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconToggleButtonFilled](spark-icontogglebuttonfilled.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonGhost](spark-icontogglebuttonghost.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [IconToggleButtonTinted](spark-icontogglebuttontinted.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [SparkIconToggleButton](spark-sparkicontogglebutton.md) | spark | Jetpack Compose | 78.8 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Not found in either: what it is for. |
| [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md) | spark-catalog | Jetpack Compose | 66.2 | Both can be on or off, change a value and be disabled, and have text in a tooltip. | Only ConfiguredIconToggleButton can appear only sometimes. Not found in either: what it is for. |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both can be on or off, change a value and be disabled. | Only this one has text in a tooltip, a tooltip and room for content. Not found in this one: what it is for. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both can be on or off, change a value and be disabled. | Only this one has text in a tooltip, a tooltip and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
