---
name: CloseIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.7
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - simple functions
  - small files
  - style overrides
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CloseIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CloseIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CloseIconButton"]{1.0000, 1.0000, 0.8000, 0.5000, 0.8923, 0.0000, 0.8083, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClose, enabled, onCloseLabel. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **File size.** The component is 1248 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["CloseIconButton"]
```

## Similarity

```mermaid
quadrantChart
    title CloseIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CloseIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton · spark: [0.53, 0.51]
    InputStepperButton: [0.53, 0.41]
    PreviewFileClearButton: [0.53, 0.43]
    ConfiguredPopover: [0.47, 0.17]
    IconButton · spark: [0.36, 0.52]
    ActiveIcon: [0.36, 0.27]
    AppIcon: [0.36, 0.03]
    AspectRatioDemo: [0.36, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) | spark | Jetpack Compose | 81.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [InputStepperButton](spark-inputstepperbutton.md) | spark | Jetpack Compose | 75.3 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [PreviewFileClearButton](spark-previewfileclearbutton.md) | spark | Jetpack Compose | 76.4 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [ConfiguredPopover](spark-catalog-configuredpopover.md) | spark-catalog | Jetpack Compose | 61.0 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only ConfiguredPopover can appear only sometimes, and has text in a tooltip and a tooltip. Not found in either: what it is for. |
| [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one has an image that can be disabled. Not found in either: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one has an image that can be disabled and be pressed. Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Only this one has an image that can be disabled and be pressed. Not found in this one: what it is for. |
| [AspectRatioDemo](../rhodist-pilot-bits-ui/docs-aspectratiodemo.md) | docs | Svelte | 66.0 | Both have an image that can show an image or media and carry a label. | Only this one has an image that can be disabled and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
