---
name: RangeFields
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/stepper/StepperConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 56.74
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - input documentation
  - loading state handling
  - locale aware formatting
  - small files
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - TextFieldConfigurationItemView
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RangeFields

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RangeFields
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RangeFields"]{0.6923, 1.0000, 0.8000, 0.4375, 0.0000, 0.0000, 0.9725, 1.0000, 0.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: min, max, onMinChange, onMaxChange, snackbarState, coroutineScope. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **File size.** The component is 399 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title RangeFields
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RangeFields: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldConfigurationItemView: [0.86, 0.89]
    TextField: [0.64, 0.88]
    ChipInput: [0.61, 0.53]
    Field: [0.57, 0.77]
    Input: [0.54, 0.52]
    TextFieldMandatoryWithHelper: [0.54, 0.48]
    TextFieldUIView: [0.54, 0.80]
    TextFieldWithCounter: [0.54, 0.48]
```

The most similar is TextFieldConfigurationItemView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, show a hint, change a value and hold a value. | Only TextFieldConfigurationItemView can appear only sometimes. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can show a hint. Only TextField has a text field that can react to focus. |
| [ChipInput](spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can show a hint. Only ChipInput has a text field that can submit a form. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can show a hint. Only Field has a text field that can carry a label and set how many lines it shows. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard and show a hint. |
| [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard and show a hint. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard and show a hint. |
| [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can ask for a kind of keyboard and show a hint. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
