---
name: ChipSuggestion
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 48.24
findings:
  - button name
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - form field name
  - form integration
  - loading state handling
  - rtl layout awareness
  - small files
  - spacing tokens
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ChipSuggestion

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipSuggestion
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ChipSuggestion"]{0.5294, 0.5840, 0.5000, 0.6667, 0.0000, 0.0000, 0.9597, 1.0000, 0.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 445 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["ChipSuggestion"]
  p1["LaunchedEffect"] --> c
  p2["SelectionContainer"] --> c
  p3["TextFieldIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ChipSuggestion
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipSuggestion: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithDropdown: [0.69, 0.67]
    TextFieldWithIcon: [0.64, 0.62]
    TextFieldView: [0.64, 0.88]
    TextFieldViewInternal: [0.64, 0.97]
    TextFieldWithIconButton: [0.61, 0.62]
    InputForm: [0.58, 0.97]
    Input: [0.57, 0.97]
    SparkStepperInput: [0.57, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a text field that can react to focus, and has a button and text. Only TextFieldWithDropdown has a button in a text field, text in a text field and an image in a button. |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can react to focus, and has a button that can be pressed. |
| [TextFieldView](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldview.md) | SparkComponentTextInput | SwiftUI | 70.8 | Both are text fields. Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has an image that can carry a label, and has an image in a text field. Only TextFieldView has a text field that can show content, has a button that can carry a label, and has an image in a button. |
| [TextFieldViewInternal](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldviewinternal.md) | SparkComponentTextInput | SwiftUI | 76.5 | Both are text fields. Both can react to focus, have a text field that can change a value and hold a value, and have an image that can show an image or media. | Only this one has an image that can carry a label, and has an image in a text field. Only TextFieldViewInternal has a text field that can show content, has a button that can carry a label, and has an image in a button. |
| [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a text field that can react to focus, and has an image in a text field and a button. Only TextFieldWithIconButton has a button that can be disabled, and has a button in a text field and an image in a button. |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can react to focus. Only InputForm has a text field that can be disabled, has text that can show content, and has text in a text field. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can react to focus. Only Input has a text field that can be disabled, has text that can show content, and has text in a text field. |
| [SparkStepperInput](spark-sparkstepperinput.md) | spark | Jetpack Compose | 73.0 | Both are text fields. Both have a text field that can change a value and hold a value, and have an image that can show an image or media and carry a label. | Only this one has a text field that can react to focus. Only SparkStepperInput has a text field that can be disabled, has text that can show content, and has text in a text field. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
