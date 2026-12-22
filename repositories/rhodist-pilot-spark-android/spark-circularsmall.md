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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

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
