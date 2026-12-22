---
name: ConfigedCheckbox
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 68.73
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - input documentation
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - CheckboxLabelled
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ConfigedCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfigedCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ConfigedCheckbox"]{0.7500, 1.0000, 1.0000, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, label, onClick, state, isEnabled. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CheckboxLabelled"] --> c["ConfigedCheckbox"]
  c --> u0["CheckboxSample"]
```

**Components built on ConfigedCheckbox**

- [CheckboxSample](spark-catalog-checkboxsample.md)

## Similarity

```mermaid
quadrantChart
    title ConfigedCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfigedCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxLabelled: [0.80, 0.83]
    CheckboxStates: [0.69, 0.63]
    LabeledCheckboxGroupExample: [0.69, 0.38]
    LabeledCheckboxGroupVerticalExample: [0.69, 0.39]
    Checkbox · material3: [0.63, 0.75]
    Checkbox · spark: [0.63, 0.90]
    SparkCheckbox: [0.63, 0.72]
    Standalone: [0.63, 0.89]
```

The most similar is CheckboxLabelled. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxLabelled](spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both are checkboxes. Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one can appear only sometimes, and has text. |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one can appear only sometimes. Not found in CheckboxStates: what it is for. |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one can appear only sometimes. Not found in LabeledCheckboxGroupExample: what it is for. |
| [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) | spark-catalog | Jetpack Compose | 62.3 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one can appear only sometimes. Not found in LabeledCheckboxGroupVerticalExample: what it is for. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can appear only sometimes, has a checkbox that can be marked invalid, and has text that can show content. |
| [Checkbox · spark](spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can appear only sometimes, has a checkbox that can be marked invalid, and has text that can show content. |
| [SparkCheckbox](spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can appear only sometimes, has a checkbox that can be marked invalid, and has text that can show content. |
| [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can appear only sometimes, has a checkbox that can be marked invalid, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
