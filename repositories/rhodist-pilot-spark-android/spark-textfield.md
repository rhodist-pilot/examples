---
name: TextField
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/TextField.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 85.55
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input naming
  - loading state handling
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - MultilineTextField
  - SparkTextField
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextField"]{1.0000, 1.0000, 0.7006, 0.6250, 0.8923, 0.3334, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: leadingContent (slot), trailingContent (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkTextField"] --> c["TextField"]
```

## Similarity

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    MultilineTextField: [0.91, 0.48]
    SparkTextField: [0.91, 0.37]
    ChipInput: [0.55, 0.05]
    DateInputTextField: [0.52, 0.31]
    Field: [0.49, 0.29]
    InputField: [0.47, 0.44]
    TextFieldWithPrefixSuffixButton: [0.45, 0.03]
    Input: [0.43, 0.51]
```

The most similar is MultilineTextField. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultilineTextField](spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, set how many lines it shows and be read-only. | — |
| [SparkTextField](spark-sparktextfield.md) | spark | Jetpack Compose | 77.5 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, set how many lines it shows and be read-only. | — |
| [ChipInput](spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field that can submit a form, ask for a kind of keyboard, change a value and hold a value. | Only this one has a text field that can set how many lines it shows, be read-only and be disabled. |
| [DateInputTextField](../compose-material3/material3-dateinputtextfield.md) | material3 | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can submit a form, be read-only and be disabled. Only DateInputTextField has a text field that can carry a description, be marked invalid and show content. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can submit a form, be read-only and be disabled. Only Field has a text field that can carry a label. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, be read-only, be disabled and change a value. | Only this one has a text field that can submit a form and set how many lines it shows, and has text that can show content. Only InputField has a text field that can carry a label, respond to keys and react to focus. |
| [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both can set how many lines it shows, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a text field that can submit a form, ask for a kind of keyboard and set how many lines it shows. Only TextFieldWithPrefixSuffixButton has text that can set how many lines it shows. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has a text field that can submit a form, ask for a kind of keyboard and set how many lines it shows. Only Input can be pressed, and has an image that can show an image or media and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
