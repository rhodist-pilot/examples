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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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
