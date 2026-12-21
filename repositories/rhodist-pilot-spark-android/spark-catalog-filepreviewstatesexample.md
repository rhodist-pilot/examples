---
name: FilePreviewStatesExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 55.48
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - small files
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FilePreviewStatesExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilePreviewStatesExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FilePreviewStatesExample"]{1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 0.9700, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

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

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Code Quality

- **File size.** The component is 408 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PreviewFile"] --> c["FilePreviewStatesExample"]
  p1["VerticalSpacer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FilePreviewStatesExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilePreviewStatesExample: [0.93, 0.50] radius: 8, color: #1a7f37
    PreviewFile: [0.61, 0.93]
    FilePreviewStatesSamples: [0.59, 0.80]
    Snackbar: [0.33, 0.97]
    SparkSnackbar: [0.33, 0.97]
    Button: [0.32, 0.97]
    SnackbarAction: [0.32, 0.84]
    SparkButton: [0.32, 0.94]
    TextLinkButton: [0.32, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PreviewFile](spark-previewfile.md) | spark | Jetpack Compose | 81.3 | Both can be disabled, have text that can set how many lines it shows, have a progress bar that can hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
| [FilePreviewStatesSamples](spark-filepreviewstatessamples.md) | spark | Jetpack Compose | 73.2 | Both can be disabled, have text that can set how many lines it shows, have a progress bar that can hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
| [Snackbar](spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only Snackbar has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [SparkSnackbar](spark-sparksnackbar.md) | spark | Jetpack Compose | 84.6 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SparkSnackbar has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [Button](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only Button has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SnackbarAction](spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SnackbarAction has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SparkButton](spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SparkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [TextLinkButton](spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only TextLinkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
