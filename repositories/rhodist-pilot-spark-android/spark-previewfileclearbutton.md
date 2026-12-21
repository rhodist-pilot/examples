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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClear, enabled, contentDescription, clearIcon. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
