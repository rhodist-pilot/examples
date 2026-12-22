---
name: LabeledCheckboxGroupVerticalExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 62.27
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - spacing tokens
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LabeledCheckboxGroupVerticalExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LabeledCheckboxGroupVerticalExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["LabeledCheckboxGroupVerticalExample"]{1.0000, 0.6291, 0.7000, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.7778, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: labels. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CheckboxLabelled"] --> c["LabeledCheckboxGroupVerticalExample"]
  p1["VerticalSpacer"] --> c
  c --> u0["LabeledCheckboxGroupExample"]
```

**Components built on LabeledCheckboxGroupVerticalExample**

- [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md)

## Similarity

```mermaid
quadrantChart
    title LabeledCheckboxGroupVerticalExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LabeledCheckboxGroupVerticalExample: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxStates: [0.70, 0.74]
    LabeledCheckboxGroupExample: [0.70, 0.49]
    ConfigedCheckbox: [0.69, 0.61]
    CheckboxLabelled: [0.66, 0.94]
    Checkbox · material3: [0.51, 0.85]
    Checkbox · spark: [0.51, 0.97]
    SparkCheckbox: [0.51, 0.82]
    Standalone: [0.51, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Not found in either: what it is for. |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Not found in either: what it is for. |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only ConfigedCheckbox can appear only sometimes. Not found in this one: what it is for. |
| [CheckboxLabelled](spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has text. Not found in this one: what it is for. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [Checkbox · spark](spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [SparkCheckbox](spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |
| [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can be marked invalid, and has text and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
