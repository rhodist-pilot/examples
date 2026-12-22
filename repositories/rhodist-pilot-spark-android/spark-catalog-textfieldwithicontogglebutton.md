---
name: TextFieldWithIconToggleButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 56.53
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
rhodist version: source-28849daf2d67
---

# TextFieldWithIconToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldWithIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldWithIconToggleButton"]{0.7500, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["TextFieldIconToggleButton"] --> c["TextFieldWithIconToggleButton"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldWithIconToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldWithIconToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldIconToggleButton: [0.52, 0.97]
    TextFieldWithIcon: [0.52, 0.48]
    Input: [0.52, 0.97]
    SparkStepperInput: [0.52, 0.77]
    InputForm: [0.51, 0.97]
    TextFieldWithIconButton: [0.50, 0.48]
    TextFieldWithDropdown: [0.47, 0.53]
    ChipSuggestion: [0.44, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) | spark | Jetpack Compose | 87.2 | Both have a switch that can be disabled, change a value and be on or off, and have an image that can show an image or media. | This one is a text field and TextFieldIconToggleButton is a switch. Only this one has a text field that can change a value and hold a value, and has a switch in a text field. |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a switch that can be disabled, change a value and be on or off. Only TextFieldWithIcon has an image in a text field. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a switch that can change a value and be on or off, and has a switch in a text field. Only Input can be pressed, has a text field that can be disabled, and has text that can show content. |
| [SparkStepperInput](spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a switch that can change a value and be on or off, and has a switch in a text field. Only SparkStepperInput can be pressed, has a text field that can be disabled, and has text that can show content. |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a switch that can change a value and be on or off, and has a switch in a text field. Only InputForm can be pressed, has a text field that can be disabled, and has text that can show content. |
| [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a switch that can be disabled, change a value and be on or off. Only TextFieldWithIconButton has a button that can be disabled and be pressed, and has a button in a text field. |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a switch that can be disabled, change a value and be on or off. Only TextFieldWithDropdown has a button that can be pressed, and has a button in a text field and an image in a text field. |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a switch that can be disabled, change a value and be on or off. Only ChipSuggestion has a text field that can react to focus, has a button that can be pressed, and has an image in a text field. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
