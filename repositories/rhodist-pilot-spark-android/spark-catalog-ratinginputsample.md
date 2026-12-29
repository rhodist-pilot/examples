---
name: RatingInputSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 56.17
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RatingInputSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingInputSample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["RatingInputSample"]{1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingInput"] --> c["RatingInputSample"]
```

## Similarity

```mermaid
quadrantChart
    title RatingInputSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingInputSample: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRating: [0.24, 0.61]
    RatingInput: [0.24, 0.89]
    NzButton: [0.16, 0.88]
    WaTab: [0.16, 0.83]
    DialogShadowFieldTest: [0.14, 0.80]
    DialogShadowRootTest: [0.14, 0.84]
    ScrollingList: [0.14, 0.97]
    ProgressTrackerVerticalView: [0.14, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguredRating](spark-catalog-configuredrating.md) | spark-catalog | Jetpack Compose | 63.0 | Both can be disabled and take focus. | Not found in either: what it is for. |
| [RatingInput](spark-ratinginput.md) | spark | Jetpack Compose | 79.6 | Both can be disabled and take focus. | Not found in either: what it is for. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both can be disabled and take focus. | Only NzButton can appear only sometimes, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both can be disabled and take focus. | Only WaTab can show content, has a tab that can be selected, and has room for content in a tab. Not found in this one: what it is for. |
| [DialogShadowFieldTest](../rhodist-pilot-bits-ui/tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both can take focus. | Only this one can be disabled. Not found in either: what it is for. |
| [DialogShadowRootTest](../rhodist-pilot-bits-ui/tests-dialogshadowroottest.md) | tests | Svelte | 76.5 | Both can take focus. | Only this one can be disabled. Not found in either: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus. | Only this one can be disabled. Only ScrollingList can show content. Not found in either: what it is for. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both can be disabled. | Only this one can take focus. Only ProgressTrackerVerticalView can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
