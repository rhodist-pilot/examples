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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Code Quality

- **File size.** The component is 445 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField · SparkDemo: [0.62, 0.85]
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
| [TextField · SparkDemo](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can submit a form. Only TextField · SparkDemo has a text field that can react to focus. |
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
