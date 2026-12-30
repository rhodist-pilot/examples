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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **File size.** The component is 735 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
