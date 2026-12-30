---
name: TextFieldWithPrefixSuffixButton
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

# TextFieldWithPrefixSuffixButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldWithPrefixSuffixButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldWithPrefixSuffixButton"]{0.6923, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3000, 1.0000}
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
  p0["TextFieldText"] --> c["TextFieldWithPrefixSuffixButton"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldWithPrefixSuffixButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldWithPrefixSuffixButton: [0.93, 0.50] radius: 8, color: #1a7f37
    TextEditorUIView: [0.61, 0.68]
    Field: [0.60, 0.81]
    ColorPreview: [0.54, 0.67]
    ShakeErrorExample: [0.54, 0.45]
    Input: [0.54, 0.54]
    TextFieldMandatoryWithHelper: [0.54, 0.50]
    TextFieldUIView: [0.54, 0.82]
    TextFieldWithCounter: [0.54, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextEditorUIView](../rhodist-pilot-spark-ios/spark-texteditoruiview.md) | Spark | UIKit | 66.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text in a text field. | Only this one has text that can set how many lines it shows and show content. |
| [Field](../rhodist-pilot-known-components/acme-field-field.md) | acme-field | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can change a value and hold a value, and have text that can show content. | Only this one has text that can set how many lines it shows, and has text in a text field. Only Field has text. |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. Only ColorPreview has text. |
| [ShakeErrorExample](spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. Only ShakeErrorExample has text. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. |
| [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. |
| [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can set how many lines it shows and show content, and has text in a text field. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
