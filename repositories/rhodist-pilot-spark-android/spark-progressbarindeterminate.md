---
name: ProgressbarIndeterminate
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.8
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - CircularProgressIndicator
  - LinearProgressIndicator
  - LinearProgressIndicatorIndeterminate
  - Progressbar
  - SparkCircularProgressIndicator
  - SparkLinearProgressIndicator
  - SparkProgressbar
  - SparkProgressBar
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ProgressbarIndeterminate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressbarIndeterminate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["ProgressbarIndeterminate"]{1.0000, 1.0000, 0.6250, 0.8600, 0.3334, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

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

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkProgressbar"] --> c["ProgressbarIndeterminate"]
  c --> u0["PreviewFile"]
```

**Components built on ProgressbarIndeterminate**

- [PreviewFile](spark-previewfile.md)

## Similarity

```mermaid
quadrantChart
    title ProgressbarIndeterminate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressbarIndeterminate: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularProgressIndicator: [0.82, 0.50]
    LinearProgressIndicator: [0.82, 0.51]
    LinearProgressIndicatorIndeterminate: [0.82, 0.51]
    Progressbar: [0.82, 0.50]
    SparkCircularProgressIndicator: [0.82, 0.40]
    SparkLinearProgressIndicator: [0.82, 0.41]
    SparkProgressbar: [0.82, 0.36]
    SparkProgressBar: [0.76, 0.57]
```

The most similar is CircularProgressIndicator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularProgressIndicator](spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [LinearProgressIndicator](spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [Progressbar](spark-progressbar.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) | spark | Jetpack Compose | 81.8 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) | spark | Jetpack Compose | 82.6 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkProgressbar](spark-sparkprogressbar.md) | spark | Jetpack Compose | 79.5 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can hold a value. | — |
| [SparkProgressBar](../rhodist-pilot-spark-ios/sparkcomponentprogressbar-sparkprogressbar.md) | SparkComponentProgressBar | SwiftUI | 92.3 | Both are progress bars. Both have a progress bar that can hold a value. | Only this one can appear only sometimes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
