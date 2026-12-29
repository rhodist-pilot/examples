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
rhodist version: source-104857db1256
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

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, range, intent, size, content, modifier, suffix. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
