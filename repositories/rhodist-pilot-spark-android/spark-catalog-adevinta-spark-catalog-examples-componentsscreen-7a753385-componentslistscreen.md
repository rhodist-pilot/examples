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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: components, onExampleSectionClick, contentPadding. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
