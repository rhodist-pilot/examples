---
name: Field
repository: rhodist-pilot/known-components
source: feature-compose-merge/acme-field/src/main/kotlin/com/acme/design/Field.kt
framework: Jetpack Compose
written or installed: written
owner: none
score: 74.13
findings:
  - changelog
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - form field name
  - state coverage
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - ColorPreview
  - ShakeErrorExample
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Field"]{0.7500, 1.0000, 0.9286, 0.5000, 0.0000, 1.0000, 1.0000, 1.0000, 0.6667, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPreview: [0.77, 0.36]
    ShakeErrorExample: [0.77, 0.14]
    Input: [0.72, 0.23]
    TextFieldMandatoryWithHelper: [0.72, 0.19]
    TextFieldUIView: [0.72, 0.51]
    TextFieldWithCounter: [0.72, 0.19]
    TextFieldWithState: [0.72, 0.19]
    TextEditorUIView: [0.71, 0.37]
```

The most similar is ColorPreview. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text that can show content. |
| [ShakeErrorExample](../rhodist-pilot-spark-android/spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text that can show content. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can show content. |
| [TextFieldMandatoryWithHelper](../rhodist-pilot-spark-android/spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can show content. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can show content. |
| [TextFieldWithCounter](../rhodist-pilot-spark-android/spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can show content. |
| [TextFieldWithState](../rhodist-pilot-spark-android/spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has text that can show content. |
| [TextEditorUIView](../rhodist-pilot-spark-ios/spark-texteditoruiview.md) | Spark | UIKit | 66.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has text that can show content. Only TextEditorUIView has text in a text field. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
