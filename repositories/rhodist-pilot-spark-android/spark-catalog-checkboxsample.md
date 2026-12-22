---
name: CheckboxSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 61.32
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - form integration
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CheckboxSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxSample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxSample"]{0.7500, 1.0000, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ButtonGroup"] --> c["CheckboxSample"]
  p1["ConfigedCheckbox"] --> c
  p2["SwitchLabelled"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CheckboxSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxSample: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithIconToggleButton: [0.43, 0.42]
    Field: [0.41, 0.96]
    ConfigedCheckbox: [0.40, 0.62]
    InputForm: [0.40, 0.89]
    CheckboxStates: [0.39, 0.75]
    LabeledCheckboxGroupExample: [0.39, 0.50]
    LabeledCheckboxGroupVerticalExample: [0.39, 0.52]
    Input: [0.39, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) | spark-catalog | Jetpack Compose | 56.5 | Both are text fields. Both have a switch that can be disabled, change a value and be on or off, and have a text field that can change a value. | Only this one has a checkbox that can be marked invalid, be disabled and be pressed. Only TextFieldWithIconToggleButton has an image that can show an image or media and carry a label, and has a switch in a text field. |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both can be marked invalid, and have a text field that can show a hint, change a value and hold a value. | Only this one has a checkbox that can be marked invalid and be disabled, and has a switch that can be disabled. Only Field has a text field that can carry a description, be marked invalid and react to focus. |
| [ConfigedCheckbox](spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | This one is a text field and ConfigedCheckbox is a checkbox. Only this one has a switch that can be disabled, change a value and be on or off. |
| [InputForm](spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a checkbox that can be marked invalid, and has a switch that can change a value and be on or off. Only InputForm has a text field that can be disabled, and has an image that can show an image or media and carry a label. |
| [CheckboxStates](spark-checkboxstates.md) | spark | Jetpack Compose | 76.6 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in CheckboxStates: what it is for. |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | spark-catalog | Jetpack Compose | 61.5 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in LabeledCheckboxGroupExample: what it is for. |
| [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) | spark-catalog | Jetpack Compose | 62.3 | Both have a checkbox that can be marked invalid, be disabled, be pressed and change a value. | Only this one has a switch that can be disabled, change a value and be on or off. Not found in LabeledCheckboxGroupVerticalExample: what it is for. |
| [Input](spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both can be disabled, have a text field that can change a value and hold a value, and have text that can show content. | Only this one has a checkbox that can be marked invalid, and has a switch that can change a value and be on or off. Only Input has a text field that can be disabled, and has an image that can show an image or media and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
