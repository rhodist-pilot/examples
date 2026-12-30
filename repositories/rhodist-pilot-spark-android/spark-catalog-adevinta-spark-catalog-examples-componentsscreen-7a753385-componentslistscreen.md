---
name: ComponentsListScreen
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/ComponentsScreen.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 53.16
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComponentsListScreen

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentsListScreen
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentsListScreen"]{1.0000, 0.7500, 0.0714, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: components, onExampleSectionClick, contentPadding. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TrackScrollJank"] --> c["ComponentsListScreen"]
```

## Similarity

```mermaid
quadrantChart
    title ComponentsListScreen
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentsListScreen: [0.93, 0.50] radius: 8, color: #1a7f37
    BenchmarkIconsGrid: [0.28, 0.43]
    Legend: [0.28, 0.85]
    ListContent · spark-catalog: [0.28, 0.46]
    ListContent · spark-catalog: [0.28, 0.46]
    SparkDotsIndicator: [0.28, 0.91]
    SparkFileUploadPreviewGroup: [0.28, 0.97]
    ProgressTrackerVerticalView: [0.25, 0.81]
    Dropdown.Items: [0.24, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BenchmarkIconsGrid](catalog-benchmarkiconsgrid.md) | catalog | Jetpack Compose | 48.9 | Both are lists. Both have a list. | — |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list. | Only Legend has a list that can show content. |
| [ListContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-listcontent.md) | spark-catalog | Jetpack Compose | 50.7 | Both are lists. Both have a list. | — |
| [ListContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-listcontent.md) | spark-catalog | Jetpack Compose | 50.7 | Both are lists. Both have a list. | — |
| [SparkDotsIndicator](../rhodist-pilot-spark-ios/sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both are lists. Both have a list. | Only SparkDotsIndicator can appear only sometimes. |
| [SparkFileUploadPreviewGroup](../rhodist-pilot-spark-ios/sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both are lists. Both have a list. | Only SparkFileUploadPreviewGroup can appear only sometimes. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both have a list. | Only ProgressTrackerVerticalView can be disabled and appear only sometimes, and has text. |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list. | Only Dropdown.Items has a list that can show content, and has room for content in a list. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
