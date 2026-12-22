---
name: TextFieldMandatoryWithHelper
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
very similar components:
  - ColorPreview
  - ComboboxInput
  - Input
  - ShakeErrorExample
  - TextEditorUIView
  - TextFieldUIView
  - TextFieldWithCounter
  - TextFieldWithState
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TextFieldMandatoryWithHelper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldMandatoryWithHelper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldMandatoryWithHelper"]{0.6923, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3000, 1.0000}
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

## Similarity

```mermaid
quadrantChart
    title TextFieldMandatoryWithHelper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldMandatoryWithHelper: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.84, 0.54]
    TextFieldUIView: [0.84, 0.82]
    TextFieldWithCounter: [0.84, 0.50]
    TextFieldWithState: [0.84, 0.50]
    ColorPreview: [0.80, 0.67]
    ShakeErrorExample: [0.80, 0.45]
    TextEditorUIView: [0.78, 0.68]
    ComboboxInput: [0.78, 0.74]
```

The most similar is Input. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | — |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | — |
| [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | — |
| [TextFieldWithState](spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | — |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only ColorPreview has text. |
| [ShakeErrorExample](spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value. | Only ShakeErrorExample has text. |
| [TextEditorUIView](../rhodist-pilot-spark-ios/spark-texteditoruiview.md) | Spark | UIKit | 66.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only TextEditorUIView has text in a text field. |
| [ComboboxInput](../rhodist-pilot-bits-ui/bits-ui-comboboxinput.md) | bits-ui | Svelte | 69.9 | Both are text fields. Both have a text field that can change a value and hold a value. | Only ComboboxInput can appear only sometimes and show content, and has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
