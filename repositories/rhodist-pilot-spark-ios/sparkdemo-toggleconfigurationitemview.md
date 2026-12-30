---
name: ToggleConfigurationItemView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/ToggleConfigurationItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 79.81
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - input documentation
  - interaction tests
  - style overrides
  - usage examples
very similar components:
  - ColorSchemeConfigurationItemView
  - SparkToggle
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToggleConfigurationItemView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleConfigurationItemView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["ToggleConfigurationItemView"]{0.6923, 1.0000, 0.9000, 0.2857, 0.7077, 1.0000, 1.0000, 1.0000, 0.7000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: isOn, name. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ConfigurationItemView"] --> c["ToggleConfigurationItemView"]
  c --> u0["ColorSchemeConfigurationItemView"]
  c --> u1["ComponentConfigurationView"]
  c --> u2["FileUploadFilesConfigurationView"]
  c --> u3["TextFieldCommonConfigurationView"]
  c --> u4["TextFieldCommonContentSideConfigurationView"]
  c --> u5["TypographyCustomView"]
```

**Components built on ToggleConfigurationItemView**

- [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md)
- [ComponentConfigurationView](sparkdemo-componentconfigurationview.md)
- [FileUploadFilesConfigurationView](sparkdemo-fileuploadfilesconfigurationview.md)
- [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md)
- [TextFieldCommonContentSideConfigurationView](sparkdemo-textfieldcommoncontentsideconfigurationview.md)
- [TypographyCustomView](sparkdemo-typographycustomview.md)

## Similarity

```mermaid
quadrantChart
    title ToggleConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSchemeConfigurationItemView: [0.86, 0.61]
    SparkToggle: [0.83, 0.52]
    SparkSwitch: [0.67, 0.54]
    Standalone: [0.67, 0.70]
    Switch: [0.67, 0.71]
    SwitchPair: [0.67, 0.24]
    IconToggleButton: [0.66, 0.55]
    SparkCheckbox: [0.63, 0.53]
```

The most similar is ColorSchemeConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both can appear only sometimes, and have a switch that can change a value and be on or off. | — |
| [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only SparkSwitch has a switch that can be disabled. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only Standalone has a switch that can be disabled. |
| [Switch](../rhodist-pilot-spark-android/spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only Switch has a switch that can be disabled. |
| [SwitchPair](../rhodist-pilot-spark-android/spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only SwitchPair has a switch that can be disabled. |
| [IconToggleButton](../compose-material3/material3-icontogglebutton.md) | material3 | Jetpack Compose | 82.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
| [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) | SparkComponentSelectionControls | SwiftUI | 81.5 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one can appear only sometimes. Only SparkCheckbox has a switch that can describe its value in words. |
