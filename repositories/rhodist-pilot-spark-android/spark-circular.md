---
name: Circular
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.01
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Circular

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Circular
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Circular"]{1.0000, 0.9600, 0.6250, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkCircularMeter"] --> c["Circular"]
```

## Similarity

```mermaid
quadrantChart
    title Circular
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Circular: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCircularMeter: [0.53, 0.38]
    ProgressIcon: [0.45, 0.42]
    Progress: [0.43, 0.22]
    SparkProgressBar: [0.41, 0.64]
    Indicator: [0.40, 0.12]
    Looper: [0.40, 0.10]
    CircularProgressIndicator: [0.39, 0.56]
    LinearProgressIndicator: [0.39, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkCircularMeter](spark-sparkcircularmeter.md) | spark | Jetpack Compose | 76.9 | Both can keep a value within limits, and have a progress bar that can hold a value. | Not found in either: what it is for. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only ProgressIcon has a progress bar that can draw a picture. Not found in this one: what it is for. |
| [Progress](../rhodist-pilot-ant-design/antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only Progress can appear only sometimes, and has a progress bar that can draw a picture. Not found in this one: what it is for. |
| [SparkProgressBar](../rhodist-pilot-spark-ios/sparkcomponentprogressbar-sparkprogressbar.md) | SparkComponentProgressBar | SwiftUI | 92.3 | Both have a progress bar that can hold a value. | Only this one can keep a value within limits. Not found in this one: what it is for. |
| [Indicator](../rhodist-pilot-ant-design/antd-indicator.md) | antd | React | 61.0 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only Indicator can appear only sometimes, and has a progress bar that can draw a picture. Not found in either: what it is for. |
| [Looper](../rhodist-pilot-ant-design/antd-looper.md) | antd | React | 60.2 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only Looper can appear only sometimes, and has a progress bar that can draw a picture. Not found in either: what it is for. |
| [CircularProgressIndicator](spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both have a progress bar that can hold a value. | Only this one can keep a value within limits. Only CircularProgressIndicator can appear only sometimes. Not found in this one: what it is for. |
| [LinearProgressIndicator](spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both have a progress bar that can hold a value. | Only this one can keep a value within limits. Only LinearProgressIndicator can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
