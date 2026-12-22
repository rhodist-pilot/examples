---
name: SliderSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/slider/SliderConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 55.78
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - form field name
  - form integration
  - rtl layout awareness
  - spacing tokens
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SliderSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderSample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderSample"]{0.7500, 0.7236, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.2222, 0.3000, 1.0000}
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

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._
- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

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

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DropdownEnum"] --> c["SliderSample"]
  p1["IconButtonFilled"] --> c
  p2["SwitchLabelled"] --> c
  p3["VerticalSpacer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SliderSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderSample: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownEnum: [0.43, 0.59]
    MultiChoiceDropdown: [0.43, 0.82]
    MultiSelectDropdown: [0.43, 0.51]
    SingleChoiceDropdown: [0.43, 0.82]
    SingleSelectDropdown: [0.43, 0.51]
    Dropdown: [0.39, 0.82]
    RangeSlider: [0.37, 0.84]
    Slider: [0.37, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a slider and DropdownEnum is a combo box. Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. |
| [MultiChoiceDropdown](spark-multichoicedropdown.md) | spark | Jetpack Compose | 74.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. Not found in MultiChoiceDropdown: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. Not found in MultiSelectDropdown: what it is for. |
| [SingleChoiceDropdown](spark-singlechoicedropdown.md) | spark | Jetpack Compose | 75.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a slider and SingleChoiceDropdown is a combo box. Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. |
| [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a slider and SingleSelectDropdown is a combo box. Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. |
| [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a slider and Dropdown is a combo box. Only this one has a slider that can be disabled and move in steps, and has a switch that can be disabled. Only Dropdown has a menu that can open and close, and has a menu in a combo box and room for content in a menu. |
| [RangeSlider](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a switch that can be disabled, has a combo box that can open and close, and has a text field that can show content. |
| [Slider](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a switch that can be disabled, has a combo box that can open and close, and has a text field that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
