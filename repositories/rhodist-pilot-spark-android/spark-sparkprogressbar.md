---
name: SparkProgressbar
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.54
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - CircularProgressIndicator
  - LinearProgressIndicator
  - LinearProgressIndicatorIndeterminate
  - Progressbar
  - ProgressbarIndeterminate
  - SparkCircularProgressIndicator
  - SparkLinearProgressIndicator
  - SparkProgressBar
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkProgressbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkProgressbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SparkProgressbar"]{1.0000, 0.8333, 0.3750, 0.8600, 0.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: progress, isIndeterminate, isRounded, intent, modifier. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isIndeterminate / isRounded. Combine them into a single input that lists the options. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkProgressbar"] --> u0["Progressbar"]
  c --> u1["ProgressbarIndeterminate"]
```

**Components built on SparkProgressbar**

- [Progressbar](spark-progressbar.md)
- [ProgressbarIndeterminate](spark-progressbarindeterminate.md)

## Similarity

```mermaid
quadrantChart
    title SparkProgressbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkProgressbar: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularProgressIndicator: [0.82, 0.64]
    LinearProgressIndicator: [0.82, 0.65]
    LinearProgressIndicatorIndeterminate: [0.82, 0.65]
    Progressbar: [0.82, 0.64]
    ProgressbarIndeterminate: [0.82, 0.64]
    SparkCircularProgressIndicator: [0.82, 0.54]
    SparkLinearProgressIndicator: [0.82, 0.55]
    SparkProgressBar: [0.76, 0.71]
```

The most similar is CircularProgressIndicator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularProgressIndicator](spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [LinearProgressIndicator](spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [Progressbar](spark-progressbar.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [ProgressbarIndeterminate](spark-progressbarindeterminate.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) | spark | Jetpack Compose | 81.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) | spark | Jetpack Compose | 82.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkProgressBar](../rhodist-pilot-spark-ios/sparkcomponentprogressbar-sparkprogressbar.md) | SparkComponentProgressBar | SwiftUI | 92.3 | Both are progress bars. Both have a progress bar that can hold a value. | Only this one can appear only sometimes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
