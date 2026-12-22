---
name: InputStepperButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 75.34
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - semantic elements
  - simple functions
  - small files
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# InputStepperButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputStepperButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["InputStepperButton"]{0.8125, 1.0000, 0.9286, 0.3750, 0.8923, 0.0000, 0.9228, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: sparkIcon, contentDescription, enabled, containerColor, onClick, modifier. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 308 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RepeatOnLongPress"] --> c["InputStepperButton"]
  c --> u0["SparkStepperInput"]
```

**Components built on InputStepperButton**

- [SparkStepperInput](spark-sparkstepperinput.md)

## Similarity

```mermaid
quadrantChart
    title InputStepperButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputStepperButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIconButton: [0.53, 0.59]
    TextFieldIconButton: [0.53, 0.70]
    BaseSparkButton: [0.47, 0.65]
    IconButton: [0.45, 0.60]
    PreviewFileClearButton: [0.45, 0.52]
    IconButtonWithTooltip: [0.45, 0.40]
    UpNavigationIcon: [0.44, 0.58]
    ButtonContrast: [0.44, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIconButton](spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) | spark | Jetpack Compose | 80.7 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [TextFieldIconButton](spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only BaseSparkButton can appear only sometimes, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) | spark | Jetpack Compose | 81.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [PreviewFileClearButton](spark-previewfileclearbutton.md) | spark | Jetpack Compose | 76.4 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [IconButtonWithTooltip](../compose-material3/material3-iconbuttonwithtooltip.md) | material3 | Jetpack Compose | 69.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only IconButtonWithTooltip has text that can show content, and has text in a tooltip. Not found in either: what it is for. |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one can be disabled. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only ButtonContrast can appear only sometimes, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
