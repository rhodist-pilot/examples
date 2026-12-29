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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._
- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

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
