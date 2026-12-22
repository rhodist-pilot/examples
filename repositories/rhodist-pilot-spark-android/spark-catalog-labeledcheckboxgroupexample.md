---
name: LabeledCheckboxGroupExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 61.5
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LabeledCheckboxGroupExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LabeledCheckboxGroupExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["LabeledCheckboxGroupExample"]{1.0000, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["LabeledCheckboxGroupHorizontalExample"] --> c["LabeledCheckboxGroupExample"]
  p1["LabeledCheckboxGroupVerticalExample"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LabeledCheckboxGroupExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LabeledCheckboxGroupExample: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxStates: [0.70, 0.75]
    LabeledCheckboxGroupVerticalExample: [0.70, 0.51]
    ConfigedCheckbox: [0.69, 0.62]
    CheckboxLabelled: [0.66, 0.96]
    Checkbox · material3: [0.51, 0.87]
    Checkbox · spark: [0.51, 0.97]
    SparkCheckbox: [0.51, 0.84]
    Standalone: [0.51, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Not found in either: what it is for. |
| [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) | spark-catalog | Jetpack Compose | 62.3 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Not found in either: what it is for. |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only ConfigedCheckbox can appear only sometimes. Not found in this one: what it is for. |
| [CheckboxLabelled](spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has text. Not found in this one: what it is for. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [Checkbox · spark](spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [SparkCheckbox](spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
