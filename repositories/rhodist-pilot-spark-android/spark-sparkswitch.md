---
name: SparkSwitch
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 82.38
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form field name
  - input defaults
  - input documentation
  - small files
  - usage guidance
  - visual regression baseline
very similar components:
  - Standalone
  - Switch
  - SwitchLabelled
  - SwitchPair
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSwitch"]{0.7895, 1.0000, 0.9125, 0.5000, 0.8923, 0.0000, 0.9920, 1.0000, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, onCheckedChange, modifier, enabled, intent, icons, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 329 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkSwitch"] --> u0["Standalone"]
  c --> u1["Switch"]
  c --> u2["SwitchLabelled"]
```

**Components built on SparkSwitch**

- [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md)
- [Switch](spark-switch.md)
- [SwitchLabelled](spark-switchlabelled.md)

## Similarity

```mermaid
quadrantChart
    title SparkSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    Standalone: [0.87, 0.66]
    Switch: [0.87, 0.66]
    SwitchPair: [0.87, 0.20]
    SwitchLabelled: [0.82, 0.64]
    ConfiguredSwitch: [0.73, 0.25]
    IconToggleButton: [0.72, 0.57]
    SparkToggle: [0.68, 0.48]
    ColorSchemeConfigurationItemView: [0.67, 0.57]
```

The most similar is Standalone. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [Switch](spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [SwitchPair](spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [SwitchLabelled](spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only SwitchLabelled can show content, and has room for content. |
| [ConfiguredSwitch](spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only ConfiguredSwitch can appear only sometimes, and has text that can show content. |
| [IconToggleButton](spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can be disabled. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can be disabled. Only ColorSchemeConfigurationItemView can appear only sometimes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
