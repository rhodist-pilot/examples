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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, displayMode, onDisplayModeChange, colors. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 13 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1718 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
