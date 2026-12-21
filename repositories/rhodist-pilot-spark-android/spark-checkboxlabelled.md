---
name: CheckboxLabelled
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 88.81
findings:
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - input naming
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ConfigedCheckbox
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CheckboxLabelled

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxLabelled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CheckboxLabelled"]{0.7895, 1.0000, 0.9286, 0.8750, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SparkToggleLabelledContainer"] --> c["CheckboxLabelled"]
  c --> u0["CheckboxStates"]
  c --> u1["ConfigedCheckbox"]
  c --> u2["LabeledCheckboxGroupVerticalExample"]
```

**Components built on CheckboxLabelled**

- [CheckboxStates](spark-checkboxstates.md)
- [ConfigedCheckbox](spark-catalog-configedcheckbox.md)
- [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md)

## Similarity

```mermaid
quadrantChart
    title CheckboxLabelled
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxLabelled: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfigedCheckbox: [0.80, 0.17]
    Checkbox · material3: [0.69, 0.41]
    Checkbox · spark: [0.69, 0.56]
    SparkCheckbox: [0.69, 0.38]
    Standalone: [0.69, 0.56]
    TriStateCheckbox: [0.69, 0.40]
    CheckboxStates: [0.66, 0.30]
    LabeledCheckboxGroupExample: [0.66, 0.04]
```

The most similar is ConfigedCheckbox. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both are checkboxes. Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only ConfigedCheckbox can appear only sometimes, and has text. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can show content, has a checkbox that can be marked invalid, and has room for content. |
| [Checkbox · spark](spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can show content, has a checkbox that can be marked invalid, and has room for content. |
| [SparkCheckbox](spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can show content, has a checkbox that can be marked invalid, and has room for content. |
| [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can show content, has a checkbox that can be marked invalid, and has room for content. |
| [TriStateCheckbox](../compose-material3/material3-tristatecheckbox.md) | material3 | Jetpack Compose | 83.0 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one can show content, has a checkbox that can be marked invalid, and has room for content. |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only CheckboxStates has text. Not found in CheckboxStates: what it is for. |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only LabeledCheckboxGroupExample has text. Not found in LabeledCheckboxGroupExample: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
