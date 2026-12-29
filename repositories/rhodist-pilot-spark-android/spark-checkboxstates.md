---
name: CheckboxStates
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 76.58
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CheckboxStates

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxStates
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxStates"]{1.0000, 1.0000, 0.7500, 0.4375, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: isError. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CheckboxLabelled"] --> c["CheckboxStates"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxStates
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxStates: [0.93, 0.50] radius: 8, color: #1a7f37
    LabeledCheckboxGroupExample: [0.70, 0.25]
    LabeledCheckboxGroupVerticalExample: [0.70, 0.26]
    ConfigedCheckbox: [0.69, 0.37]
    CheckboxLabelled: [0.66, 0.70]
    Checkbox · material3: [0.51, 0.62]
    Checkbox · spark: [0.51, 0.77]
    SparkCheckbox: [0.51, 0.58]
    Standalone: [0.51, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Not found in either: what it is for. |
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
