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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, enabled, onCloseLabel. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **File size.** The component is 1248 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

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
