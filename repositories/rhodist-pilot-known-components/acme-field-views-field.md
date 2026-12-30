---
name: Field
repository: rhodist-pilot/known-components
source: feature-views-label/acme-field-views/src/main/kotlin/com/acme/design/Field.kt
framework: Android Views
written or installed: written
owner: none
score: 72.73
findings:
  - changelog
  - edge case coverage
  - form integration
  - input defaults
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Field

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Field
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["Field"]{1.0000, 1.0000, 0.4000, 0.5000, 0.0000, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, contentDescription. Add a type to each one. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField · SparkDemo: [0.58, 0.65]
    RangeFields: [0.57, 0.23]
    TextFieldConfigurationItemView: [0.57, 0.62]
    ChipInput: [0.56, 0.26]
    InputField: [0.54, 0.66]
    MultilineTextField: [0.49, 0.69]
    SparkTextField: [0.49, 0.58]
    TextField · spark: [0.49, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextField · SparkDemo](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 81.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only TextField · SparkDemo has a text field that can react to focus. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only RangeFields has a text field that can show a hint. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only TextFieldConfigurationItemView can appear only sometimes, and has a text field that can show a hint. |
| [ChipInput](../rhodist-pilot-spark-android/spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only ChipInput has a text field that can submit a form. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can set how many lines it shows. Only InputField has a text field that can respond to keys, react to focus and be read-only. |
| [MultilineTextField](../rhodist-pilot-spark-android/spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only MultilineTextField has a text field that can submit a form, be read-only and be disabled. |
| [SparkTextField](../rhodist-pilot-spark-android/spark-sparktextfield.md) | spark | Jetpack Compose | 77.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only SparkTextField has a text field that can submit a form, be read-only and be disabled. |
| [TextField · spark](../rhodist-pilot-spark-android/spark-textfield.md) | spark | Jetpack Compose | 85.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only TextField · spark has a text field that can submit a form, be read-only and be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
