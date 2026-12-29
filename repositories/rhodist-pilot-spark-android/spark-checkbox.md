---
name: Checkbox
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 92.58
findings:
  - composed content
  - edge case coverage
  - few runtime dependencies
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Checkbox · material3
  - SparkCheckbox
  - Standalone
  - TriStateCheckbox
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Checkbox"]{1.0000, 1.0000, 1.0000, 0.8750, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkCheckbox"] --> c["Checkbox"]
```

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox · material3: [0.88, 0.35]
    SparkCheckbox: [0.88, 0.32]
    Standalone: [0.88, 0.50]
    TriStateCheckbox: [0.88, 0.34]
    CheckboxLabelled: [0.69, 0.44]
    Checkbox · acme/react: [0.68, 0.04]
    ConfigedCheckbox: [0.63, 0.10]
    CheckboxTrigger: [0.58, 0.08]
```

The most similar is Checkbox · material3. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | — |
| [SparkCheckbox](spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | — |
| [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | — |
| [TriStateCheckbox](../compose-material3/material3-tristatecheckbox.md) | material3 | Jetpack Compose | 83.0 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | — |
| [CheckboxLabelled](spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only CheckboxLabelled can show content, has a checkbox that can be marked invalid, and has room for content. |
| [Checkbox · @acme/react](../rhodist-pilot-acme-design-system/acme-react-checkbox.md) | @acme/react | React | 64.8 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has a checkbox that can be pressed. Only Checkbox · @acme/react has text that can show content. |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only ConfigedCheckbox can appear only sometimes, has a checkbox that can be marked invalid, and has text that can show content. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only CheckboxTrigger has a checkbox that can show content, be required and respond to keys. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
