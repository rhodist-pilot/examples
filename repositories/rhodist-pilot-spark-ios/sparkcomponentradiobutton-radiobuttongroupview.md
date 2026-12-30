---
name: RadioButtonGroupView
repository: rhodist-pilot/spark-ios
source: Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 69.33
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - spacing tokens
  - style overrides
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RadioButtonGroupView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioButtonGroupView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RadioButtonGroupView"]{0.5600, 0.9667, 0.5000, 0.5400, 1.0000, 1.0000, 1.0000, 0.0000, 0.4167, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: groupLayout, intent, items, labelAlignment, radioButtonLabelPosition, selectedID, state, theme, title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioButtonView"] --> c["RadioButtonGroupView"]
```

## Similarity

```mermaid
quadrantChart
    title RadioButtonGroupView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioButtonGroupView: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonView: [0.33, 0.75]
    ProgressTrackerUIControl: [0.26, 0.78]
    CheckboxView: [0.22, 0.72]
    RatingDisplayView: [0.22, 0.79]
    ProgressTrackerView: [0.20, 0.60]
    SparkCheckboxGroup: [0.20, 0.71]
    SparkRadioGroup: [0.20, 0.73]
    Combobox.Item: [0.19, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) | SparkComponentRadioButton | SwiftUI | 84.0 | Both can describe its value in words, be selected, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) | Spark | UIKit | 85.9 | Both can describe its value in words, be selected and carry a label. | Only this one can appear only sometimes, and has a list. Only ProgressTrackerUIControl has a button that can show content and be pressed. Not found in this one: what it is for. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 82.3 | Both can describe its value in words, be selected and appear only sometimes. | Only this one can carry a label, and has a list. Only CheckboxView can appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Not found in either: what it is for. |
| [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) | SparkComponentProgressTracker | SwiftUI | 75.2 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only ProgressTrackerView can be disabled. Not found in either: what it is for. |
| [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md) | SparkComponentSelectionControls | SwiftUI | 82.0 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only SparkCheckboxGroup has a switch that can change a value and be on or off. Not found in this one: what it is for. |
| [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) | SparkComponentSelectionControls | SwiftUI | 82.8 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only SparkRadioGroup has a switch that can change a value and be on or off. Not found in this one: what it is for. |
| [Combobox.Item](../rhodist-pilot-spark-web/spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both can be selected, carry a label and appear only sometimes. | Only this one can describe its value in words, and has a list. Only Combobox.Item has a list item that can show content. Not found in this one: what it is for. |
