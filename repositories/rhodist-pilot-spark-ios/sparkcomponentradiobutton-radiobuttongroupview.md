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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: groupLayout, intent, items, labelAlignment, radioButtonLabelPosition, selectedID, state, theme, title. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    CheckboxView: [0.22, 0.69]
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
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both can describe its value in words, be selected and appear only sometimes. | Only this one can carry a label, and has a list. Only CheckboxView can appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Not found in either: what it is for. |
| [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) | SparkComponentProgressTracker | SwiftUI | 75.2 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only ProgressTrackerView can be disabled. Not found in either: what it is for. |
| [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md) | SparkComponentSelectionControls | SwiftUI | 82.0 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only SparkCheckboxGroup has a switch that can change a value and be on or off. Not found in this one: what it is for. |
| [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) | SparkComponentSelectionControls | SwiftUI | 82.8 | Both can describe its value in words and appear only sometimes, and have a list. | Only this one can be selected and carry a label. Only SparkRadioGroup has a switch that can change a value and be on or off. Not found in this one: what it is for. |
| [Combobox.Item](../rhodist-pilot-spark-web/spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both can be selected, carry a label and appear only sometimes. | Only this one can describe its value in words, and has a list. Only Combobox.Item has a list item that can show content. Not found in this one: what it is for. |
