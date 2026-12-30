---
name: CircularSmall
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.49
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CircularSmall

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CircularSmall
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CircularSmall"]{1.0000, 1.0000, 1.0000, 0.6250, 0.8600, 0.3334, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkCircularMeter"] --> c["CircularSmall"]
```

## Similarity

```mermaid
quadrantChart
    title CircularSmall
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CircularSmall: [0.93, 0.50] radius: 8, color: #1a7f37
    Circular: [0.35, 0.44]
    SparkCircularMeter: [0.35, 0.32]
    Indicator: [0.33, 0.06]
    Looper: [0.33, 0.05]
    Progress · antd: [0.33, 0.16]
    Progress · antd: [0.31, 0.38]
    PreviewFile: [0.31, 0.40]
    ProgressIcon: [0.31, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Circular](spark-circular.md) | spark | Jetpack Compose | 84.0 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only this one has text that can set how many lines it shows. Not found in either: what it is for. |
| [SparkCircularMeter](spark-sparkcircularmeter.md) | spark | Jetpack Compose | 76.9 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only this one has text that can set how many lines it shows. Not found in either: what it is for. |
| [Indicator](../rhodist-pilot-ant-design/antd-indicator.md) | antd | React | 61.0 | Both can keep a value within limits, have a progress bar that can hold a value, and have text. | Only this one has text that can set how many lines it shows. Only Indicator can appear only sometimes, and has a progress bar that can draw a picture. Not found in either: what it is for. |
| [Looper](../rhodist-pilot-ant-design/antd-looper.md) | antd | React | 60.2 | Both can keep a value within limits, have a progress bar that can hold a value, and have text. | Only this one has text that can set how many lines it shows. Only Looper can appear only sometimes, and has a progress bar that can draw a picture. Not found in either: what it is for. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both can keep a value within limits, have a progress bar that can hold a value, and have text. | Only this one has text that can set how many lines it shows. Only Progress · antd can appear only sometimes, and has a progress bar that can draw a picture. Not found in this one: what it is for. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both can keep a value within limits, have a progress bar that can hold a value, and have text. | Only this one has text that can set how many lines it shows. Only Progress · antd can appear only sometimes, and has text that can carry a label and show content. Not found in this one: what it is for. |
| [PreviewFile](spark-previewfile.md) | spark | Jetpack Compose | 81.3 | Both have text that can set how many lines it shows, and have a progress bar that can hold a value. | Only this one can keep a value within limits. Only PreviewFile can be disabled, has an image that can show an image or media, and has text that can show content. Not found in either: what it is for. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both can keep a value within limits, and have a progress bar that can hold a value. | Only this one has text that can set how many lines it shows. Only ProgressIcon has a progress bar that can draw a picture. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
