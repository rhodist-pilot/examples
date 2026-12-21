---
name: IconButtonImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/IconButton.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.48
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - no dead code
  - semantic elements
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# IconButtonImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButtonImpl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["IconButtonImpl"]{0.7500, 1.0000, 0.9000, 0.0000, 0.4286, 0.6167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, onClick, enabled, shape, colors, interactionSource, content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Dead code.** Remove the 16 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **File size.** The component is 1067 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["IconButtonImpl"]
```

## Similarity

```mermaid
quadrantChart
    title IconButtonImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButtonImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonContainerView: [0.31, 0.60]
    ChipOutlined: [0.31, 0.67]
    ChipTinted: [0.31, 0.67]
    ButtonView: [0.28, 0.35]
    IconButtonView: [0.28, 0.40]
    ImgCrop: [0.24, 0.43]
    Button: [0.23, 0.52]
    SparkChip: [0.23, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both can be disabled and be pressed. | Not found in this one: what it is for. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Not found in this one: what it is for. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled and be pressed. | Only ButtonView can appear only sometimes. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled and be pressed. | Only IconButtonView can appear only sometimes. Not found in this one: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled and be pressed. | Only ImgCrop can appear only sometimes and show content, and has a button in a region. Not found in either: what it is for. |
| [Button](material3-button.md) | material3 | Jetpack Compose | 75.5 | Both can be disabled and be pressed. | Only Button can show content. Not found in either: what it is for. |
| [SparkChip](../rhodist-pilot-spark-android/spark-sparkchip.md) | spark | Jetpack Compose | 85.8 | Both can be disabled and be pressed. | Only SparkChip can show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
