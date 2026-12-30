---
name: ChipInput
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 58.31
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - loading state handling
  - small files
  - style overrides
  - test existence
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ChipInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ChipInput"]{0.6923, 1.0000, 0.5000, 0.6667, 0.0000, 0.0000, 0.9597, 1.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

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

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **File size.** The component is 445 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField · SparkDemo: [0.62, 0.89]
    RangeFields: [0.61, 0.47]
    TextFieldConfigurationItemView: [0.60, 0.86]
    Field: [0.56, 0.74]
    MultilineTextField: [0.55, 0.93]
    SparkTextField: [0.55, 0.82]
    TextField · spark: [0.55, 0.95]
    Input: [0.52, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextField · SparkDemo](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 81.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can submit a form. Only TextField · SparkDemo has a text field that can react to focus. |
| [RangeFields](spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can submit a form. Only RangeFields has a text field that can show a hint. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can submit a form. Only TextFieldConfigurationItemView can appear only sometimes, and has a text field that can show a hint. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can submit a form. Only Field has a text field that can carry a label and set how many lines it shows. |
| [MultilineTextField](spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, change a value and hold a value. | Only MultilineTextField has a text field that can set how many lines it shows, be read-only and be disabled. |
| [SparkTextField](spark-sparktextfield.md) | spark | Jetpack Compose | 77.5 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, change a value and hold a value. | Only SparkTextField has a text field that can set how many lines it shows, be read-only and be disabled. |
| [TextField · spark](spark-textfield.md) | spark | Jetpack Compose | 85.5 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, change a value and hold a value. | Only TextField · spark has a text field that can set how many lines it shows, be read-only and be disabled. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can submit a form and ask for a kind of keyboard. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
