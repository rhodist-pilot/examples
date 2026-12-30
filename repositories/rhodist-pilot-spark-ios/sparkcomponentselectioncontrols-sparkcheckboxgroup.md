---
name: SparkCheckboxGroup
repository: rhodist-pilot/spark-ios
source: Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/SwiftUI/SparkCheckboxGroup.swift
framework: SwiftUI
written or installed: written
owner: none
score: 82.03
findings:
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - style overrides
  - usage examples
very similar components:
  - SparkRadioGroup
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkCheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkCheckboxGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkCheckboxGroup"]{1.0000, 0.9000, 0.6429, 0.8800, 1.0000, 1.0000, 1.0000, 0.0000, 0.2500, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: selectedIDs, theme. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CommonGroup"] --> c["SparkCheckboxGroup"]
  p1["SparkCheckbox"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkCheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkCheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkRadioGroup: [0.89, 0.51]
    SparkCheckbox: [0.60, 0.49]
    SparkRadioButton: [0.60, 0.50]
    TextFieldCommonContentSideConfigurationView: [0.45, 0.47]
    ColorSchemeConfigurationItemView: [0.39, 0.58]
    ToggleConfigurationItemView: [0.39, 0.46]
    SparkToggle: [0.37, 0.48]
    IconToggleButton: [0.31, 0.51]
```

The most similar is SparkRadioGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) | SparkComponentSelectionControls | SwiftUI | 82.8 | Both are lists. Both have a switch that can describe its value in words, change a value and be on or off, and have a switch in a list. | — |
| [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) | SparkComponentSelectionControls | SwiftUI | 81.5 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a list and SparkCheckbox is a switch. Only this one can appear only sometimes, and has a switch in a list. |
| [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) | SparkComponentSelectionControls | SwiftUI | 81.8 | Both have a switch that can describe its value in words, change a value and be on or off. | This one is a list and SparkRadioButton is a switch. Only this one can appear only sometimes, and has a switch in a list. |
| [TextFieldCommonContentSideConfigurationView](sparkdemo-textfieldcommoncontentsideconfigurationview.md) | SparkDemo | SwiftUI | 80.4 | Both are lists. Both can appear only sometimes, and have a switch that can change a value and be on or off. | Only this one has a switch that can describe its value in words, and has a switch in a list. Only TextFieldCommonContentSideConfigurationView has a combo box that can change a value and hold a value, and has a combo box in a region. |
| [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both can appear only sometimes, and have a switch that can change a value and be on or off. | This one is a list and ColorSchemeConfigurationItemView is a switch. Only this one has a switch that can describe its value in words, and has a switch in a list. |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both can appear only sometimes, and have a switch that can change a value and be on or off. | This one is a list and ToggleConfigurationItemView is a switch. Only this one has a switch that can describe its value in words, and has a switch in a list. |
| [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both have a switch that can change a value and be on or off. | This one is a list and SparkToggle is a switch. Only this one can appear only sometimes, has a switch that can describe its value in words, and has a switch in a list. |
| [IconToggleButton](../compose-material3/material3-icontogglebutton.md) | material3 | Jetpack Compose | 82.7 | Both have a switch that can change a value and be on or off. | This one is a list and IconToggleButton is a switch. Only this one can appear only sometimes, has a switch that can describe its value in words, and has a switch in a list. Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
