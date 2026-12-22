---
name: PreviewFile
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.26
findings:
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - rtl layout awareness
  - simple functions
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PreviewFile

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PreviewFile
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["PreviewFile"]{1.0000, 0.6971, 0.9445, 0.5625, 0.8923, 0.3334, 0.9625, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: loading. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["PreviewFile"]
  p1["HorizontalSpacer"] --> c
  p2["PreviewFileClearButton"] --> c
  p3["PreviewFileIcon"] --> c
  p4["PreviewFileTexts"] --> c
  p5["Progressbar"] --> c
  p6["ProgressbarIndeterminate"] --> c
  p7["ProvideTextStyle"] --> c
  c --> u0["FilePreviewStatesExample"]
  c --> u1["FilePreviewStatesSamples"]
```

**Components built on PreviewFile**

- [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md)
- [FilePreviewStatesSamples](spark-filepreviewstatessamples.md)

## Similarity

```mermaid
quadrantChart
    title PreviewFile
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PreviewFile: [0.93, 0.50] radius: 8, color: #1a7f37
    FilePreviewStatesExample: [0.61, 0.07]
    FilePreviewStatesSamples: [0.61, 0.37]
    Snackbar: [0.34, 0.65]
    SparkSnackbar: [0.34, 0.56]
    Button: [0.33, 0.61]
    SnackbarAction: [0.33, 0.41]
    SparkButton: [0.33, 0.51]
    TextLinkButton: [0.33, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md) | spark-catalog | Jetpack Compose | 55.5 | Both can be disabled, have text that can set how many lines it shows, have a progress bar that can hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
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
