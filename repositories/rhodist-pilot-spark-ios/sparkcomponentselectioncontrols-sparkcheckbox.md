---
name: SparkCheckbox
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/SwiftUI/SparkCheckbox.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.46
findings:
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - input defaults
  - input documentation
  - input naming
  - interaction tests
  - null tolerance
  - usage examples
very similar components:
  - SparkRadioButton
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkCheckbox"]{0.7500, 1.0000, 0.6667, 0.7449, 0.6769, 1.0000, 1.0000, 1.0000, 0.1429, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: label (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: theme. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["SparkCheckbox"] --> u0["SparkCheckboxGroup"]
```

**Components built on SparkCheckbox**

- [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md)

## Similarity

```mermaid
quadrantChart
    title SparkCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkRadioButton: [0.88, 0.51]
    SparkToggle: [0.64, 0.49]
    ColorSchemeConfigurationItemView: [0.63, 0.59]
    ToggleConfigurationItemView: [0.63, 0.47]
    SparkCheckboxGroup: [0.60, 0.51]
    SparkRadioGroup: [0.60, 0.52]
    SparkSwitch: [0.56, 0.52]
    Standalone: [0.56, 0.67]
```

The most similar is SparkRadioButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) | SparkComponentSelectionControls | SwiftUI | 81.8 | Both are switches. Both have a switch that can describe its value in words, change a value and be on or off. | — |
| [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. |
| [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only ToggleConfigurationItemView can appear only sometimes. |
| [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md) | SparkComponentSelectionControls | SwiftUI | 82.0 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a switch and SparkCheckboxGroup is a list. Only SparkCheckboxGroup can appear only sometimes, and has a switch in a list. |
| [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) | SparkComponentSelectionControls | SwiftUI | 82.8 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a switch and SparkRadioGroup is a list. Only SparkRadioGroup can appear only sometimes, and has a switch in a list. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only SparkSwitch has a switch that can be disabled. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only Standalone has a switch that can be disabled. |
