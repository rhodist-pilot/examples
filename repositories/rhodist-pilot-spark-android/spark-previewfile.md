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
rhodist version: source-104857db1256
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

- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Documented states.** States the documentation doesn't show: loading. Add an example of each one. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
