---
name: FilePreviewStatesSamples
repository: rhodist-pilot/spark-android
source: spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 73.22
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FilePreviewStatesSamples

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilePreviewStatesSamples
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["FilePreviewStatesSamples"]{1.0000, 0.5000, 0.1000, 0.8600, 0.3334, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PreviewFile"] --> c["FilePreviewStatesSamples"]
  p1["VerticalSpacer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FilePreviewStatesSamples
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilePreviewStatesSamples: [0.93, 0.50] radius: 8, color: #1a7f37
    PreviewFile: [0.61, 0.63]
    FilePreviewStatesExample: [0.59, 0.20]
    Snackbar: [0.33, 0.78]
    SparkSnackbar: [0.33, 0.69]
    Button: [0.32, 0.74]
    SnackbarAction: [0.32, 0.54]
    SparkButton: [0.32, 0.64]
    TextLinkButton: [0.32, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PreviewFile](spark-previewfile.md) | spark | Jetpack Compose | 81.3 | Both can be disabled, have text that can set how many lines it shows, have a progress bar that can hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
| [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md) | spark-catalog | Jetpack Compose | 55.5 | Both can be disabled, have text that can set how many lines it shows, have a progress bar that can hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
| [Snackbar](spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only Snackbar has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [SparkSnackbar](spark-sparksnackbar.md) | spark | Jetpack Compose | 84.6 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SparkSnackbar has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [Button](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only Button has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SnackbarAction](spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SnackbarAction has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SparkButton](spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only SparkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [TextLinkButton](spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both can be disabled, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text that can set how many lines it shows, and has a progress bar that can hold a value. Only TextLinkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
