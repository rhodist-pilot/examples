---
name: TextFieldAddonsUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 73.46
findings:
  - accessibility tests
  - boolean input hygiene
  - button name
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - input defaults
  - input documentation
  - interaction tests
  - style overrides
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldAddonsUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldAddonsUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextFieldAddonsUIView"]{0.7500, 0.6578, 0.6667, 0.5143, 0.4154, 1.0000, 1.0000, 1.0000, 0.6000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: isEnabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isEnabled / isReadOnly. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["TextFieldUIView"] --> c["TextFieldAddonsUIView"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldAddonsUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldAddonsUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithButton: [0.55, 0.16]
    Input: [0.41, 0.24]
    TextFieldMandatoryWithHelper: [0.41, 0.20]
    TextFieldUIView: [0.41, 0.53]
    TextFieldWithCounter: [0.41, 0.20]
    TextFieldWithState: [0.41, 0.20]
    FocusSentinel: [0.41, 0.52]
    TabGroup: [0.41, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithButton](../rhodist-pilot-spark-android/spark-catalog-textfieldwithbutton.md) | spark-catalog | Jetpack Compose | 52.8 | Both have a text field that can change a value and hold a value, and have a button that can be pressed. | This one is a button and TextFieldWithButton is a text field. Only this one can be hidden, and has a text field in a button. Only TextFieldWithButton has a button in a text field. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both have a text field that can change a value and hold a value. | This one is a button and Input is a text field. Only this one can be hidden, has a button that can be pressed, and has a text field in a button. |
| [TextFieldMandatoryWithHelper](../rhodist-pilot-spark-android/spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both have a text field that can change a value and hold a value. | This one is a button and TextFieldMandatoryWithHelper is a text field. Only this one can be hidden, has a button that can be pressed, and has a text field in a button. |
| [TextFieldUIView](spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both have a text field that can change a value and hold a value. | This one is a button and TextFieldUIView is a text field. Only this one can be hidden, has a button that can be pressed, and has a text field in a button. |
| [TextFieldWithCounter](../rhodist-pilot-spark-android/spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both have a text field that can change a value and hold a value. | This one is a button and TextFieldWithCounter is a text field. Only this one can be hidden, has a button that can be pressed, and has a text field in a button. |
| [TextFieldWithState](../rhodist-pilot-spark-android/spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both have a text field that can change a value and hold a value. | This one is a button and TextFieldWithState is a text field. Only this one can be hidden, has a button that can be pressed, and has a text field in a button. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one has a text field that can change a value and hold a value. Only FocusSentinel can appear only sometimes and show content. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one has a text field that can change a value and hold a value. Only TabGroup can appear only sometimes and show content. Not found in TabGroup: what it is made of. |
