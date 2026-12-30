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
rhodist version: source-253f0ffe9790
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

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Code Quality

- **File size.** The component is 408 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
