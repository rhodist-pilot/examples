---
name: PreviewFileClearButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 76.39
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - semantic elements
  - simple functions
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PreviewFileClearButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PreviewFileClearButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["PreviewFileClearButton"]{0.8125, 1.0000, 0.8000, 0.3750, 0.8923, 0.0000, 0.9625, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClear, enabled, contentDescription, clearIcon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PreviewFileClearButton"] --> u0["PreviewFile"]
```

**Components built on PreviewFileClearButton**

- [PreviewFile](spark-previewfile.md)

## Similarity

```mermaid
quadrantChart
    title PreviewFileClearButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PreviewFileClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIconButton: [0.53, 0.57]
    TextFieldIconButton: [0.53, 0.69]
    BaseSparkButton: [0.47, 0.63]
    IconButton: [0.45, 0.58]
    InputStepperButton: [0.45, 0.48]
    IconButtonWithTooltip: [0.45, 0.39]
    UpNavigationIcon: [0.44, 0.56]
    ButtonContrast: [0.44, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIconButton](spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) | spark | Jetpack Compose | 80.7 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [TextFieldIconButton](spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only BaseSparkButton can appear only sometimes, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) | spark | Jetpack Compose | 81.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [InputStepperButton](spark-inputstepperbutton.md) | spark | Jetpack Compose | 75.3 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [IconButtonWithTooltip](../compose-material3/material3-iconbuttonwithtooltip.md) | material3 | Jetpack Compose | 69.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only IconButtonWithTooltip has text that can show content, and has text in a tooltip. Not found in either: what it is for. |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one can be disabled. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only ButtonContrast can appear only sometimes, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
