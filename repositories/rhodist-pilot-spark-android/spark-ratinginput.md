---
name: RatingInput
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingInput.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.64
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - keyboard operability
  - locale aware formatting
  - semantic elements
  - simple functions
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RatingInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RatingInput"]{0.5000, 1.0000, 0.9125, 0.8125, 0.8923, 0.3334, 0.9708, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RatingInput"] --> u0["ConfiguredRating"]
  c --> u1["RatingInputSample"]
```

**Components built on RatingInput**

- [ConfiguredRating](spark-catalog-configuredrating.md)
- [RatingInputSample](spark-catalog-ratinginputsample.md)

## Similarity

```mermaid
quadrantChart
    title RatingInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRating: [0.24, 0.22]
    RatingInputSample: [0.24, 0.11]
    NzButton: [0.16, 0.49]
    WaTab: [0.16, 0.44]
    DialogShadowFieldTest: [0.14, 0.41]
    DialogShadowRootTest: [0.14, 0.45]
    ScrollingList: [0.14, 0.58]
    ProgressTrackerVerticalView: [0.14, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguredRating](spark-catalog-configuredrating.md) | spark-catalog | Jetpack Compose | 63.0 | Both can be disabled and take focus. | Not found in either: what it is for. |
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
