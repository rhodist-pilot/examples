---
name: ShakeErrorExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 52.32
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - form integration
  - small files
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - ColorPreview
  - Field
  - Input
  - TextEditorUIView
  - TextFieldMandatoryWithHelper
  - TextFieldUIView
  - TextFieldWithCounter
  - TextFieldWithState
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ShakeErrorExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ShakeErrorExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ShakeErrorExample"]{0.6923, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 0.9064, 1.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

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

#### Code Quality

- **File size.** The component is 637 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ShakeErrorExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ShakeErrorExample: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPreview: [0.85, 0.72]
    Input: [0.80, 0.59]
    TextFieldMandatoryWithHelper: [0.80, 0.55]
    TextFieldUIView: [0.80, 0.88]
    TextFieldWithCounter: [0.80, 0.55]
    TextFieldWithState: [0.80, 0.55]
    TextEditorUIView: [0.79, 0.74]
    Field: [0.77, 0.86]
```

The most similar is ColorPreview. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | — |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text. |
| [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text. |
| [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text. |
| [TextFieldWithState](spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text. |
| [TextEditorUIView](../rhodist-pilot-spark-ios/spark-texteditoruiview.md) | Spark | UIKit | 66.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text. Only TextEditorUIView has text in a text field. |
| [Field](../rhodist-pilot-known-components/acme-field-field.md) | acme-field | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only Field has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
