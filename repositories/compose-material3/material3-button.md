---
name: Button
repository: compose/material3
source: commonMain/androidx/compose/material3/Button.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.48
findings:
  - component description
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - loading state handling
  - no dead code
  - semantic elements
  - simple functions
  - small files
  - spacing tokens
  - theme compatibility
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Button"]{0.8333, 0.6092, 0.8750, 0.5714, 0.5477, 0.7036, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 5 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 602 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProvideContentColorTextStyle"] --> c["Button"]
```

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonContainerView: [0.30, 0.58]
    ChipOutlined: [0.30, 0.66]
    ChipTinted: [0.30, 0.66]
    ButtonView: [0.27, 0.34]
    IconButtonView: [0.27, 0.38]
    ImgCrop: [0.25, 0.41]
    SparkChip: [0.24, 0.67]
    ChipDashed: [0.23, 0.73]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled and be pressed. | Only this one can show content. Only ButtonView can appear only sometimes. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled and be pressed. | Only this one can show content. Only IconButtonView can appear only sometimes. Not found in this one: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled, be pressed and show content. | Only ImgCrop can appear only sometimes, and has a button in a region. Not found in either: what it is for. |
| [SparkChip](../rhodist-pilot-spark-android/spark-sparkchip.md) | spark | Jetpack Compose | 85.8 | Both can be disabled, be pressed and show content. | Not found in either: what it is for. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both can be disabled, be pressed and show content. | Only ChipDashed has a button that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
