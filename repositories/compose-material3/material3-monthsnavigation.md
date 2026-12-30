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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, nextAvailable, previousAvailable, yearPickerVisible, yearPickerText, onNextClicked, onPreviousClicked, onYearPickerButtonClicked, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
