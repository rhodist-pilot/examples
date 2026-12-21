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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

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

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: min, max, onMinChange, onMaxChange, snackbarState, coroutineScope. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **File size.** The component is 399 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
