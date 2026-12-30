---
name: SparkTextField
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 77.51
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - locale aware formatting
  - simple functions
  - small files
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - MultilineTextField
  - TextField
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkTextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkTextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkTextField"]{1.0000, 1.0000, 0.7292, 0.3750, 0.8923, 0.0000, 0.6792, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, onValueChange, enabled, readOnly, required, label, placeholder, helper, counter, leadingContent, trailingContent, state, stateMessage, visualTransformation, keyboardOptions, keyboardActions, singleLine, maxLines, minLines, modifier, shape, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 1595 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: leadingContent (slot), trailingContent (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["SparkTextField"]
  p1["Label"] --> c
  p2["OutlinedBorderContainerBox"] --> c
  p3["PlaceHolder"] --> c
  p4["SparkDecorationBox"] --> c
  c --> u0["MultilineTextField"]
  c --> u1["TextField"]
```

**Components built on SparkTextField**

- [MultilineTextField](spark-multilinetextfield.md)
- [TextField](spark-textfield.md)

## Similarity

```mermaid
quadrantChart
    title SparkTextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    MultilineTextField: [0.91, 0.61]
    TextField: [0.91, 0.63]
    ChipInput: [0.55, 0.18]
    DateInputTextField: [0.52, 0.44]
    Field: [0.49, 0.42]
    InputField: [0.47, 0.58]
    TextFieldWithPrefixSuffixButton: [0.45, 0.13]
    Input: [0.43, 0.64]
```

The most similar is MultilineTextField. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultilineTextField](spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, set how many lines it shows and be read-only. | — |
| [TextField](spark-textfield.md) | spark | Jetpack Compose | 85.5 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, set how many lines it shows and be read-only. | — |
| [ChipInput](spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can set how many lines it shows, be read-only and be disabled. |
| [DateInputTextField](../compose-material3/material3-dateinputtextfield.md) | material3 | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can submit a form, be read-only and be disabled. Only DateInputTextField has a text field that can carry a description, be marked invalid and show content. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can submit a form, be read-only and be disabled. Only Field has a text field that can carry a label. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, be read-only, be disabled and change a value. | Only this one has a text field that can submit a form and set how many lines it shows, and has text that can show content. Only InputField has a text field that can carry a label, respond to keys and react to focus. |
| [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both can set how many lines it shows, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a text field that can submit a form, ask for a kind of keyboard and set how many lines it shows. Only TextFieldWithPrefixSuffixButton has text that can set how many lines it shows. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has a text field that can submit a form, ask for a kind of keyboard and set how many lines it shows. Only Input can be pressed, and has an image that can show an image or media and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
