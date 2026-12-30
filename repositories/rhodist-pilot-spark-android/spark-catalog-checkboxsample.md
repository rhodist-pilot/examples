---
name: CheckboxSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 61.32
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - form integration
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxSample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxSample"]{0.7500, 1.0000, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ButtonGroup"] --> c["CheckboxSample"]
  p1["ConfigedCheckbox"] --> c
  p2["SwitchLabelled"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CheckboxSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxSample: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithIconToggleButton: [0.43, 0.42]
    Field: [0.41, 0.96]
    ConfigedCheckbox: [0.40, 0.62]
    InputForm: [0.40, 0.89]
    CheckboxStates: [0.39, 0.75]
    LabeledCheckboxGroupExample: [0.39, 0.50]
    LabeledCheckboxGroupVerticalExample: [0.39, 0.52]
    Input: [0.39, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) | spark-catalog | Jetpack Compose | 56.5 | Both are text fields. Both have a switch that can be disabled, change a value and be on or off, and have a text field that can change a value. | Only this one has a checkbox that can be marked invalid, be disabled and be pressed. Only TextFieldWithIconToggleButton has an image that can show an image or media and carry a label, and has a switch in a text field. |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both can be marked invalid, and have a text field that can show a hint, change a value and hold a value. | Only this one has a checkbox that can be marked invalid and be disabled, and has a switch that can be disabled. Only Field has a text field that can carry a description, be marked invalid and react to focus. |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | This one is a text field and ConfigedCheckbox is a checkbox. Only this one has a switch that can be disabled, change a value and be on or off. |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a checkbox that can be marked invalid, and has a switch that can change a value and be on or off. Only InputForm has a text field that can be disabled, and has an image that can show an image or media and carry a label. |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in CheckboxStates: what it is for. |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in LabeledCheckboxGroupExample: what it is for. |
| [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) | spark-catalog | Jetpack Compose | 62.3 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in LabeledCheckboxGroupVerticalExample: what it is for. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a checkbox that can be marked invalid, and has a switch that can change a value and be on or off. Only Input has a text field that can be disabled, and has an image that can show an image or media and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
