---
name: SparkCircularMeter
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/meter/circular/SparkCircularMeter.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 76.9
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - locale aware formatting
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkCircularMeter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkCircularMeter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkCircularMeter"]{1.0000, 1.0000, 0.9000, 0.0714, 0.8600, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, range, intent, size, content, modifier, suffix. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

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
  p0["CompositionLocalProvider"] --> c["SparkCircularMeter"]
  p1["Content"] --> c
  c --> u0["Circular"]
  c --> u1["CircularSmall"]
```

**Components built on SparkCircularMeter**

- [Circular](spark-circular.md)
- [CircularSmall](spark-circularsmall.md)

## Similarity

```mermaid
quadrantChart
    title SparkCircularMeter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkCircularMeter: [0.93, 0.50] radius: 8, color: #1a7f37
    Circular: [0.53, 0.62]
    ProgressIcon: [0.45, 0.54]
    Progress: [0.43, 0.34]
    SparkProgressBar: [0.41, 0.76]
    Indicator: [0.40, 0.24]
    Looper: [0.40, 0.22]
    CircularProgressIndicator: [0.39, 0.68]
    LinearProgressIndicator: [0.39, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Circular](spark-circular.md) | spark | Jetpack Compose | 84.0 | Both can keep a value within limits, and have a progress bar that can hold a value. | Not found in either: what it is for. |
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
