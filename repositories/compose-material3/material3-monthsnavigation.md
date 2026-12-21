---
name: MonthsNavigation
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.43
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
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MonthsNavigation

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MonthsNavigation
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MonthsNavigation"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4286, 0.5750, 1.0000, 0.5714, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, nextAvailable, previousAvailable, yearPickerVisible, yearPickerText, onNextClicked, onPreviousClicked, onYearPickerButtonClicked, colors. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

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
  p0["CompositionLocalProvider"] --> c["MonthsNavigation"]
  p1["IconButtonWithTooltip"] --> c
  p2["YearPickerMenuButton"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MonthsNavigation
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MonthsNavigation: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.57, 0.71]
    SnackbarAction: [0.57, 0.50]
    SparkButton: [0.57, 0.61]
    TextLinkButton: [0.57, 0.68]
    SparkButtonAi: [0.55, 0.71]
    SparkButtonBoost: [0.55, 0.68]
    SparkButtonContrast: [0.55, 0.76]
    SparkButtonDanger: [0.55, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text that can announce changes and carry a label, and has a button that can show content. Only Button has a progress bar in a button. |
| [SnackbarAction](../rhodist-pilot-spark-android/spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text that can announce changes and carry a label, and has a button that can show content. Only SnackbarAction has a progress bar in a button. |
| [SparkButton](../rhodist-pilot-spark-android/spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text that can announce changes and carry a label, and has a button that can show content. Only SparkButton has a progress bar in a button. |
| [TextLinkButton](../rhodist-pilot-spark-android/spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text that can announce changes and carry a label, and has a button that can show content. Only TextLinkButton has a progress bar in a button. |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text that can announce changes and carry a label, and has text in a tooltip. Only SparkButtonAi has a progress bar in a button and room for content in a button. |
| [SparkButtonBoost](../rhodist-pilot-spark-android/spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text that can announce changes and carry a label, and has text in a tooltip. Only SparkButtonBoost has a progress bar in a button and room for content in a button. |
| [SparkButtonContrast](../rhodist-pilot-spark-android/spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text that can announce changes and carry a label, and has text in a tooltip. Only SparkButtonContrast has a progress bar in a button and room for content in a button. |
| [SparkButtonDanger](../rhodist-pilot-spark-android/spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both are buttons. Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text that can announce changes and carry a label, and has text in a tooltip. Only SparkButtonDanger has a progress bar in a button and room for content in a button. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
