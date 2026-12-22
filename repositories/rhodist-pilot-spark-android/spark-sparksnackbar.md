---
name: SparkSnackbar
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.59
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - small files
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkSnackbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSnackbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSnackbar"]{1.0000, 1.0000, 0.7738, 0.5000, 0.8923, 0.0000, 0.9025, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent, modifier, title, icon, actionLabel, onActionClick, onDismissClick, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 651 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SnackbarAction"] --> c["SparkSnackbar"]
  p1["SnackBarContent"] --> c
  c --> u0["Snackbar"]
```

**Components built on SparkSnackbar**

- [Snackbar](spark-snackbar.md)

## Similarity

```mermaid
quadrantChart
    title SparkSnackbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSnackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    Snackbar: [0.73, 0.59]
    Button: [0.72, 0.55]
    SnackbarAction: [0.72, 0.35]
    SparkButton: [0.72, 0.45]
    TextLinkButton: [0.72, 0.53]
    ButtonContrast: [0.65, 0.60]
    ButtonFilled: [0.65, 0.65]
    ButtonGhost: [0.65, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Snackbar](spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [Button](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has room for content and an image. Not found in this one: what it is for. |
| [SnackbarAction](spark-snackbaraction.md) | spark | Jetpack Compose | 75.6 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has room for content and an image. Not found in this one: what it is for. |
| [SparkButton](spark-sparkbutton.md) | spark | Jetpack Compose | 81.9 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has room for content and an image. Not found in this one: what it is for. |
| [TextLinkButton](spark-textlinkbutton.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has room for content and an image. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button and an image. Only ButtonContrast has room for content in a button. Not found in this one: what it is for. |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button and an image. Only ButtonFilled has room for content in a button. Not found in this one: what it is for. |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has text in a button and an image. Only ButtonGhost has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
