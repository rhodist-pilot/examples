---
name: SparkToggle
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/Toggle/View/SwiftUI/SparkToggle.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.89
findings:
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - input defaults
  - input naming
  - interaction tests
  - null tolerance
  - usage examples
very similar components:
  - ColorSchemeConfigurationItemView
  - ToggleConfigurationItemView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkToggle"]{0.7500, 1.0000, 0.6429, 0.7857, 0.6769, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SparkToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSchemeConfigurationItemView: [0.83, 0.60]
    ToggleConfigurationItemView: [0.83, 0.48]
    SparkSwitch: [0.68, 0.52]
    Standalone: [0.68, 0.68]
    Switch: [0.68, 0.69]
    SwitchPair: [0.68, 0.23]
    IconToggleButton: [0.67, 0.53]
    SparkCheckbox: [0.64, 0.51]
```

The most similar is ColorSchemeConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only ToggleConfigurationItemView can appear only sometimes. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only SparkSwitch has a switch that can be disabled. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only Standalone has a switch that can be disabled. |
| [Switch](../rhodist-pilot-spark-android/spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can change a value and be on or off. | Only Switch has a switch that can be disabled. |
| [SwitchPair](../rhodist-pilot-spark-android/spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only SwitchPair has a switch that can be disabled. |
| [IconToggleButton](../compose-material3/material3-icontogglebutton.md) | material3 | Jetpack Compose | 82.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
| [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) | SparkComponentSelectionControls | SwiftUI | 81.5 | Both are switches. Both have a switch that can change a value and be on or off. | Only SparkCheckbox has a switch that can describe its value in words. |
