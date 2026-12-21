---
name: TextField
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 79.36
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - input documentation
  - interaction tests
  - style overrides
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TextField"]{0.7500, 1.0000, 0.9167, 0.2857, 0.7077, 1.0000, 1.0000, 1.0000, 0.4286, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: keyboardType, name, placeholder, text. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    RangeFields: [0.64, 0.12]
    TextFieldConfigurationItemView: [0.63, 0.51]
    ChipInput: [0.62, 0.15]
    PasswordToggleFieldInput: [0.60, 0.43]
    Field: [0.58, 0.39]
    InputField: [0.58, 0.55]
    NzCronExpressionInput: [0.56, 0.31]
    Input: [0.54, 0.14]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can react to focus. Only RangeFields has a text field that can show a hint. |
| [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can react to focus. Only TextFieldConfigurationItemView can appear only sometimes, and has a text field that can show a hint. |
| [ChipInput](../rhodist-pilot-spark-android/spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can react to focus. Only ChipInput has a text field that can submit a form. |
| [PasswordToggleFieldInput](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard. Only PasswordToggleFieldInput has a text field that can suggest entries. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can react to focus. Only Field has a text field that can carry a label and set how many lines it shows. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, react to focus, change a value and hold a value. | Only InputField has a text field that can carry a label, respond to keys and be read-only. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can react to focus, change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard. Only NzCronExpressionInput has a text field that can work in a form and be disabled. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard and react to focus. |
