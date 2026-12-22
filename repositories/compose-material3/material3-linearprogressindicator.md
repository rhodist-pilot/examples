---
name: LinearProgressIndicator
repository: compose/material3
source: commonMain/androidx/compose/material3/ProgressIndicator.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.51
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - no dead code
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LinearProgressIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinearProgressIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["LinearProgressIndicator"]{1.0000, 1.0000, 0.5714, 0.5477, 0.7708, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **File size.** The component is 735 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title LinearProgressIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinearProgressIndicator · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularProgressIndicator · material3: [0.29, 0.41]
    CircularProgressIndicator · spark: [0.29, 0.54]
    LinearProgressIndicator · spark: [0.29, 0.55]
    LinearProgressIndicatorIndeterminate: [0.29, 0.55]
    Progress: [0.29, 0.44]
    Progressbar: [0.29, 0.54]
    ProgressbarIndeterminate: [0.29, 0.54]
    ProgressRoot: [0.29, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularProgressIndicator · material3](material3-circularprogressindicator.md) | material3 | Jetpack Compose | 80.4 | Both are progress bars. Both have a progress bar. | — |
| [CircularProgressIndicator · spark](../rhodist-pilot-spark-android/spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only CircularProgressIndicator · spark can appear only sometimes, and has a progress bar that can hold a value. |
| [LinearProgressIndicator · spark](../rhodist-pilot-spark-android/spark-linearprogressindicator.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar. | Only LinearProgressIndicator · spark can appear only sometimes, and has a progress bar that can hold a value. |
| [LinearProgressIndicatorIndeterminate](../rhodist-pilot-spark-android/spark-linearprogressindicatorindeterminate.md) | spark | Jetpack Compose | 88.6 | Both are progress bars. Both have a progress bar. | Only LinearProgressIndicatorIndeterminate can appear only sometimes, and has a progress bar that can hold a value. |
| [Progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar. | Only Progress has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [Progressbar](../rhodist-pilot-spark-android/spark-progressbar.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only Progressbar can appear only sometimes, and has a progress bar that can hold a value. |
| [ProgressbarIndeterminate](../rhodist-pilot-spark-android/spark-progressbarindeterminate.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only ProgressbarIndeterminate can appear only sometimes, and has a progress bar that can hold a value. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar. | Only ProgressRoot has a progress bar that can describe its value in words, show content and carry a label. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
