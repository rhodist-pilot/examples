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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: value, contentDescription. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField · SparkDemo: [0.58, 0.61]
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
| [TextField · SparkDemo](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only TextField · SparkDemo has a text field that can react to focus. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only RangeFields has a text field that can show a hint. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only TextFieldConfigurationItemView can appear only sometimes, and has a text field that can show a hint. |
| [ChipInput](../rhodist-pilot-spark-android/spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can carry a label and set how many lines it shows. Only ChipInput has a text field that can submit a form. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can set how many lines it shows. Only InputField has a text field that can respond to keys, react to focus and be read-only. |
| [MultilineTextField](../rhodist-pilot-spark-android/spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only MultilineTextField has a text field that can submit a form, be read-only and be disabled. |
| [SparkTextField](../rhodist-pilot-spark-android/spark-sparktextfield.md) | spark | Jetpack Compose | 77.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only SparkTextField has a text field that can submit a form, be read-only and be disabled. |
| [TextField · spark](../rhodist-pilot-spark-android/spark-textfield.md) | spark | Jetpack Compose | 85.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a label. Only TextField · spark has a text field that can submit a form, be read-only and be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
