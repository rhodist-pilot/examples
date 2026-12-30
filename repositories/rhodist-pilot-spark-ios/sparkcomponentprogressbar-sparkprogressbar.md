---
name: SparkProgressBar
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressBar/Sources/Core/Single/View/SwiftUI/SparkProgressBar.swift
framework: SwiftUI
written or installed: written
owner: none
score: 92.27
findings:
  - composed content
  - edge case coverage
  - style overrides
  - usage examples
very similar components:
  - CircularProgressIndicator
  - LinearProgressIndicator
  - LinearProgressIndicatorIndeterminate
  - Progressbar
  - ProgressbarIndeterminate
  - SparkCircularProgressIndicator
  - SparkLinearProgressIndicator
  - SparkProgressbar
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkProgressBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkProgressBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkProgressBar"]{1.0000, 1.0000, 0.7857, 0.8000, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkProgressBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkProgressBar: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularProgressIndicator: [0.76, 0.43]
    LinearProgressIndicator: [0.76, 0.44]
    LinearProgressIndicatorIndeterminate: [0.76, 0.44]
    Progressbar: [0.76, 0.43]
    ProgressbarIndeterminate: [0.76, 0.43]
    SparkCircularProgressIndicator: [0.76, 0.32]
    SparkLinearProgressIndicator: [0.76, 0.34]
    SparkProgressbar: [0.76, 0.29]
```

The most similar is CircularProgressIndicator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularProgressIndicator](../rhodist-pilot-spark-android/spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar that can hold a value. | Only CircularProgressIndicator can appear only sometimes. |
| [LinearProgressIndicator](../rhodist-pilot-spark-android/spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar that can hold a value. | Only LinearProgressIndicator can appear only sometimes. |
| [LinearProgressIndicatorIndeterminate](../rhodist-pilot-spark-android/spark-linearprogressindicatorindeterminate.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar that can hold a value. | Only LinearProgressIndicatorIndeterminate can appear only sometimes. |
| [Progressbar](../rhodist-pilot-spark-android/spark-progressbar.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar that can hold a value. | Only Progressbar can appear only sometimes. |
| [ProgressbarIndeterminate](../rhodist-pilot-spark-android/spark-progressbarindeterminate.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar that can hold a value. | Only ProgressbarIndeterminate can appear only sometimes. |
| [SparkCircularProgressIndicator](../rhodist-pilot-spark-android/spark-sparkcircularprogressindicator.md) | spark | Jetpack Compose | 81.8 | Both are progress bars. Both have a progress bar that can hold a value. | Only SparkCircularProgressIndicator can appear only sometimes. |
| [SparkLinearProgressIndicator](../rhodist-pilot-spark-android/spark-sparklinearprogressindicator.md) | spark | Jetpack Compose | 82.6 | Both are progress bars. Both have a progress bar that can hold a value. | Only SparkLinearProgressIndicator can appear only sometimes. |
| [SparkProgressbar](../rhodist-pilot-spark-android/spark-sparkprogressbar.md) | spark | Jetpack Compose | 79.5 | Both are progress bars. Both have a progress bar that can hold a value. | Only SparkProgressbar can appear only sometimes. |
