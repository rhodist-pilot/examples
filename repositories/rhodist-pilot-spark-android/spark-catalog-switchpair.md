---
name: SwitchPair
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 64.44
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - input defaults
  - input documentation
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - SparkSwitch
  - Standalone
  - Switch
  - SwitchLabelled
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SwitchPair

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchPair
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SwitchPair"]{0.7500, 1.0000, 0.6429, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.5000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, icons, onCheckedChange. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SwitchPair
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchPair: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSwitch: [0.87, 0.80]
    Standalone: [0.87, 0.96]
    Switch: [0.87, 0.96]
    SwitchLabelled: [0.82, 0.94]
    ConfiguredSwitch: [0.73, 0.55]
    IconToggleButton: [0.72, 0.87]
    SparkToggle: [0.68, 0.77]
    ColorSchemeConfigurationItemView: [0.67, 0.87]
```

The most similar is SparkSwitch. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [Switch](spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | — |
| [SwitchLabelled](spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only SwitchLabelled can show content, and has room for content. |
| [ConfiguredSwitch](spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only ConfiguredSwitch can appear only sometimes, and has text that can show content. |
| [IconToggleButton](spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can be disabled. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can be disabled. Only ColorSchemeConfigurationItemView can appear only sometimes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
