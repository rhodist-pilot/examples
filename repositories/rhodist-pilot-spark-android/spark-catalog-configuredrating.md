---
name: ConfiguredRating
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/rating/RatingConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 63.03
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - locale aware formatting
  - spacing tokens
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ConfiguredRating

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredRating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredRating"]{1.0000, 0.6600, 0.8571, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, value, onRatingChanged, size, enabled. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RatingDisplay"] --> c["ConfiguredRating"]
  p1["RatingInput"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredRating
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredRating: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingInput: [0.24, 0.78]
    RatingInputSample: [0.24, 0.39]
    NzButton: [0.16, 0.76]
    WaTab: [0.16, 0.71]
    DialogShadowFieldTest: [0.14, 0.68]
    DialogShadowRootTest: [0.14, 0.72]
    ScrollingList: [0.14, 0.86]
    ProgressTrackerVerticalView: [0.14, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingInput](spark-ratinginput.md) | spark | Jetpack Compose | 79.6 | Both can be disabled and take focus. | Not found in either: what it is for. |
| [RatingInputSample](spark-catalog-ratinginputsample.md) | spark-catalog | Jetpack Compose | 56.2 | Both can be disabled and take focus. | Not found in either: what it is for. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both can be disabled and take focus. | Only NzButton can appear only sometimes, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both can be disabled and take focus. | Only WaTab can show content, has a tab that can be selected, and has room for content in a tab. Not found in this one: what it is for. |
| [DialogShadowFieldTest](../rhodist-pilot-bits-ui/tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both can take focus. | Only this one can be disabled. Not found in either: what it is for. |
| [DialogShadowRootTest](../rhodist-pilot-bits-ui/tests-dialogshadowroottest.md) | tests | Svelte | 76.5 | Both can take focus. | Only this one can be disabled. Not found in either: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus. | Only this one can be disabled. Only ScrollingList can show content. Not found in either: what it is for. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both can be disabled. | Only this one can take focus. Only ProgressTrackerVerticalView can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
