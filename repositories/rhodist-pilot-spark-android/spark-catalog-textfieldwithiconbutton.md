---
name: TextFieldWithIconButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 55.55
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - form integration
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldWithIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldWithIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldWithIconButton"]{0.6923, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["TextFieldIconButton"] --> c["TextFieldWithIconButton"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldWithIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldWithIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithDropdown: [0.73, 0.54]
    Input: [0.65, 0.97]
    SparkStepperInput: [0.65, 0.79]
    InputForm: [0.64, 0.97]
    TextFieldWithIcon: [0.62, 0.50]
    ChipSuggestion: [0.61, 0.38]
    TextFieldWithButton: [0.57, 0.45]
    TextFieldView: [0.56, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a button that can be disabled. Only TextFieldWithDropdown can appear only sometimes, and has an image in a text field and text in a text field. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a button in a text field. Only Input has a text field that can be disabled, has text that can show content, and has text in a text field. |
| [SparkStepperInput](spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a button in a text field. Only SparkStepperInput has a text field that can be disabled, has text that can show content, and has text in a text field. |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a button in a text field. Only InputForm has a text field that can be disabled, has text that can show content, and has text in a text field. |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a button that can be disabled and be pressed, and has a button in a text field. Only TextFieldWithIcon has an image in a text field. |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a button that can be disabled, and has a button in a text field and an image in a button. Only ChipSuggestion has a text field that can react to focus, and has an image in a text field and a button. |
| [TextFieldWithButton](spark-catalog-textfieldwithbutton.md) | spark-catalog | Jetpack Compose | 52.8 | Both are text fields. Both have a text field that can change a value and hold a value, have a button that can be pressed, and have a button in a text field. | Only this one has an image that can show an image or media and carry a label, and has a button that can be disabled. |
| [TextFieldView](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a button that can be disabled, has an image that can carry a label, and has a button in a text field. Only TextFieldView can react to focus, has a text field that can show content, and has a button that can carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
