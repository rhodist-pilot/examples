---
name: SparkRadioButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/SwiftUI/SparkRadioButton.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.81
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
  - SparkCheckbox
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkRadioButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkRadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkRadioButton"]{0.7500, 1.0000, 0.6786, 0.7381, 0.6769, 1.0000, 1.0000, 1.0000, 0.2000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: theme. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["SparkRadioButton"] --> u0["SparkRadioGroup"]
```

**Components built on SparkRadioButton**

- [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md)

## Similarity

```mermaid
quadrantChart
    title SparkRadioButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkRadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCheckbox: [0.88, 0.49]
    SparkToggle: [0.64, 0.48]
    ColorSchemeConfigurationItemView: [0.63, 0.58]
    ToggleConfigurationItemView: [0.63, 0.47]
    SparkCheckboxGroup: [0.60, 0.50]
    SparkRadioGroup: [0.60, 0.52]
    SparkSwitch: [0.56, 0.51]
    Standalone: [0.56, 0.67]
```

The most similar is SparkCheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) | SparkComponentSelectionControls | SwiftUI | 81.5 | Both are switches. Both have a switch that can describe its value in words, change a value and be on or off. | — |
| [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. |
| [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only ToggleConfigurationItemView can appear only sometimes. |
| [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md) | SparkComponentSelectionControls | SwiftUI | 82.0 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a switch and SparkCheckboxGroup is a list. Only SparkCheckboxGroup can appear only sometimes, and has a switch in a list. |
| [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) | SparkComponentSelectionControls | SwiftUI | 82.8 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a switch and SparkRadioGroup is a list. Only SparkRadioGroup can appear only sometimes, and has a switch in a list. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only SparkSwitch has a switch that can be disabled. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words. Only Standalone has a switch that can be disabled. |
