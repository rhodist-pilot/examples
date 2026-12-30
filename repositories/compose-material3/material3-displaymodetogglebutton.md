---
name: DisplayModeToggleButton
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.74
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - pluralization
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DisplayModeToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DisplayModeToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DisplayModeToggleButton"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4286, 0.5750, 1.0000, 0.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, displayMode, onDisplayModeChange, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 13 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1718 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["DisplayModeToggleButton"]
  p1["IconButtonWithTooltip"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DisplayModeToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DisplayModeToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonWithTooltip: [0.71, 0.45]
    Button: [0.63, 0.75]
    SnackbarAction: [0.63, 0.55]
    SparkButton: [0.63, 0.65]
    TextLinkButton: [0.63, 0.73]
    Snackbar: [0.63, 0.79]
    SparkSnackbar: [0.63, 0.70]
    SparkButtonAi: [0.59, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButtonWithTooltip](material3-iconbuttonwithtooltip.md) | material3 | Jetpack Compose | 69.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [Button](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only Button has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SnackbarAction](../rhodist-pilot-spark-android/spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SnackbarAction has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-android/spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SparkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [TextLinkButton](../rhodist-pilot-spark-android/spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only TextLinkButton has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [Snackbar](../rhodist-pilot-spark-android/spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only Snackbar has a progress bar in a button, text in a button and room for content. Not found in either: what it is for. |
| [SparkSnackbar](../rhodist-pilot-spark-android/spark-sparksnackbar.md) | spark | Jetpack Compose | 84.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SparkSnackbar has a progress bar in a button, text in a button and room for content. Not found in either: what it is for. |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a tooltip and a tooltip. Only SparkButtonAi has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
