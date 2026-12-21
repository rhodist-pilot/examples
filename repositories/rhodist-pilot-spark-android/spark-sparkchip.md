---
name: SparkChip
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 85.76
findings:
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - semantic elements
  - simple functions
  - small files
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkChip"]{0.8333, 1.0000, 0.8333, 0.8750, 0.8923, 0.0000, 0.8083, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **File size.** The component is 1248 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: containerColor, contentColor. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["SparkChip"]
  c --> u0["Chip"]
```

**Components built on SparkChip**

- [Chip](spark-chip.md)

## Similarity

```mermaid
quadrantChart
    title SparkChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkChip: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonContainerView: [0.30, 0.41]
    ChipOutlined: [0.30, 0.49]
    ChipTinted: [0.30, 0.49]
    ButtonView: [0.27, 0.17]
    IconButtonView: [0.27, 0.21]
    ImgCrop: [0.25, 0.24]
    Button: [0.24, 0.33]
    ChipDashed: [0.23, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ChipOutlined](spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ChipTinted](spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled and be pressed. | Only this one can show content. Only ButtonView can appear only sometimes. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled and be pressed. | Only this one can show content. Only IconButtonView can appear only sometimes. Not found in this one: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled, be pressed and show content. | Only ImgCrop can appear only sometimes, and has a button in a region. Not found in either: what it is for. |
| [Button](../compose-material3/material3-button.md) | material3 | Jetpack Compose | 75.5 | Both can be disabled, be pressed and show content. | Not found in either: what it is for. |
| [ChipDashed](spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both can be disabled, be pressed and show content. | Only ChipDashed has a button that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
