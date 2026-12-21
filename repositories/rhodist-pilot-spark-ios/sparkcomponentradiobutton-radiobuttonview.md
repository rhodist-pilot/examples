---
name: RadioButtonView
repository: rhodist-pilot/spark-ios
source: Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 84.04
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - input documentation
  - semantic elements
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioButtonView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioButtonView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RadioButtonView"]{0.5000, 1.0000, 1.0000, 0.6429, 0.5400, 1.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: groupState, intent, labelAlignment, labelPosition. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["RadioButtonView"] --> u0["RadioButtonGroupView"]
```

**Components built on RadioButtonView**

- [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md)

## Similarity

```mermaid
quadrantChart
    title RadioButtonView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioButtonView: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonGroupView: [0.33, 0.25]
    ProgressTrackerUIControl: [0.26, 0.53]
    CheckboxView: [0.22, 0.44]
    Combobox.Item: [0.19, 0.43]
    RatingDisplayUIView: [0.18, 0.62]
    RatingDisplayView: [0.18, 0.55]
    StarView: [0.18, 0.67]
    FormFieldView: [0.18, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) | SparkComponentRadioButton | SwiftUI | 69.3 | Both can describe its value in words, be selected, carry a label and appear only sometimes. | Not found in either: what it is for. |
| [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) | Spark | UIKit | 85.9 | Both can describe its value in words, be selected and carry a label. | Only this one can appear only sometimes. Only ProgressTrackerUIControl has a button that can show content and be pressed. Not found in this one: what it is for. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both can describe its value in words, be selected and appear only sometimes. | Only this one can carry a label. Only CheckboxView can appear elsewhere on the page, and has a button that can be pressed. Not found in this one: what it is for. |
| [Combobox.Item](../rhodist-pilot-spark-web/spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both can be selected, carry a label and appear only sometimes. | Only this one can describe its value in words. Only Combobox.Item has a list item that can show content. Not found in this one: what it is for. |
| [RatingDisplayUIView](spark-ratingdisplayuiview.md) | Spark | UIKit | 91.3 | Both can describe its value in words and appear only sometimes. | Only this one can be selected and carry a label. Not found in either: what it is for. |
| [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) | SparkComponentRating | SwiftUI | 86.8 | Both can describe its value in words and appear only sometimes. | Only this one can be selected and carry a label. Not found in either: what it is for. |
| [StarView](sparkcomponentrating-starview.md) | SparkComponentRating | SwiftUI | 94.0 | Both can describe its value in words and appear only sometimes. | Only this one can be selected and carry a label. Not found in either: what it is for. |
| [FormFieldView](sparkcomponentformfield-formfieldview.md) | SparkComponentFormField | SwiftUI | 85.0 | Both can describe its value in words, carry a label and appear only sometimes. | Only this one can be selected. Only FormFieldView can react to focus and be hidden. Not found in either: what it is for. |
