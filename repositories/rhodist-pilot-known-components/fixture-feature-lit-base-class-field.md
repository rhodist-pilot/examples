---
name: Field
repository: rhodist-pilot/known-components
source: feature-lit-base-class/src/Field/field.component.ts
framework: Lit
written or installed: written
owner: none
score: 88.66
findings:
  - edge case coverage
  - form integration
  - import hygiene
  - labels from page
  - text overflow handling
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Field

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Field
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Field"]{0.8636, 1.0000, 0.6000, 1.0000, 0.8000, 1.0000, 0.9167, 1.0000, 0.7778, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: label, placeholder, validationMessage, value. Add a type to each one. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Input: [0.67, 0.35]
    TextField: [0.54, 0.44]
    DateInputTextField: [0.51, 0.26]
    FormControl: [0.50, 0.28]
    Input: [0.49, 0.37]
    NzCronExpressionInput: [0.48, 0.15]
    SparkTextEditor: [0.46, 0.41]
    WaTextarea: [0.46, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, react to focus and show a hint. | Only this one has room for content. Only Combobox.Input has a text field that can be pressed, carry a label and respond to keys. |
| [TextField](../rhodist-pilot-acme-design-system/acme-react-textfield.md) | @acme/react | React | 85.1 | Both are text fields. Both have a text field that can carry a description, be marked invalid, be disabled and change a value. | Only this one has a text field that can react to focus and show a hint, and has room for content. Only TextField has an alert that can show content, has a text field that can be required, and has text that can be hidden. |
| [DateInputTextField](../compose-material3/material3-dateinputtextfield.md) | material3 | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can carry a description, be marked invalid, show a hint and change a value. | Only this one has a text field that can react to focus and be disabled, and has text that can show content. Only DateInputTextField has a text field that can ask for a kind of keyboard, show content and set how many lines it shows. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can carry a description, be marked invalid, change a value and hold a value. | Only this one has a text field that can react to focus, show a hint and be disabled. Only FormControl has a text field that can carry a label and work in a form. |
| [Input](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, be disabled and change a value. | Only this one has a text field that can react to focus and show a hint, and has text that can show content. Only Input has a text field that can work in a form, be required and respond to keys. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can react to focus, be disabled, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show a hint. Only NzCronExpressionInput has a text field that can work in a form. |
| [SparkTextEditor](../rhodist-pilot-spark-ios/sparkcomponenttextinput-sparktexteditor.md) | SparkComponentTextInput | SwiftUI | 83.2 | Both are text fields. Both have a text field that can react to focus, be disabled, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show a hint. Only SparkTextEditor has a text field that can carry a label and be hidden. |
| [WaTextarea](../rhodist-pilot-webawesome/awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both have a text field that can carry a description, react to focus, show a hint and be disabled. | Only this one has a text field that can be marked invalid. Only WaTextarea has a text field that can carry a label, work in a form and be required. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
