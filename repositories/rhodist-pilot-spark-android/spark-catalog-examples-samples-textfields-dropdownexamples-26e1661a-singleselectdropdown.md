---
name: SingleSelectDropdown
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/DropdownExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 56.17
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Dropdown
  - DropdownEnum
  - MultiChoiceDropdown
  - MultiSelectDropdown
  - SingleChoiceDropdown
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SingleSelectDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SingleSelectDropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SingleSelectDropdown"]{1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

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
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SingleChoiceDropdown"] --> c["SingleSelectDropdown"]
```

## Similarity

```mermaid
quadrantChart
    title SingleSelectDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SingleSelectDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownEnum: [0.91, 0.59]
    SingleChoiceDropdown: [0.91, 0.82]
    Dropdown: [0.79, 0.82]
    MultiChoiceDropdown: [0.76, 0.81]
    MultiSelectDropdown: [0.76, 0.50]
    SelectTextField: [0.69, 0.96]
    SliderSample: [0.43, 0.49]
    TextFieldCommonConfigurationView: [0.38, 0.97]
```

The most similar is DropdownEnum. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | — |
| [SingleChoiceDropdown](spark-singlechoicedropdown.md) | spark | Jetpack Compose | 75.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | — |
| [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [MultiChoiceDropdown](spark-multichoicedropdown.md) | spark | Jetpack Compose | 74.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in MultiChoiceDropdown: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in MultiSelectDropdown: what it is for. |
| [SelectTextField](spark-selecttextfield.md) | spark | Jetpack Compose | 84.0 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only SelectTextField has a text field that can submit a form, and has a menu that can open and close and show content. |
| [SliderSample](spark-catalog-slidersample.md) | spark-catalog | Jetpack Compose | 55.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a combo box and SliderSample is a slider. Only SliderSample has a slider that can be disabled and move in steps, and has a switch that can be disabled. |
| [TextFieldCommonConfigurationView](../rhodist-pilot-spark-ios/sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a text field that can show a hint and change a value. | Only this one has a combo box that can open and close, and has a text field that can show content and be read-only. Only TextFieldCommonConfigurationView has a text field that can ask for a kind of keyboard, and has a switch that can change a value and be on or off. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
