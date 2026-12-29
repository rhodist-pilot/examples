---
name: IconButtonWithTooltip
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 69.63
findings:
  - button name
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - focus management
  - input documentation
  - input naming
  - loading state handling
  - pluralization
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconButtonWithTooltip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButtonWithTooltip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["IconButtonWithTooltip"]{0.7273, 1.0000, 0.9167, 0.0000, 0.4286, 0.5750, 1.0000, 0.5714, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClick, icon, contentDescription, modifier, enabled. Say what each one controls, which values it accepts and its default. _Effort: small._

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

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TooltipBox"] --> c["IconButtonWithTooltip"]
  c --> u0["DisplayModeToggleButton"]
  c --> u1["MonthsNavigation"]
```

**Components built on IconButtonWithTooltip**

- [DisplayModeToggleButton](material3-displaymodetogglebutton.md)
- [MonthsNavigation](material3-monthsnavigation.md)

## Similarity

```mermaid
quadrantChart
    title IconButtonWithTooltip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButtonWithTooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    DisplayModeToggleButton: [0.71, 0.55]
    Button: [0.61, 0.80]
    SnackbarAction: [0.61, 0.60]
    SparkButton: [0.61, 0.70]
    TextLinkButton: [0.61, 0.78]
    Snackbar: [0.61, 0.84]
    SparkSnackbar: [0.61, 0.75]
    TextFieldIconButton: [0.58, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DisplayModeToggleButton](material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only DisplayModeToggleButton can appear only sometimes. Not found in either: what it is for. |
| [Button](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only Button can appear only sometimes, and has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SnackbarAction](../rhodist-pilot-spark-android/spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SnackbarAction can appear only sometimes, and has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-android/spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SparkButton can appear only sometimes, and has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [TextLinkButton](../rhodist-pilot-spark-android/spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only TextLinkButton can appear only sometimes, and has a progress bar in a button and text in a button. Not found in this one: what it is for. |
| [Snackbar](../rhodist-pilot-spark-android/spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only Snackbar can appear only sometimes, and has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [SparkSnackbar](../rhodist-pilot-spark-android/spark-sparksnackbar.md) | spark | Jetpack Compose | 84.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has text in a tooltip and a tooltip. Only SparkSnackbar can appear only sometimes, and has a progress bar in a button and text in a button. Not found in either: what it is for. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text that can show content, and has text in a tooltip and a tooltip. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
