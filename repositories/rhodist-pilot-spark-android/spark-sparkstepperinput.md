---
name: SparkStepperInput
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 72.95
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few hardcoded values
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - labels from page
  - loading state handling
  - locale aware formatting
  - rtl layout awareness
  - simple functions
  - small files
  - spacing tokens
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Input
  - InputForm
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkStepperInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkStepperInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkStepperInput"]{0.8421, 0.7465, 0.8597, 0.3750, 0.8923, 0.0000, 0.9228, 1.0000, 0.5584, 0.5000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: textFieldState, value, onIncrement, onDecrement, onCommit, modifier, range, placeholder, suffix, step, enabled, status, flexible, testTag. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (5 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 308 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InputStepperButton"] --> c["SparkStepperInput"]
  p1["LaunchedEffect"] --> c
  c --> u0["Input"]
```

**Components built on SparkStepperInput**

- [Input](spark-input.md)

## Similarity

```mermaid
quadrantChart
    title SparkStepperInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkStepperInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.78, 0.72]
    InputForm: [0.78, 0.70]
    TextFieldWithDropdown: [0.67, 0.25]
    TextFieldWithIconButton: [0.65, 0.21]
    TextFieldWithIcon: [0.59, 0.21]
    ChipSuggestion: [0.57, 0.09]
    TextFieldWithIconToggleButton: [0.52, 0.23]
    Component: [0.52, 0.42]
```

The most similar is Input. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | — |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | — |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can be disabled, and has text that can show content. Only TextFieldWithDropdown has a button in a text field. |
| [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has a text field that can be disabled, has text that can show content, and has text in a text field. Only TextFieldWithIconButton has a button in a text field. |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one can be pressed, has a text field that can be disabled, and has text that can show content. |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can be disabled, has text that can show content, and has text in a text field. Only ChipSuggestion has a text field that can react to focus. |
| [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) | spark-catalog | Jetpack Compose | 56.5 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one can be pressed, has a text field that can be disabled, and has text that can show content. Only TextFieldWithIconToggleButton has a switch that can change a value and be on or off, and has a switch in a text field. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has an image that can show an image or media and carry a label, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
