---
name: SparkSpinner
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 85.93
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkSpinner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSpinner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SparkSpinner"]{1.0000, 1.0000, 0.6875, 0.8600, 0.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkSpinner"] --> u0["Spinner"]
```

**Components built on SparkSpinner**

- [Spinner](spark-spinner.md)

## Similarity

```mermaid
quadrantChart
    title SparkSpinner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSpinner: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularProgressIndicator · material3: [0.29, 0.41]
    CircularProgressIndicator · spark: [0.29, 0.53]
    LinearProgressIndicator · material3: [0.29, 0.49]
    LinearProgressIndicator · spark: [0.29, 0.54]
    LinearProgressIndicatorIndeterminate: [0.29, 0.54]
    Progress: [0.29, 0.43]
    Progressbar: [0.29, 0.53]
    ProgressbarIndeterminate: [0.29, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularProgressIndicator · material3](../compose-material3/material3-circularprogressindicator.md) | material3 | Jetpack Compose | 80.4 | Both are progress bars. Both have a progress bar. | — |
| [CircularProgressIndicator · spark](spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only CircularProgressIndicator · spark can appear only sometimes, and has a progress bar that can hold a value. |
| [LinearProgressIndicator · material3](../compose-material3/material3-linearprogressindicator.md) | material3 | Jetpack Compose | 85.5 | Both are progress bars. Both have a progress bar. | — |
| [LinearProgressIndicator · spark](spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar. | Only LinearProgressIndicator · spark can appear only sometimes, and has a progress bar that can hold a value. |
| [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar. | Only LinearProgressIndicatorIndeterminate can appear only sometimes, and has a progress bar that can hold a value. |
| [Progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar. | Only Progress has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [Progressbar](spark-progressbar.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only Progressbar can appear only sometimes, and has a progress bar that can hold a value. |
| [ProgressbarIndeterminate](spark-progressbarindeterminate.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only ProgressbarIndeterminate can appear only sometimes, and has a progress bar that can hold a value. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
