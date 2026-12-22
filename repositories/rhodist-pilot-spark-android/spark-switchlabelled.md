---
name: SwitchLabelled
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 90.95
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input naming
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - ConfiguredSwitch
  - IconToggleButton
  - SparkSwitch
  - Standalone
  - Switch
  - SwitchPair
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SwitchLabelled

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchLabelled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SwitchLabelled"]{1.0000, 1.0000, 0.8500, 0.7500, 0.8923, 0.3334, 0.9920, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 329 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkSwitch"] --> c["SwitchLabelled"]
  p1["SparkToggleLabelledContainer"] --> c
  c --> u0["CheckboxSample"]
  c --> u1["ConfiguredSwitch"]
  c --> u2["SliderSample"]
  c --> u3["VerticalAlignmentExample"]
```

**Components built on SwitchLabelled**

- [CheckboxSample](spark-catalog-checkboxsample.md)
- [ConfiguredSwitch](spark-catalog-configuredswitch.md)
- [SliderSample](spark-catalog-slidersample.md)
- [VerticalAlignmentExample](spark-catalog-verticalalignmentexample.md)

## Similarity

```mermaid
quadrantChart
    title SwitchLabelled
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchLabelled: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSwitch: [0.82, 0.36]
    Standalone: [0.82, 0.52]
    Switch: [0.82, 0.52]
    SwitchPair: [0.82, 0.06]
    IconToggleButton: [0.78, 0.43]
    ConfiguredSwitch: [0.76, 0.11]
    SparkToggle: [0.64, 0.33]
    VerticalAlignmentExample: [0.63, 0.09]
```

The most similar is SparkSwitch. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one can show content, and has room for content. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one can show content, and has room for content. |
| [Switch](spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one can show content, and has room for content. |
| [SwitchPair](spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one can show content, and has room for content. |
| [IconToggleButton](spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has room for content. Only IconToggleButton has room for content in a switch. |
| [ConfiguredSwitch](spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only ConfiguredSwitch can appear only sometimes, and has text. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can show content, has a switch that can be disabled, and has room for content. |
| [VerticalAlignmentExample](spark-catalog-verticalalignmentexample.md) | spark-catalog | Jetpack Compose | 66.1 | Both have a switch that can be disabled, change a value and be on or off. | Only VerticalAlignmentExample has text. Not found in VerticalAlignmentExample: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
