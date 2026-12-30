---
name: Chip
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 90.86
findings:
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - simple functions
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Chip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Chip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Chip"]{1.0000, 1.0000, 0.8429, 0.8958, 0.8923, 0.3334, 0.8083, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Code Quality

- **File size.** The component is 1248 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: leadingIcon (slot), trailingIcon (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: leadingIcon, trailingIcon. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ChipContent"] --> c["Chip"]
  p1["SparkChip"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Chip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Chip · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.34, 0.08]
    IconButtonView: [0.34, 0.13]
    ImgCrop: [0.30, 0.15]
    ButtonContainerView: [0.27, 0.32]
    ChipOutlined: [0.27, 0.40]
    ChipTinted: [0.27, 0.40]
    SparkStepper: [0.27, 0.16]
    Chip · material3: [0.27, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled, be pressed, appear only sometimes and show content. | Only ImgCrop has a button in a region. Not found in either: what it is for. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [ChipOutlined](spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [ChipTinted](spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Only SparkStepper can be hidden. Not found in this one: what it is for. |
| [Chip · material3](../compose-material3/material3-chip.md) | material3 | Jetpack Compose | 68.5 | Both can be disabled, be pressed, appear only sometimes and show content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
