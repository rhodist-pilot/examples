---
name: InputForm
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.73
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - locale aware formatting
  - simple functions
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - Input
  - SparkStepperInput
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# InputForm

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputForm
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["InputForm"]{1.0000, 1.0000, 0.8409, 0.7500, 0.8923, 0.3334, 0.8372, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 736 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Input"] --> c["InputForm"]
  p1["StepperFormScaffold"] --> c
```

## Similarity

```mermaid
quadrantChart
    title InputForm
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputForm: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.78, 0.52]
    SparkStepperInput: [0.78, 0.30]
    TextFieldWithDropdown: [0.66, 0.06]
    TextFieldWithIconButton: [0.64, 0.03]
    TextFieldWithIcon: [0.59, 0.03]
    ChipSuggestion: [0.58, 0.03]
    TextFieldWithIconToggleButton: [0.51, 0.03]
    Component: [0.51, 0.22]
```

The most similar is Input. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | — |
| [SparkStepperInput](spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | — |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can be disabled, and has text that can show content. Only TextFieldWithDropdown has a button in a text field. |
| [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a text field that can be disabled, has text that can show content, and has text in a text field. Only TextFieldWithIconButton has a button in a text field. |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one can be pressed, has a text field that can be disabled, and has text that can show content. |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can be disabled, has text that can show content, and has text in a text field. Only ChipSuggestion has a text field that can react to focus. |
| [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) | spark-catalog | Jetpack Compose | 56.5 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one can be pressed, has a text field that can be disabled, and has text that can show content. Only TextFieldWithIconToggleButton has a switch that can change a value and be on or off, and has a switch in a text field. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has an image that can show an image or media and carry a label, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
