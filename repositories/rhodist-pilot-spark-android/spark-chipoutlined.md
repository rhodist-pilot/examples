---
name: ChipOutlined
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.95
findings:
  - button name
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ButtonContainerView
  - ChipTinted
  - IconButtonView
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ChipOutlined

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipOutlined
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ChipOutlined"]{0.7895, 1.0000, 0.8333, 0.6250, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ChipOutlined
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipOutlined: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonContainerView: [0.82, 0.42]
    ChipTinted: [0.82, 0.50]
    IconButtonView: [0.75, 0.23]
    ButtonView: [0.72, 0.18]
    SparkStepper: [0.67, 0.24]
    ChipDashed: [0.66, 0.57]
    FilledIconButton: [0.66, 0.53]
    IconButton: [0.66, 0.53]
```

The most similar is ButtonContainerView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | — |
| [ChipTinted](spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | — |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both have a button that can be disabled and be pressed. | Only IconButtonView can appear only sometimes, and has room for content. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both have a button that can be disabled and be pressed. | Only ButtonView can appear only sometimes, and has text and room for content. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both are buttons. Both have a button that can be disabled and be pressed. | Only SparkStepper can be hidden and appear only sometimes, and has room for content. |
| [ChipDashed](spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and be pressed. | Only ChipDashed has a button that can show content, and has room for content in a button. |
| [FilledIconButton](spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only FilledIconButton has a button that can show content, and has room for content in a button. |
| [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only IconButton has a button that can show content, and has room for content in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
